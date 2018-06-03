Welcome to the AzureDocker wiki!

## Deployment using Azure CLI

Assuming that a resource group has been created and its name is assigned to an environmental variable called "RGNAME", the following example shows how to create a web application using a Docker image from Docker Hub:
```bash
az webapp create --resource-group $RGNAME --plan aiohttpguniuvloop-dev-westeurope-plan --name aiohttpgunicornuvloop-dev-euw-app --deployment-container-image-name robertoprevato/aiohttpgunicorn:0.1
```
