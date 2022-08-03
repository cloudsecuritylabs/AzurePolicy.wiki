# Declare variable
## Note for location use compressed version.
```
location="EastUS2"
name="rg-test-CMK"

# Create RG
az group create --location $location \
                --name $name \
                --tags 'costcenter=ushub' 'deploymenttype=new' 'lifecycle=prod' 'product=ccoe' 'image=controlled'

# Delete RG
az group delete -n $name
```