# Role ssp_config_clean

Clean / Delete Sterling Secure Proxy Server configurations (Adapters, Netmaps, and Policies) using the SSP CM REST API.

## Role Variables

| Environment Variable | Default Value | Required | Description |
|---|---|---|---|
| `SSP_INSTANCEID` | `dev01` | No | Instance ID for SSP CM application |
| `SSP_ADMIN_USER` | `admin` | No | Admin user for SSP CM |
| `SSP_ADMIN_PASSWORD` | `Password123!` | No | Admin password for SSP CM application |
| `SSP_CM_URL` | N/A | No | SSP CM Host/URL (auto-discovered if empty) |

### Configuration Switches (`ssp_clean_cfg`)

| Variable | Default Value | Description |
|---|---|---|
| `ssp_clean_cfg.engine` | `true` | Delete engine (disassociates adapters) |
| `ssp_clean_cfg.adapters` | `true` | Delete configured adapters |
| `ssp_clean_cfg.netmaps` | `true` | Delete configured netmaps |
| `ssp_clean_cfg.policies` | `true` | Delete configured policies |
