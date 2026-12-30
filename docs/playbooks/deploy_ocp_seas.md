# Deploy IBM Sterling External Authentication Server on OpenShift using Ansible Scripts

Playbook will run by default the version `6.1.1.5-iFix00-2026-09-30` of SEAS (variable `SEAS_VERSION`, role `seas_deploy`), but take care of Kubernetes/Openshift version is supported

| SEAS                      | OpenShift           | Kubernetes          | helm-chart | Current version |
|---------------------------|---------------------|---------------------|------------|-----------------|
| 6.1.1.5-iFix00-2026-09-30  | -                    | >=1.32.0            | 1.6.7    | Yes (default)   |
| 6.1.1.4-iFix00-2026-07-17  | -                    | >=1.32.0            | 1.6.6    | No              |
| 6.1.1.3-iFix01-2026-05-25  | -                    | >=1.32.0            | 1.6.5    | No              |
| 6.1.1.2-iFix00-2025-12-18  | >= 4.13 and <= 4.16  | >=1.28.0 <1.34.0    | 1.6.2    | No              |
| 6.1.1.1-iFix00-2025-10-15  | >= 4.13 and <= 4.16  | >=1.28.0 <1.34.0    | 1.6.1    | No              |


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

## Deploying Sterling External Authentication Server

1) To run the playbook

```bash 
ansible-playbook playbooks/deploy_seas.yml
```

## Change the default namespace

1) Change namespace and run the playbook

```bash 
export SEAS_NAMESPACE=sterling-seas-dev01
export STORAGE_CLASS_RWO=nfs-csi
export STORAGE_CLASS_RWX=nfs-csi

ansible-playbook playbooks/deploy_seas.yml
```

## Environment Variable

Environment variables for this role:

| Environment Variable          | Default Value        | Required | Description                                      |
|-------------------------------|----------------------|----------|--------------------------------------------------|
| ENTITLED_REGISTRY_KEY         | N/A                  | Yes      | Entitlement registry key                         |
| SEAS_NAMESPACE                | N/A                  | No       | Namespace for SEAS application                   |
| SEAS_VERSION                  | 6.1.1.5-iFix00-2026-09-30 | No  | Version of SEAS application                      |
| SEAS_SYS_PASSPHRASE           | Password123!         | No       | System passphrase for SEAS application           |
| SEAS_ADMIN_PASSWORD           | Password123!         | No       | Admin password for SEAS application              |
| SEAS_KEYSTORE_PASSPHRASE      | Change1t@            | No       | Keystore passphrase for SEAS application         |
| SEAS_TRUSTSTOREPASSWORD       | Change1t@            | No       | Truststore passphrase for SEAS application       |
| SEAS_LICENSETYPE              | non-prod             | No       | License type for SEAS application (prod or non-prod) |
| STORAGE_CLASS_RWO             |                      | No       | Custom Storage Class fo ReadWriteOnce            |
| STORAGE_CLASS_RWX             |                      | No       | Custom Storage Class fo ReadWriteMany            |
