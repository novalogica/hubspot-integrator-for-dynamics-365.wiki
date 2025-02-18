This guide covers the import and export functionality of the HubSpot Integrator, allowing you to transfer configurations between environments.

## Overview

The Import/Export functionality enables you to:
- Export all table sync configurations at once
- Export individual table sync configurations
- Import configurations into any Dynamics 365 environment
- Maintain consistent settings across environments

<div align="center">
<img src="https://github.com/novalogica/hubspot-integrator-for-dynamics-365/blob/main/screenshots/HubSpot-Integrator-8.png?raw=true" width="100%"></img>
</div>

## Export Configurations

### Exporting All Configurations

1. Navigate to Table Syncs
2. Select Export All Configurations Button
4. After that the configuration file will be saved in your PC

### Exporting Individual Configurations

1. Navigate to Table Syncs
2. Select specific configuration
3. Click Export Button
4. After that the configuration file will be saved in your PC

### Table Sync JSON Example

Below is an example of an exported table sync configuration that can be imported into the system:

```json
{
  "d365Table": "contact",
  "hubspotTable": "contacts",
  "batchSize": 100,
  "integrationDirection": {
    "value": 1,
    "name": "➡️ Dataverse to HubSpot"
  },
  "attributeMappings": [
    {
      "attributes": {
        "d365": {
          "displayName": null,
          "logicalName": "firstname",
          "dataType": "String",
          "options": null
        },
        "hubspot": {
          "displayName": null,
          "logicalName": "firstname",
          "dataType": "text",
          "options": null
        },
        "isMatchingKey": false,
        "associationLabel": null,
        "defaultValue": null
      },
      "valueMappings": []
    },
    {
      "attributes": {
        "d365": {
          "displayName": null,
          "logicalName": "lastname",
          "dataType": "String",
          "options": null
        },
        "hubspot": {
          "displayName": null,
          "logicalName": "lastname",
          "dataType": "text",
          "options": null
        },
        "isMatchingKey": false,
        "associationLabel": null,
        "defaultValue": null
      },
      "valueMappings": []
    }
  ],
  "dataFilter": {
    "filterGroups": [
      {
        "filters": [
          {
            "propertyName": "hs_lead_status",
            "operator": "NEQ",
            "value": "OPEN_DEAL"
          }
        ]
      }
    ]
  },
  "viewFilter": {
    "id": "a7405842-e116-4c5e-b1a2-3b075997f4c3",
    "name": "Active Contacts",
    "fetchXML": "<fetch version=\"1.0\" output-format=\"xml-platform\" mapping=\"logical\" savedqueryid=\"00000000-0000-0000-00aa-000010001004\"><entity name=\"contact\"><attribute name=\"fullname\" /><order attribute=\"fullname\" descending=\"false\" /><attribute name=\"parentcustomerid\" /><filter type=\"and\"><condition attribute=\"statecode\" operator=\"eq\" value=\"0\" /></filter><attribute name=\"telephone1\" /><attribute name=\"emailaddress1\" /><attribute name=\"contactid\" /></entity></fetch>"
  }
}
```

## Import Configurations

### Importing Configurations

1. Navigate to Table Syncs
2. Select "Upload Config"
3. Upload JSON file
4. Review and confirm setting

<div align="center">
<img style="border-radius:10px" src="https://github.com/novalogica/hubspot-integrator-for-dynamics-365/blob/main/screenshots/HubSpot-Integrator-4.png?raw=true" width="45%"></img>
<img style="border-radius:10px" src="https://github.com/novalogica/hubspot-integrator-for-dynamics-365/blob/main/screenshots/HubSpot-Integrator-5.png?raw=true" width="45%"></img>
</div>