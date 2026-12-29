Role scc_deploy
==========================

Deploy IBM Sterling Control Center application


Role Variables
--------------

Environment variables for this role:

| Environment Variable        | Default Value         | Required | Description                                      |
|-----------------------------|-----------------------|----------|--------------------------------------------------|
| ENTITLED_REGISTRY_KEY       | N/A                   | Yes      | Entitlement registry key                         |
| SCC_INSTANCEID              | N/A                   | Yes      | Instance ID for SCC application                  |
| SCC_PRODUCTS                | ''                    | Yes      | Products for SCC application (CCM,CCD; CCM; CCD) |
| DB2_NAMESPACE               | N/A                   | No       | Namespace for DB2                                |
| SCC_LICENSETYPE             | non-prod              | No       | License type for SCC application (prod or non-prod) |
| SCC_SYSTEM_PASSPHRASE       | passw0rd              | No       | System passphrase for SCC application            |
| SCC_ADMIN                   | admin                 | No       | Admin username for SCC application               |
| SCC_ADMIN_PASSWORD          | passw0rd              | No       | Admin password for SCC application               |
| SCC_TRUSTSTORE_PASSWORD     | changeit              | No       | Truststore password for SCC application          |
| SCC_KEYSTORE_PASSWORD       | changeit              | No       | Keystore password for SCC application            |
| SCC_EMAIL_PASSWORD          | passw0rd              | No       | Email password for SCC application               |
| SCC_USERKEY                 | passw0rd              | No       | User key (`.userKey` of the SCC secret)          |
| SCC_PVC_SIZE                | 2Gi                   | No       | Size of the CCM and user-inputs PVCs             |
| SCC_SKIP_HELM               | false                 | No       | Generate secrets/values but do not run `helm install` |
| SCC_DBVENDOR                | N/A                   | No       | Database vendor for SCC application              |
| SCC_DBHOST                  | N/A                   | No       | Database host for SCC application                |
| SCC_DBPORT                  | N/A                   | No       | Database port for SCC application                |
| SCC_DBNAME                  | N/A                   | No       | Database name for SCC application                |
| SCC_DBUSER                  | N/A                   | No       | Database user for SCC application                |
| SCC_DBPASSWORD              | N/A                   | No       | Database password for SCC application            |
| SCC_SMTPHOST                | smtp.company.com      | No       | SMTP host for SCC application                    |
| SCC_SMTPPORT                | 25                    | No       | SMTP port for SCC application                    |
| SCC_EMAIL_RESPOND           | noreply@company.com   | No       | Email respond address for SCC application        |
| SCC_ADMIN_MAILADDR          | admin@company.com     | No       | Admin email address for SCC application          |
| SCC_SMTP_TLSENABLED         | false                 | No       | SMTP TLS enabled for SCC application             |
| SCC_JMS_USERNAME            | N/A                   | No       | JMS username for SCC application                 |
| SCC_JMS_PASSWORD            | N/A                   | No       | JMS password for SCC application                 |
| SCC_JMS_KEYSTORE_PASSWORD   | N/A                   | No       | JMS keystore password for SCC application        |
| SCC_JMS_TRUSTSTORE_PASSWORD | N/A                   | No       | JMS truststore password for SCC application      |
| SCC_TIMEZONE                | America/New_York      | No       | Timezone for SCC application                     |

Database
--------

The database facts (`scc_dbvendor`, `scc_dbhost`, `scc_dbport`, `scc_dbname`, `scc_dbuser`, `scc_dbpassword`) come from, in this order:

1. Db2 Operator: `scc_setup_db2operator` exports them and sets `scc_db2operator: true` (see `playbooks/deploy_scc_db2_operator.yml`).
2. Helm Db2 (`scc_deploy_db2` + `scc_setup_db2`): looked up in the namespace `ibm-scc-<id>-db2` (or `DB2_NAMESPACE`).
3. Any other database: the `SCC_DB*` environment variables.
