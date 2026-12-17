# Deploy IBM Sterling Connect:Direct with LDAP (GLAuth) on OpenShift using Ansible Scripts

Playbook `playbooks/deploy_cd_glauth.yml` deploys [GLAuth](https://github.com/glauth/glauth), a lightweight LDAP server (role `cd_glauth`), and then deploys Connect:Direct (role `cd_deploy`) with the `ldap` section of the helm chart pointing to GLAuth.

Connect:Direct version is the same as in [Connect:Direct 6.x](deploy_ocp_cd.md) (variable `CD_VERSION`, role `cd_deploy`). Check that page for the supported OpenShift/Kubernetes versions.

GLAuth uses the image `docker.io/glauth/glauth:v2.5.5`. Users and groups are defined in the role, so it does not need a database or storage.

## Preparation

### 1. IBM Entitled Registry

You must have **kubectl**, **oc**, **git** and **ansible** installed in your machine

Log in the [IBM Container software library](https://myibm.ibm.com/products-services/containerlibrary) with the IBMid and password that are associated with the entitled software. Click **Get entitlement key**. With key export variable

```bash 
export ENTITLED_REGISTRY_KEY=<entitlement_key>
```

### 2. Login on OpenShift

Access the OpenShift console and click on your user icon in the upper-right corner to retrieve your login command.

![Copy Login](./images/get_oc_login.png)

Click on **Display Token**, and copy the oc login command and paste it into your terminal. Sample:

```bash 
oc login --token=sha256~P...k --server=https://c....containers.cloud.xxx.com:31234
```

### 3. Cloning ansible-ibm-sterling from git

```bash 
git clone https://github.com/ibm-sterling-devops/ansible-ibm-sterling.git
```

### 4. Set roles path

To run playbook the playbook

```bash 
cd ansible-ibm-sterling

export ANSIBLE_CONFIG=./ansible.cfg 
```


## Deploy Connect:Direct with GLAuth

1) Define C:D node name

```bash 
export CD_NODENAME=CDNODE01
```

2) To run the playbook

```bash 
ansible-playbook playbooks/deploy_cd_glauth.yml
```

Check the namespaces:

- **sterling-cdnode01-glauth**: GLAuth (service `glauth-svc`)
- **sterling-cdnode01-dev**: Connect:Direct. The C:D node name will be **CDNODE01**

## Bind password

The password of the bind user `ldapbind01`, used by Connect:Direct to search the directory, is chosen in this order:

1. Environment variable `GLAUTH_BIND_PASSW0RD`
2. Password already stored in the Secret `glauth-bind-credentials` (keys `username` and `password`), so running the playbook again keeps the same password
3. A new random password of 24 alphanumeric characters

The password is printed in the summary of the role `cd_glauth`. To read it later:

```bash 
oc get secret glauth-bind-credentials -n sterling-cdnode01-glauth -o jsonpath='{.data.password}' | base64 -d
```

## Users and Groups

The DN of a user is `cn=<user>,ou=<primary group>,ou=users,<GLAUTH_BASE_DN>`. Sample with the default base DN `dc=company,dc=com`:

| User       | Primary group | Password                    | DN                                                    |
|------------|---------------|-----------------------------|-------------------------------------------------------|
| ldapbind01 | svcaccts      | `GLAUTH_BIND_PASSW0RD`      | cn=ldapbind01,ou=svcaccts,ou=users,dc=company,dc=com  |
| cdadmin01  | cdadmins      | `GLAUTH_UNIVERSAL_PASSW0RD` | cn=cdadmin01,ou=cdadmins,ou=users,dc=company,dc=com   |
| cduser01   | cdusers       | `GLAUTH_UNIVERSAL_PASSW0RD` | cn=cduser01,ou=cdusers,ou=users,dc=company,dc=com     |

