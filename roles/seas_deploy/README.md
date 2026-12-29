Role seas_deploy
=========

Deploy Sterling External Authentication application


Role Variables
--------------
Environment variables for this role:

| Environment Variable          | Default Value        | Required | Description                                      |
|-------------------------------|----------------------|----------|--------------------------------------------------|
| ENTITLED_REGISTRY_KEY         | N/A                  | Yes      | Entitlement registry key                         |
| SEAS_NAMESPACE                | N/A                  | Yes      | Namespace for SEAS application                   |
| SEAS_VERSION                  | 6.1.1.5-iFix00-2026-09-30 | No  | Version of SEAS application                      |
| SEAS_SYS_PASSPHRASE           | random (20 chars)    | No       | System passphrase for SEAS application           |
| SEAS_ADMIN_PASSWORD           | random (8 chars)     | No       | Admin password for SEAS application              |
| SEAS_KEYSTORE_PASSPHRASE      | random (8 chars)     | No       | Keystore passphrase for SEAS application         |
| SEAS_TRUSTSTOREPASSWORD       | random (8 chars)     | No       | Truststore passphrase for SEAS application       |
| SEAS_LICENSETYPE              | non-prod             | No       | License type for SEAS application (prod or non-prod) |
