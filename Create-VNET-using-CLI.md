# Create VNET using CLI
* Azure documentation - https://docs.microsoft.com/en-us/azure/virtual-network/quick-create-cli

```
az group create \
    --name CreateVNetQS-rg \
    --location eastus
```

```
az network vnet create \
  --name myVNet \
  --resource-group CreateVNetQS-rg \
  --subnet-name default
```

```
az vm create \
  --resource-group CreateVNetQS-rg \
  --name myVM1 \
  --image UbuntuLTS \
  --generate-ssh-keys \
  --public-ip-address myPublicIP-myVM1 \
  --no-wait
```