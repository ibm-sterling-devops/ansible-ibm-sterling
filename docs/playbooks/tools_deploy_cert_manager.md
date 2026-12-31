# Deploy Cert Manager on OpenShift using Ansible Scripts

Using Cert-Manager using Redhat operator


## Preparation

#### 1. Login on OpenShift

Do a login in Openshift console and run the command:

```bash 
oc login --token=sha256~P...k --server=https://c....containers.cloud.xxx.com:31234
```

#### 2. Cloning ansible-ibm-sterling from git

```bash 
git clone https://github.com/ibm-sterling-devops/ansible-ibm-sterling.git
```

#### 3. Set roles path

To run playbook the playbook

```bash 
cd ansible-ibm-sterling

export ANSIBLE_CONFIG=./ansible.cfg 
```

## Deploy Cert Manager

#### Run the Plabook

To run playbook the playbook

```bash 
ansible-playbook playbooks/tools/cert_manager.yml
```

To create a CA with cert-manager and issue certificates, see [Connect:Direct 6.x and WebServices with CA](deploy_ocp_cd_cdws_with_ca.md).


## Environment Variable

For all environment variables

* Role [cert_manager](../../roles/cert_manager)
* Role [cert_manager_ca](../../roles/cert_manager_ca)
* Role [cert_manager_certificate](../../roles/cert_manager_certificate)
