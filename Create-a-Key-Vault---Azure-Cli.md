# Create a Key Vault
```
# Declare variable
location="EastUS2"
rgname="rg-test-CMK"
kvname="az-kv-cmk-test"

az keyvault create --location $location \
                    --name $kvname \
                    --resource-group $rgname \
                    --enable-purge-protection true \
                    --enable-soft-delete true \
                    --default-action deny
```