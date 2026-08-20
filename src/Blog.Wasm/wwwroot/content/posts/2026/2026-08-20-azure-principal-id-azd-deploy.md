---
title: How to get your Principal Id from Azure to set variables for azd deploy
slug: azure-principal-id-azd-deploy
author: agriffard
pubDatetime: 2026-08-20T12:00:00Z
categories: [HowTo]
tags: [Azure, Azd, Cli]
description: Retrieve the Principal Id of the signed-in Azure user with the Azure CLI and use it to set environment variables for azd deployments.
---

When deploying with the [Azure Developer CLI (azd)](https://learn.microsoft.com/azure/developer/azure-developer-cli/), some Bicep templates require the **Principal Id** of the signed-in user, for example to assign RBAC roles on resources like Key Vault or Storage.

## Get the Principal Id

Use the Azure CLI to get the object id of the currently signed-in user:

```bash
az ad signed-in-user show --query id -o tsv
```

This returns the Entra ID (Azure AD) object id, e.g. `00000000-0000-0000-0000-000000000000`.

## Set it as an azd environment variable

Pass the value to your azd environment:

```bash
azd env set AZURE_PRINCIPAL_ID $(az ad signed-in-user show --query id -o tsv)
```

On PowerShell:

```powershell
azd env set AZURE_PRINCIPAL_ID (az ad signed-in-user show --query id -o tsv)
```

## Use it in your Bicep template

Declare a parameter in `main.bicep` and map it in `main.parameters.json`:

```bicep
param principalId string
```

```json
{
  "parameters": {
	"principalId": {
	  "value": "${AZURE_PRINCIPAL_ID}"
	}
  }
}
```

Then run your deployment as usual:

```bash
azd up
```

The role assignments in your infrastructure will now target your own account, letting you access the provisioned resources right after deployment.
