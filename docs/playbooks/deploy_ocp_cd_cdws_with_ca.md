# Deploy IBM Sterling Connect:Direct and Connect:Direct Web Services with a cert-manager CA on OpenShift using Ansible Scripts

Playbook `playbooks/deploy_cd_cdws_with_ca.yml` creates a CA with [cert-manager](tools_deploy_cert_manager.md) and uses it to issue the certificates of Connect:Direct (role `cd_deploy`) and Connect:Direct Web Services (role `cdws_deploy`), instead of the self-signed certificates generated with OpenSSL.

Connect:Direct and Connect:Direct Web Services versions are the same as in [Connect:Direct 6.x](deploy_ocp_cd.md) and [Connect:Direct WebServices](deploy_ocp_cdws.md). Check those pages for the supported OpenShift/Kubernetes versions.

The playbook runs these steps:

1. Install the cert-manager operator (role `cert_manager`). It is installed automatically when the cert-manager CRDs are missing. Use `-e cert_manager_install_enabled=true|false` to force or skip it.
2. Create the CA (role `cert_manager_ca`). Disable it with `-e ca_enabled=false` when the CA already exists.
3. Issue the Connect:Direct certificate (role `cert_manager_certificate`) and deploy Connect:Direct. Disable with `-e cd_deploy_enabled=false`.
4. Issue the Connect:Direct Web Services certificate (PKCS12 keystore) and deploy Connect:Direct Web Services. Disable with `-e cdws_deploy_enabled=false`.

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


## Deploy Connect:Direct and Connect:Direct Web Services with CA

1) Define the namespaces and the C:D node name (optional, these are the defaults)

```bash 
export CD_NAMESPACE=sterling-cdnode01-dev01
export CD_NODENAME=CDNODE01
export CDWS_NAMESPACE=sterling-cdws-dev01
```

2) To run the playbook

```bash 
ansible-playbook playbooks/deploy_cd_cdws_with_ca.yml
```

## Certificates and CA

| Item | Namespace | Secret | Keys |
|------|-----------|--------|------|
| CA (private key and certificate) | `cert-manager` | `sterling-ca-secret` | `tls.crt`, `tls.key`, `ca.crt` |
| Connect:Direct certificate | `CD_NAMESPACE` | `cd-cert` | `tls.crt`, `tls.key`, `ca.crt` |
| Connect:Direct secret used by the pod | `CD_NAMESPACE` | `cd-certificate-secret` | `cdcert.pem` |
| Connect:Direct public certificates (to share) | `CD_NAMESPACE` | `cd-public-cert` | `ca.crt`, `tls.crt` |
| Connect:Direct Web Services certificate | `CDWS_NAMESPACE` | `cdws-cert` | `tls.crt`, `tls.key`, `ca.crt`, `keystore.p12`, `truststore.p12` |
| Connect:Direct Web Services public certificates (to share) | `CDWS_NAMESPACE` | `cdws-public-cert` | `ca.crt`, `tls.crt` |

The `*-public-cert` Secrets have **no private key**, so they can be shared with partners and clients.

The CA has 10 years of validity and the issued certificates have 3 years. The private key of the CA exists only in the Secret `sterling-ca-secret`. See [CA storage and backup](../roles/cert_manager_ca.md#ca-storage-and-backup).

To export the CA certificate:

```bash 
oc get secret sterling-ca-secret -n cert-manager -o jsonpath='{.data.tls\.crt}' | base64 -d > sterling-ca.crt
```

## Environment Variable

For all environment variables

* Role [cert_manager](../../roles/cert_manager)
* Role [cert_manager_ca](../../roles/cert_manager_ca)
* Role [cert_manager_certificate](../../roles/cert_manager_certificate)
* Role [cd_deploy](../../roles/cd_deploy)
* Role [cdws_deploy](../../roles/cdws_deploy)
