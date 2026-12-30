cd_glauth
=========

Deploy [GLAuth](https://github.com/glauth/glauth), a lightweight LDAP server, as container.
Users and groups are defined in the role (backend `config`), so it does not need a database or storage.

It is the LDAP server for Connect:Direct (`ldap` section of the helm chart values), see [Using with Connect:Direct](#using-with-connectdirect).

Requirements
------------

- `kubernetes.core` collection
- `oc login` already done in the OpenShift cluster

Role Variables
--------------

Environment variables for this role:

| Environment Variable        | Default Value               | Required | Description                                                  |
|-----------------------------|-----------------------------|----------|--------------------------------------------------------------|
| GLAUTH_NAMESPACE            | sterling-cdnode01-glauth    | No       | Namespace for GLAuth                                         |
| GLAUTH_BASE_DN              | dc=company,dc=com           | No       | Base DN of the LDAP tree                                     |
| GLAUTH_BIND_PASSW0RD        | random                      | No       | Password of the bind user `ldapbind01`                       |
| GLAUTH_UNIVERSAL_PASSW0RD   | passw0rd                    | No       | Password of the users `cdadmin01` and `cduser01`             |
| GLAUTH_SERVICE_TYPE         | ClusterIP                   | No       | Service type for GLAuth (ClusterIP, NodePort or LoadBalancer)|
| GLAUTH_DEBUG                | false                       | No       | Enable debug log of GLAuth                                   |

Other variables (`roles/cd_glauth/defaults/main.yml`):

| Variable      | Default                           | Description                                       |
|---------------|-----------------------------------|---------------------------------------------------|
| glauth_image  | docker.io/glauth/glauth:v2.5.5    | GLAuth container image                            |
| glauth_groups | see below                         | Groups served by GLAuth                           |
| glauth_users  | see below                         | Users served by GLAuth                            |

Random bind password
--------------------

When `GLAUTH_BIND_PASSW0RD` is not set, the password of `ldapbind01` is chosen in this order:

1. The environment variable `GLAUTH_BIND_PASSW0RD`
2. The password already stored in the Secret `glauth-bind-credentials` (keys `username` and `password`), so a new run keeps the same password
3. A new random password of 24 alphanumeric characters

The password is defined once per play, so roles that run after `cd_glauth` (like `cd_deploy`) use the same value (`glauth_bind_password`).
It is printed in the summary at the end of the role.

Users and Groups
----------------

The DN of a user is `cn=<user>,ou=<primary group>,ou=users,<GLAUTH_BASE_DN>`.

| Group    | gidnumber |
|----------|-----------|
| svcaccts | 6500      |
| cdadmins | 6505      |
| cdusers  | 6510      |
| siadmins | 6515      |
| siusers  | 6520      |

| User       | uidnumber | Primary group | Password                    | DN (base DN `dc=company,dc=com`)                      |
|------------|-----------|---------------|-----------------------------|-------------------------------------------------------|
| ldapbind01 | 1000      | svcaccts      | `GLAUTH_BIND_PASSW0RD`      | cn=ldapbind01,ou=svcaccts,ou=users,dc=company,dc=com  |
| cdadmin01  | 1010      | cdadmins      | `GLAUTH_UNIVERSAL_PASSW0RD` | cn=cdadmin01,ou=cdadmins,ou=users,dc=company,dc=com   |
| cduser01   | 1020      | cdusers       | `GLAUTH_UNIVERSAL_PASSW0RD` | cn=cduser01,ou=cdusers,ou=users,dc=company,dc=com     |

`ldapbind01` is the service account with permission to search the directory.

Using with Connect:Direct
-------------------------

The playbook [playbooks/deploy_cd_glauth.yml](https://github.com/ibm-sterling-devops/ansible-ibm-sterling/blob/main/playbooks/deploy_cd_glauth.yml) runs `cd_glauth` and then `cd_deploy`
with the LDAP variables pointing to GLAuth:

```bash
ansible-playbook playbooks/deploy_cd_glauth.yml
```

The `ldap` section of the chart (`roles/cd_deploy/templates/values.yml.j2`) is filled by these variables of the role `cd_deploy`.
Each one can also be set with an environment variable.

| Variable                         | Environment Variable             | Default | Chart value                    |
|----------------------------------|----------------------------------|---------|--------------------------------|
| cd_ldap_enabled                  | CD_LDAP_ENABLED                  | false   | ldap.enabled                   |
| cd_ldap_host                     | CD_LDAP_HOST                     |         | ldap.host                      |
| cd_ldap_port                     | CD_LDAP_PORT                     |         | ldap.port                      |
| cd_ldap_domain                   | CD_LDAP_DOMAIN                   |         | ldap.domain                    |
| cd_ldap_tls                      | CD_LDAP_TLS                      | false   | ldap.tls                       |
| cd_ldap_start_tls                | CD_LDAP_START_TLS                | false   | ldap.startTls                  |
| cd_ldap_ca_cert                  | CD_LDAP_CA_CERT                  |         | ldap.caCert                    |
| cd_ldap_tls_reqcert              | CD_LDAP_TLS_REQCERT              | never   | ldap.tlsReqcert                |
| cd_ldap_default_bind_dn          | CD_LDAP_DEFAULT_BIND_DN          |         | ldap.defaultBindDn             |
| cd_ldap_default_authtok_type     | CD_LDAP_DEFAULT_AUTHTOK_TYPE     |         | ldap.defaultAuthtokType        |
| cd_ldap_default_authtok          | CD_LDAP_DEFAULT_AUTHTOK          |         | ldap.defaultAuthtok            |
| cd_ldap_client_validation        | CD_LDAP_CLIENT_VALIDATION        | false   | ldap.clientValidation          |
| cd_ldap_client_cert              | CD_LDAP_CLIENT_CERT              |         | ldap.clientCert                |
| cd_ldap_client_key               | CD_LDAP_CLIENT_KEY               |         | ldap.clientKey                 |
| cd_ldap_override_shell_enabled   | CD_LDAP_OVERRIDE_SHELL_ENABLED   | false   | ldap.override_shell_enabled    |

Values used by the playbook for GLAuth:

| Variable                     | Value                                                          |
|------------------------------|----------------------------------------------------------------|
| cd_ldap_enabled              | true                                                           |
| cd_ldap_host                 | glauth-svc.`<GLAUTH_NAMESPACE>`.svc.cluster.local              |
| cd_ldap_port                 | 389                                                            |
| cd_ldap_domain               | `<GLAUTH_BASE_DN>`                                             |
| cd_ldap_tls                  | false                                                          |
| cd_ldap_default_bind_dn      | cn=ldapbind01,ou=svcaccts,ou=users,`<GLAUTH_BASE_DN>`          |
| cd_ldap_default_authtok_type | password                                                       |
| cd_ldap_default_authtok      | the password of `ldapbind01` (variable `glauth_bind_password`) |

LDAP support in the Connect:Direct container is only available when it runs under a custom SCC or baseline PSS.
GLAuth in this role exposes only plain LDAP (port 389), without LDAPS.
