Role cloudbeaver
=========

Deploy Cloudbeaver to manage databases inside containers


Role Variables
--------------

| Environment Variable | Default Value | Required | Description                    |
|----------------------|---------------|----------|--------------------------------|
| CB_NAMESPACE         | cloudbeaver   | No       | Namespace for CloudBeaver      |
| CB_ADMIN             | cbadmin       | No       | Admin username for CloudBeaver |
| CB_PASSWORD          | passw0rd      | No       | Admin password for CloudBeaver |
| CB_IMAGE             | docker.io/dbeaver/cloudbeaver:26.3.1 | No | CloudBeaver image         |
| CB_STORAGE_CLASS     | (cluster default) | No   | StorageClass of the workspace PVC |
| CB_STORAGE_SIZE      | 1Gi           | No       | Size of the workspace PVC      |

The route is edge TLS (`https://<route host>`); the URL is printed at the end of the playbook. The admin credentials are only applied on the first start of CloudBeaver (they are stored in the PVC).
