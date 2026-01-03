# n8n Azure Deployment

Deploy [n8n](https://n8n.io/) workflow automation to Azure Container Apps with PostgreSQL Flexible Server.

## Architecture

This deployment creates the following Azure resources:

- **Resource Group** - Container for all resources
- **Log Analytics Workspace** - Logging and monitoring
- **Container Apps Environment** - Managed Kubernetes environment
- **Container App** - Runs the n8n Docker container
- **PostgreSQL Flexible Server** - Database backend for n8n

## Prerequisites

1. **Azure CLI** installed: [Install Azure CLI](https://docs.microsoft.com/cli/azure/install-azure-cli)
2. **Container Apps extension**:
   ```powershell
   az extension add --name containerapp --upgrade
   ```
3. **Logged into Azure**:
   ```powershell
   az login
   ```
4. Appropriate Azure subscription permissions (Contributor or Owner)

## Configuration

### Files

| File | Description |
|------|-------------|
| `config.dev.json` | Development environment configuration |
| `config.prod.json` | Production environment configuration |
| `deploy-n8n.ps1` | PowerShell deployment script |

### Required Configuration Values

Before deploying, update the config file with your values:

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `<YOUR_AZURE_SUBSCRIPTION_ID>` | Your Azure subscription GUID | `12345678-1234-1234-1234-123456789abc` |
| `<GLOBALLY_UNIQUE_POSTGRES_SERVER_NAME>` | Globally unique PostgreSQL server name | `pg-n8n-mycompany-prod` |
| `<YOUR_N8N_HOSTNAME>` | Hostname for n8n (custom domain) | `n8n.mycompany.com` |
| `<YOUR_N8N_BASIC_AUTH_PASSWORD>` | Password for n8n basic auth | Strong password |
| `<YOUR_N8N_ENCRYPTION_KEY_MIN_32_CHARS>` | n8n encryption key (min 32 chars) | Random 32+ character string |
| `<YOUR_POSTGRES_ADMIN_PASSWORD>` | PostgreSQL admin password | Strong password |

### Security Recommendations

- **Encryption Key**: Generate a random string of at least 32 characters. This key encrypts credentials stored in n8n.
- **Passwords**: Use strong, unique passwords for both n8n basic auth and PostgreSQL.
- **PostgreSQL Firewall**: After deployment, restrict `allowedIps` to specific IP ranges instead of `0.0.0.0`.

## Deployment

### Development Environment

```powershell
.\deploy-n8n.ps1 -Environment dev
```

### Production Environment

```powershell
.\deploy-n8n.ps1 -Environment prod
```

### Custom Config Path

```powershell
.\deploy-n8n.ps1 -Environment prod -ConfigPath "C:\configs\my-custom-config.json"
```

## Post-Deployment

After deployment completes, the script will display:

1. **Container App URL** - Access n8n at the generated Azure URL
2. **Custom Domain Setup** (optional):
   ```powershell
   # Add CNAME record pointing your domain to the Container App FQDN
   az containerapp hostname add --name <app-name> --resource-group <rg-name> --hostname <your-domain>
   
   # Bind managed certificate
   az containerapp hostname bind --name <app-name> --resource-group <rg-name> --hostname <your-domain> --environment <env-name> --validation-method CNAME
   ```

## Configuration Reference

### n8n Settings

| Setting | Description |
|---------|-------------|
| `image` | Docker image (default: `n8nio/n8n:latest`) |
| `host` | Hostname for webhook URLs |
| `protocol` | `http` or `https` |
| `port` | Internal port (default: 5678) |
| `basicAuthActive` | Enable basic authentication |
| `logLevel` | `debug`, `info`, `warn`, `error` |

### PostgreSQL Settings

| Setting | Description |
|---------|-------------|
| `skuName` | VM size (e.g., `standard_b1ms`, `standard_d2s_v3`) |
| `tier` | `Burstable`, `GeneralPurpose`, `MemoryOptimized` |
| `storageSizeGb` | Storage size in GB |
| `version` | PostgreSQL version (e.g., `16`) |

### Scaling Settings

| Setting | Description |
|---------|-------------|
| `minReplicas` | Minimum container instances (0 allows scale to zero) |
| `maxReplicas` | Maximum container instances |
| `concurrentRequests` | Requests per instance before scaling |

## Troubleshooting

### View Container Logs

```powershell
az containerapp logs show --name <app-name> --resource-group <rg-name> --follow
```

### Check Container App Status

```powershell
az containerapp show --name <app-name> --resource-group <rg-name>
```

### Restart Container App

```powershell
az containerapp revision restart --name <app-name> --resource-group <rg-name> --revision <revision-name>
```

## References

- [n8n Documentation](https://docs.n8n.io/)
- [n8n Environment Variables](https://docs.n8n.io/hosting/configuration/environment-variables/)
- [Azure Container Apps](https://learn.microsoft.com/azure/container-apps/)
- [PostgreSQL Flexible Server](https://learn.microsoft.com/azure/postgresql/flexible-server/)

## License

MIT
