# Deploy IBM Sterling Connect:Direct on OpenShift using Ansible Scripts

Playbook will run by default the version `6.5.0.0-iFix005-2026-11-26` of Connect:Direct (variable `CD_VERSION`, role `cd_deploy`), but take care of Kubernetes/Openshift version is supported

| Connect:Direct            | OpenShift           | Kubernetes          | helm-chart | Current version |
|---------------------------|---------------------|---------------------|------------|-----------------|
| 6.5.0.0-iFix005-2026-11-26| -                   | -                   | 1.5.1      | Yes (default)   |
| 6.5.0.0-iFix000-2026-10-13| -                   | -                   | 1.5.0      | No              |
| 6.4.0.6-iFix031-2026-11-26| -                   | -                   | 1.4.28     | No              |
| 6.4.0.6-iFix026-2026-10-23| -                   | -                   | 1.4.27     | No              |
| 6.4.0.5-iFix019-2026-05-22| >= 4.15 and <= 4.20 | >=1.28.0 <1.34.0    | 1.4.19     | No              |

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


## Deploy you Connect:Direct 

1) Define C:D node name

```bash 
export CD_NODENAME=CDNODE01
```

2) To run the playbook

```bash 
ansible-playbook playbooks/deploy_cd.yml
```

check for **sterling-cdnode01-dev** namespace. The C:D node name will be **CDNODE01**




## Examples

### Example 1: Change namespace and C:D node name

To change namespace/project and C:D node name

```bash 
cd ansible-ibm-sterling

export CD_NAMESPACE=sterling-cdcompany01-prod
export CD_NODENAME=COMPANY01

ansible-playbook playbooks/deploy_cd.yml
```

### Example 2: Using Custom Storage Classes

To use custom storage, you must provide two variables:
- `STORAGE_CLASS_RWO` - Storage class with ReadWriteOnce access mode
- `STORAGE_CLASS_RWX` - Storage class with ReadWriteMany access mode

**Note:** For IBM Cloud multi-zone clusters, ensure your storage class supports ReadWriteMany (RWX) access mode to enable pod scheduling across different zones.

```bash 
cd ansible-ibm-sterling

export STORAGE_CLASS_RWO=ibmc-file-gold
export STORAGE_CLASS_RWX=ibmc-file-gold

ansible-playbook playbooks/deploy_cdws.yml
```

# Environment Variable

For all environment variables

Role Variables
--------------

Environment variables for this role:

| Environment Variable          | Default Value         | Required | Description                                      |
|-------------------------------|-----------------------|----------|--------------------------------------------------|
| ENTITLED_REGISTRY_KEY         | -                     | Yes      | Entitlement registry key                         |
| CD_NAMESPACE                  | sterling-cdnode01-dev | No       | Namespace for C:D application                    |
| CD_NODENAME                   | CDNODE01              | No       | Specify the nodename of C:D                      |
| CD_VERSION                    | 6.5.0.0-iFix005-2026-11-26| No       | Version of C:D container to deploy               |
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

cd_existing_claimname: "{{ lookup('env', 'CD_EXISTING_CLAIMNAME') | default('', true) }}"
