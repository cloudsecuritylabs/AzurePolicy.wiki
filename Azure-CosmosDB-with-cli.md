```
# Declare variable
location="EastUS2"
name="rg-test-CMK"
az cosmosdb create --name aztestcosmos \
                   --resource-group $name \
                   --enable-public-network false
```