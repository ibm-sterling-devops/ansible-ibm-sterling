cert_manager_ca
===============================================================================
Create a **self-signed CA** with cert-manager (self-signed ClusterIssuer -> CA Certificate -> CA ClusterIssuer).
The CA ClusterIssuer (`sterling-ca` by default) is then used by the role `cert_manager_certificate`
to issue the certificates of Connect:Direct, Connect:Direct Web Services, SSP, etc.

Prerequisites
-------------------------------------------------------------------------------
- cert-manager installed (role `cert_manager`).

Role Variables
-------------------------------------------------------------------------------
| Variable | Environment variable | Default |
|----------|----------------------|---------|
| `cert_manager_ca_name` | `CERT_MANAGER_CA_NAME` | `sterling-ca` |
| `cert_manager_ca_common_name` | `CERT_MANAGER_CA_COMMON_NAME` | `Sterling DevOps Root CA` |
| `cert_manager_ca_organization` | `CERT_MANAGER_CA_ORGANIZATION` | `IBM Sterling DevOps` |
| `cert_manager_ca_namespace` | `CERT_MANAGER_CLUSTER_RESOURCE_NAMESPACE` | `cert-manager` |
| `cert_manager_ca_duration` | - | `87600h` |
| `cert_manager_ca_key_algorithm` / `cert_manager_ca_key_size` | - | `RSA` / `4096` |

`cert_manager_ca_namespace` must be the *Cluster Resource Namespace* of cert-manager, because a ClusterIssuer
looks for its secret there.

Example Playbook
-------------------------------------------------------------------------------
```yaml
- hosts: localhost
  connection: local
  gather_facts: false
  roles:
    - cert_manager_ca
```

License
-------------------------------------------------------------------------------
EPL-2.0
