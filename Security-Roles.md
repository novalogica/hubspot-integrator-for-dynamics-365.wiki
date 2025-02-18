This document outlines the security roles and permissions required for using the HubSpot Integrator for Dynamics 365.

## Available Security Roles

### Required Roles
Users must have one of the following security roles to use the HubSpot Integrator app:

1. `System Administrator`
   - Full system access
   - Can configure all aspects of the integration
   - Can manage other users' access

2. `System Customizer`
   - Can configure integration settings
   - Can create and modify mappings
   - Limited system administration access

3. `[ADMIN] - HubSpot Integrator App`
   - Dedicated role for integration management
   - Recommended for integration administrators

## Role Permissions

### `[ADMIN] - HubSpot Integrator App`

- Configuring sync settings
- Managing table mappings
- Monitoring sync status
- Viewing error logs
- Importing/Exporting configurations

## Setting Up Security Roles

### Assigning the `[ADMIN] - HubSpot Integrator App` Role

1. Navigate to Advanced Settings
2. Select Security Roles
3. Choose the user to assign the role
4. Add the `[ADMIN] - HubSpot Integrator App` role
5. Save changes