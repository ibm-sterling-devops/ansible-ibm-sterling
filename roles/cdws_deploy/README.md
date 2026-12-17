Role cdws_deploy
=========

Deploy Connect:direct Webservices

Role Variables
--------------

The helm values file used in the install is saved in the Secret `cdws-helm-values` (key `values.yml`) of the CDWS namespace.


Environment variables for this role:

| Environment Variable        | Default Value   | Required | Description                                      |
|-----------------------------|-----------------|----------|--------------------------------------------------|
| ENTITLED_REGISTRY_KEY       | N/A             | Yes      | Entitlement registry key                         |
| CDWS_NAMESPACE              | sterling-cdws01 | Yes      | Namespace for C:D application                    |
| CDWS_VERSION                | 6.5.0.0_iFix00-2026-10-09 | No       | Version of C:D container to deploy               |
| CDWS_TRUSTSTOREPASSWORD     | changeit        | No       | Password for truststore                          |
| CDWS_KEYSTOREPASSWORD       | changeit        | No       | Password for keystore                            |
| CDWS_CACERT_PASSWORD        | passw0rd        | No       | Password for CA certificate                      |
| CDWS_LICENSE_TYPE           | non-prod        | No       | License type for C:D application (prod or non-prod) |
| CDWS_STORAGE_CLASS          | -               | Yes      | Storage class to be used for the container            |
| CDWS_STORAGE_CAPACITY       | 500Mi           | No       | Storage capacity to be allocated to the container     |
| CDWS_CPU_LIMITS             | 3000m           | No       | CPU limit for the container                           |
| CDWS_MEM_LIMITS             | 2Gi             | No       | Memory limit for the container                        |
| CDWS_CPU_REQUESTS           | 1500m           | No       | CPU request for the container                         |
| CDWS_MEM_REQUESTS           | 1Gi             | No       | Memory request for the container                      |
| STORAGE_CLASS_RWO           |                 | No       | Custom Storage Class for ReadWriteOnce                |
| STORAGE_CLASS_RWX           |                 | No       | Custom Storage Class for ReadWriteMany (the one used by the PVC) |
| STORAGE_CLASS_MODE          | ReadWriteMany   | No       | PVC access mode (ReadWriteMany, ReadWriteOnce, ReadOnlyMany or ReadWriteOncePod). Use ReadWriteOnce with block storage |
