# Entra ID User Group Sync Tool Wiki

Welcome to the wiki! This documentation covers the setup and usage of the Entra ID User Group Sync Tool.

## Navigation
- [Setup Guide]
- [Configuration Guide]
- [Usage Guide]
- [Security]
- [Troubleshooting]

# Setup Guide

## Prerequisites

### PowerShell Modules
The following modules are required:
- Microsoft.Graph.Authentication
- Microsoft.Graph.Groups
- Microsoft.Graph.Users

To install modules:
```powershell
Install-Module -Name Microsoft.Graph.Authentication -Force
Install-Module -Name Microsoft.Graph.Groups -Force
Install-Module -Name Microsoft.Graph.Users -Force
```

### Service Principal Setup

#### Source Tenant
1. Navigate to Azure Portal > App Registrations
2. Create new registration
3. Add required permissions:
   - Group.Read.All
   - User.Read.All

#### Destination Tenant(s)
1. Create new App Registration for each tenant
2. Add required permissions:
   - User.ReadWrite.All
   - GroupMember.ReadWrite.All

   # Configuration Guide

## JSON Configuration File
Location: `config/destinations.json`

### Single Tenant Example
```json
{
    "destinationTenants": [
        {
            "tenantId": "contoso.onmicrosoft.com",
            "clientId": "22222222-2222-2222-2222-222222222222",
            "clientSecret": "your-client-secret",
            "groupId": "IT-Department-Group"
        }
    ]
}
```

### Multiple Tenants Example
```json
{
    "destinationTenants": [
        {
            "tenantId": "contoso.onmicrosoft.com",
            "clientId": "22222222-2222-2222-2222-222222222222",
            "clientSecret": "your-client-secret",
            "groupId": "IT-Department-Group"
        },
        {
            "tenantId": "fabrikam.onmicrosoft.com",
            "clientId": "77777777-7777-7777-7777-777777777777",
            "clientSecret": "your-client-secret",
            "groupId": "External-Users-Group"
        }
    ]
}
```

# Usage Guide

## Basic Usage
Run the script with default settings:
```powershell
.\tenant.user.sync.ps1
```

## Advanced Usage
Run with verbose logging:
```powershell
.\tenant.user.sync.ps1 -Verbose
```

## Script Behavior
1. Source Tenant Operations:
   - Connects to source tenant
   - Retrieves group members

2. Destination Tenant Operations:
   - Iterates through configured tenants
   - Creates/updates users
   - Manages group memberships


# Security Considerations

## Best Practices

### Service Principal Security
1. Use certificate-based authentication
2. Implement least-privilege access
3. Regular secret rotation

### Data Protection
1. Store credentials in Azure Key Vault
2. Use encrypted connections
3. Audit access regularly

### Compliance
1. Follow tenant security policies
2. Document all access grants
3. Monitor usage patterns

# Troubleshooting Guide

## Common Issues

### Connection Failures
```powershell
Error: Connect-MgGraph : Authorization_RequestDenied
```
**Solution**: 
- Verify SPN credentials
- Check permission grants
- Confirm tenant ID

### Group Access Issues
```powershell
Error: Get-MgGroupMember : Resource not found
```
**Solution**:
- Verify group IDs
- Check group permissions
- Confirm group exists

## Logging
- Console output
- Event Log (Application)
- Verbose logging available

## Support
For additional support:
1. Check error messages
2. Verify configurations
3. Review permissions