| Group    | gidnumber |
|----------|-----------|
| svcaccts | 6500      |
| cdadmins | 6505      |
| cdusers  | 6510      |
| siadmins | 6515      |
| siusers  | 6520      |

To add users or groups, change `glauth_users` and `glauth_groups` in `roles/cd_glauth/defaults/main.yml`.

## LDAP values used by Connect:Direct

The playbook sets these variables of the role `cd_deploy`:

| Variable                     | Value                                                          |
|------------------------------|----------------------------------------------------------------|
| cd_ldap_enabled              | true                                                           |
| cd_ldap_host                 | glauth-svc.`<GLAUTH_NAMESPACE>`.svc.cluster.local              |
| cd_ldap_port                 | 389                                                            |
| cd_ldap_domain               | `<GLAUTH_BASE_DN>`                                             |
| cd_ldap_tls                  | false                                                          |
| cd_ldap_default_bind_dn      | cn=ldapbind01,ou=svcaccts,ou=users,`<GLAUTH_BASE_DN>`          |
| cd_ldap_default_authtok_type | password                                                       |
| cd_ldap_default_authtok      | the password of `ldapbind01`                                   |

**Notes:**

- LDAP support in the Connect:Direct container is only available when it runs under a custom SCC or baseline PSS.
- GLAuth in this role exposes only plain LDAP (port 389), without LDAPS.


## Examples

### Example 1: Change namespaces, C:D node name and base DN

```bash 
cd ansible-ibm-sterling

export GLAUTH_NAMESPACE=sterling-ldap
export GLAUTH_BASE_DN=dc=mycompany,dc=com
export CD_NAMESPACE=sterling-cdcompany01-prod
export CD_NODENAME=COMPANY01

ansible-playbook playbooks/deploy_cd_glauth.yml
```

### Example 2: Define the passwords

```bash 
cd ansible-ibm-sterling

export GLAUTH_BIND_PASSW0RD=MyBindPassw0rd
export GLAUTH_UNIVERSAL_PASSW0RD=MyUserPassw0rd

ansible-playbook playbooks/deploy_cd_glauth.yml
```

### Example 3: Using Custom Storage Classes

To use custom storage for Connect:Direct, you must provide two variables:
- `STORAGE_CLASS_RWO` - Storage class with ReadWriteOnce access mode
- `STORAGE_CLASS_RWX` - Storage class with ReadWriteMany access mode

```bash 
cd ansible-ibm-sterling

export STORAGE_CLASS_RWO=ibmc-file-gold
export STORAGE_CLASS_RWX=ibmc-file-gold

ansible-playbook playbooks/deploy_cd_glauth.yml
```

# Environment Variable

## GLAuth (role `cd_glauth`)

| Environment Variable          | Default Value            | Required | Description                                                   |
|-------------------------------|--------------------------|----------|---------------------------------------------------------------|
| GLAUTH_NAMESPACE              | sterling-cdnode01-glauth | No       | Namespace for GLAuth                                          |
| GLAUTH_BASE_DN                | dc=company,dc=com        | No       | Base DN of the LDAP tree                                      |
| GLAUTH_BIND_PASSW0RD          | random                   | No       | Password of the bind user `ldapbind01`                        |
| GLAUTH_UNIVERSAL_PASSW0RD     | passw0rd                 | No       | Password of the users `cdadmin01` and `cduser01`              |
| GLAUTH_SERVICE_TYPE           | ClusterIP                | No       | Service type for GLAuth (ClusterIP, NodePort or LoadBalancer) |
| GLAUTH_DEBUG                  | false                    | No       | Enable debug log of GLAuth                                    |

## Connect:Direct (role `cd_deploy`)

