# Quick Start Guide

This guide will help you get started with the HubSpot Integrator for Dynamics 365.

## Installation Steps

### 1. Prerequisites
Before beginning the installation, ensure you have:
- A Microsoft Dynamics 365 environment
- HubSpot account with API access (Marketing, Sales, or Service Hub)
- Administrator access to both systems

### 2. Installation

1. Download the latest version from our [releases page](https://github.com/novalogica/hubspot-integrator-for-dynamics-365/releases)
2. Import to your D365 Environment
3. Verify the installation was successful

### 3. Initial Setup

1. Access the HubSpot Integrator app in your Dynamics 365 environment
2. Navigate to the Settings section
3. Configure your HubSpot API Key:
   - Generate an API key in your HubSpot account
   - Copy the key to the integrator settings
   - Click "Save"
4. Verify the connection status

<div align="center">
<img style="border-radius:10px" src="https://github.com/novalogica/hubspot-integrator-for-dynamics-365/blob/main/screenshots/HubSpot-Integrator-1.png?raw=true" width="45%"></img>
<img style="border-radius:10px" src="https://github.com/novalogica/hubspot-integrator-for-dynamics-365/blob/main/screenshots/HubSpot-Integrator-2.png?raw=true" width="45%"></img>
</div>

### 4. Configure Your First Sync

1. Go to "Get Started"
2. Choose the table that you want to sync:
   - Select from available standard tables
   - Or choose a custom table

<div align="center">
<img style="border-radius:10px" src="https://github.com/novalogica/hubspot-integrator-for-dynamics-365/blob/main/screenshots/HubSpot-Integrator-3.png?raw=true" width="100%"></img>
</div>

3. Select "Continue"
4. Click "Create Configurations"
5. Once the syncs are successfully created, click "Done"
6. If you want to map custom fields, edit the table sync. Otherwise, activate the table sync

<div align="center">
<img style="border-radius:10px" src="https://github.com/novalogica/hubspot-integrator-for-dynamics-365/blob/main/screenshots/HubSpot-Integrator-7.png?raw=true" width="100%"></img>
</div>

## Next Steps

After completing the initial setup:
- Review the [Security Roles](Security-Roles.md) documentation
- Configure additional tables as needed
- Set up custom field mappings
- Review [Performance Optimization](Performance-Optimization.md) guidelines

## Need Help?

If you encounter any issues during setup:
1. Check our [Troubleshooting Guide](Troubleshooting-Guide.md)
2. Review the error logs