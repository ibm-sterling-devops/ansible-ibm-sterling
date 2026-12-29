# Role ssp_config

Configure Sterling Secure Proxy Server application (Engine, Policies, Netmaps, Adapters for C:D, SFTP, and HTTP) using the SSP CM REST API.

## Role Variables

Environment variables for this role:

| Environment Variable | Default Value | Required | Description |
|---|---|---|---|
| `SSP_INSTANCEID` | `dev01` | No | Instance ID for SSP CM application |
| `SSP_ADMIN_USER` | `admin` | No | Admin user for SSP CM application |
| `SSP_ADMIN_PASSWORD` | `Password123!` | No | Admin password for SSP CM application |
| `SSP_CM_URL` | N/A | No | SSP CM Host/URL (auto-discovered if empty) |
| `SSP_ENGINE_HOST` | N/A | No | SSP Engine Host (auto-discovered if empty) |
| `SSP_ENGINE_PORT` | `63366` | No | SSP Engine Port |

### Configuration Switches and Settings (`ssp_cfg`)

- `ssp_cfg.engine.enabled`: Enable engine configuration (`true`)
- `ssp_cfg.cd`: Connect:Direct standalone configuration settings (`policy`, `netmap`, `adapter`, ports, node)
- `ssp_cfg.cd_b2bi`: Connect:Direct B2Bi CDSA configuration settings (`policy`, `netmap`, `adapter`, ports, node)
- `ssp_cfg.sftp`: SFTP configuration settings (`policy`, `netmap`, `adapter`)
- `ssp_cfg.http`: HTTP configuration settings (`policy`, `netmap`, `adapter`)
- `ssp_cfg.myfg_http`: myFileGateway Classic HTTP UI configuration settings
- `ssp_cfg.myfg_v2`: myFileGateway 2.0 UI configuration settings
- `ssp_cfg.myfg_api`: myFileGateway REST API configuration settings
- `ssp_cfg.myfg_sftp`: myFileGateway SFTP mailbox transfer settings
