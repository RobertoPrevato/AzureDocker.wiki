# Welcome to the AzureDocker wiki!

## Note 2018-06-03
Changes that were introduced in the last months make the ARM templates in this repository not valid anymore. Container Settings option is missing from the portal when using these arm templates. As alternative solution, applications using containers from Docker Hub can be deployed using Azure CLI, like described below.

## Deployment using Azure CLI

Assuming that a resource group has been created and its name is assigned to an environmental variable called "RGNAME", the following example shows how to create a web application using a Docker image from Docker Hub:
```bash
az webapp create --resource-group $RGNAME --plan aiohttpguniuvloop-dev-westeurope-plan --name aiohttpgunicornuvloop-dev-euw-app --deployment-container-image-name robertoprevato/aiohttpgunicorn:0.1
```