| Environment Variable          | Default Value         | Required | Description                                      |
|-------------------------------|-----------------------|----------|--------------------------------------------------|
| ENTITLED_REGISTRY_KEY         | -                     | Yes      | Entitlement registry key                         |
| CD_NAMESPACE                  | sterling-cdnode01-dev | No       | Namespace for C:D application                    |
| CD_NODENAME                   | CDNODE01              | No       | Specify the nodename of C:D                      |
| CD_VERSION                    | 6.5.0.0-iFix005-2026-11-26| No   | Version of C:D container to deploy               |
| CD_ADMINPASSWORD              | passw0rd              | No       | Password for C:D Admin                           |
| CD_APPUSER_PWD                | passw0rd              | No       | Password for C:D User                            |
| CD_LOCALCERTPASSPHRASE        | changeit              | No       | Passphrase for local certificate                 |
| CD_KEYSTOREPASSWORD           | changeit              | No       | Password for keystore                            |
| CD_LICENSE_TYPE               | non-prod              | No       | License type for C:D (prod or non-prod)          |
| CD_SERVICE_TYPE               | NodePort              | No       | Service type for C:D (NodePort or Load Balancer) |
| CD_HPA_MIN_REPLICAS           | 1                     | No       | Minimum number of replicas for HPA               |
| CD_EXISTING_CLAIMNAME         |                       | No       | Previous Existing Persistent Volume Claim        |
| STORAGE_CLASS_RWO             |                       | No       | Custom Storage Class fo ReadWriteOnce            |
| STORAGE_CLASS_RWX             |                       | No       | Custom Storage Class fo ReadWriteMany            |
| CD_STORAGE_CAPACITY           | 1Gi                   | No       | Storage capacity to be allocated to the container|
| CD_CPU_LIMITS                 | 500m                  | No       | CPU limit for the container                      |
| CD_MEM_LIMITS                 | 2000Mi                | No       | Memory limit for the container                   |
| CD_EPHEMERAL_STORAGE_LIMITS   | 5Gi                   | No       | Ephemeral storage limit for the container        |
| CD_CPU_REQUESTS               | 500m                  | No       | CPU request for the container                    |
| CD_MEM_REQUESTS               | 2000Mi                | No       | Memory request for the container                 |
| CD_EPHEMERAL_STORAGE_REQUESTS | 3Gi                   | No       | Ephemeral storage request for the container      |

## LDAP section of Connect:Direct (role `cd_deploy`)

The playbook already sets these variables for GLAuth (see above). Each one can also be set with an environment variable when the role `cd_deploy` is used alone.

| Environment Variable             | Default | Chart value                    |
|----------------------------------|---------|--------------------------------|
| CD_LDAP_ENABLED                  | false   | ldap.enabled                   |
| CD_LDAP_HOST                     |         | ldap.host                      |
| CD_LDAP_PORT                     |         | ldap.port                      |
| CD_LDAP_DOMAIN                   |         | ldap.domain                    |
| CD_LDAP_TLS                      | false   | ldap.tls                       |
| CD_LDAP_START_TLS                | false   | ldap.startTls                  |
| CD_LDAP_CA_CERT                  |         | ldap.caCert                    |
| CD_LDAP_TLS_REQCERT              | never   | ldap.tlsReqcert                |
| CD_LDAP_DEFAULT_BIND_DN          |         | ldap.defaultBindDn             |
| CD_LDAP_DEFAULT_AUTHTOK_TYPE     |         | ldap.defaultAuthtokType        |
| CD_LDAP_DEFAULT_AUTHTOK          |         | ldap.defaultAuthtok            |
| CD_LDAP_CLIENT_VALIDATION        | false   | ldap.clientValidation          |
| CD_LDAP_CLIENT_CERT              |         | ldap.clientCert                |
| CD_LDAP_CLIENT_KEY               |         | ldap.clientKey                 |
| CD_LDAP_OVERRIDE_SHELL_ENABLED   | false   | ldap.override_shell_enabled    |

**Note:** in the playbook `deploy_cd_glauth.yml` these values are fixed in the `vars` of the play and take precedence over the `CD_LDAP_*` environment variables. To change them, edit the playbook.
