---
title: How to provision Azure infrastructure with Bicep and azd
slug: provision-azure-infrastructure-bicep-azd
author: agriffard
pubDatetime: 2026-08-13T12:00:00Z
categories: [HowTo]
tags: [Azure, Azd, Bicep]
description: Provision Azure infrastructure as code with Bicep templates and the Azure Developer CLI (azd), from project initialization to deployment.
---

The [Azure Developer CLI (azd)](https://learn.microsoft.com/azure/developer/azure-developer-cli/) combined with [Bicep](https://learn.microsoft.com/azure/azure-resource-manager/bicep/) lets you describe your Azure infrastructure as code and provision it with a single command.

## Project structure

An azd project expects an `azure.yaml` file at the root and an `infra` folder containing your Bicep templates:

```text
├── azure.yaml
├── infra
│   ├── main.bicep
│   └── main.parameters.json
└── src
```

## Define azure.yaml

The `azure.yaml` file describes your application and its services:

```yaml
name: my-app
services:
  web:
	project: ./src/Web
	language: dotnet
	host: appservice
```

## Write the Bicep template

The `infra/main.bicep` file is the entry point. azd provides standard parameters like `environmentName` and `location`:

```bicep
targetScope = 'subscription'

param environmentName string
param location string

var tags = { 'azd-env-name': environmentName }

resource rg 'Microsoft.Resources/resourceGroups@2024-03-01' = {
  name: 'rg-${environmentName}'
  location: location
  tags: tags
}

module resources 'resources.bicep' = {
  name: 'resources'
  scope: rg
  params: {
	location: location
	tags: tags
  }
}
```

Map the parameters in `infra/main.parameters.json`:

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentParameters.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
	"environmentName": {
	  "value": "${AZURE_ENV_NAME}"
	},
	"location": {
	  "value": "${AZURE_LOCATION}"
	}
  }
}
```

## Initialize the environment

Create a new azd environment and sign in:

```bash
azd auth login
azd env new my-app-dev
```

## Provision the infrastructure

Run the provision command to deploy the Bicep templates:

```bash
azd provision
```

azd creates the resource group and all resources defined in your templates. To provision **and** deploy your application code in one step, use:

```bash
azd up
```

## Clean up

When you no longer need the resources, delete everything with:

```bash
azd down
```
