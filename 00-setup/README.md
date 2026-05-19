# Lab 00 — Environment Setup

## Azure CLI

```bash
# Install (Ubuntu/Debian)
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash

# Login & set subscription
az login
az account set --subscription "Your Subscription Name"
az account show
```

## VS Code Extensions
- Azure Tools
- Bicep
- Azure CLI Tools
- ARM Template Viewer

## Handy Aliases

```bash
alias azrg="az group list -o table"
alias azloc="az account list-locations -o table"
```
