# Get subscription list - ID and Name
```
    resourcecontainers
    | where type == 'microsoft.resources/subscriptions'
    | project subscriptionId, subscriptionName = name
```

# List subnets with UDRs
```
resources
| where type =~ "Microsoft.Network/routeTables"
| mv-expand rules = properties.routes
| join kind=leftouter (resourcecontainers 
| where type=='microsoft.resources/subscriptions' 
| project SubcriptionName=name, subscriptionId) on subscriptionId
| extend subnet_name = split((split(tostring(properties.subnets), '/'))[10], '"')[0]
| extend addressPrefix = tostring(rules.properties.addressPrefix)
| extend nextHopType = tostring(rules.properties.nextHopType)
| extend nextHopIpAddress = tostring(rules.properties.nextHopIpAddress)
| extend hasBgpOverride = tostring(rules.properties.hasBgpOverride)
| extend provisioningState = tostring(rules.properties.provisioningState)
| extend udrname = rules.name
| extend rtname = name
| project SubcriptionName, resourceGroup, subnet_name, rtname, udrname, addressPrefix, nextHopType, nextHopIpAddress, provisioningState, hasBgpOverride
| sort by SubcriptionName, resourceGroup asc, rtname asc, addressPrefix asc
```

# Subnets without any route table
```
resources
| where type == "microsoft.network/virtualnetworks"
| project vnetName = name, subnets = (properties.subnets)
| mvexpand subnets
| extend subnetName = (subnets.name)
| extend hasRouteTable = isnotnull(subnets.properties.routeTable)
| where hasRouteTable == 0
| project vnetName, subnetName
```

# Subnets with no route table V2
```
resources
| join kind=leftouter (ResourceContainers | where type=='microsoft.resources/subscriptions' | project SubName=name, subscriptionId) on subscriptionId
| where type == "microsoft.network/virtualnetworks"
| project vnetName = name, subnets = (properties.subnets), SubName
| mvexpand subnets
| extend subnetName = (subnets.name)
| extend hasRouteTable = isnotnull(subnets.properties.routeTable)
| extend subscripitonName = SubName
| where hasRouteTable == 0
| project vnetName, subnetName, subscripitonName
```

# Subnets with no routes with location
```
resources
| join kind=leftouter (ResourceContainers | where type=='microsoft.resources/subscriptions' | project SubName=name, subscriptionId) on subscriptionId
| where type == "microsoft.network/virtualnetworks"
| project vnetName = name, Location= location, subnets = (properties.subnets), SubName
| mvexpand subnets
| extend subnetName = (subnets.name)
| extend hasRouteTable = isnotnull(subnets.properties.routeTable)
| extend subscripitonName = SubName
| where hasRouteTable == 0
| project vnetName, subnetName, subscripitonName, Location
```



# Subnets with PE endpoint configuration report
```
resources
| join kind=leftouter (ResourceContainers | where type=='microsoft.resources/subscriptions' | project SubName=name, subscriptionId) on subscriptionId
| where type == "microsoft.network/virtualnetworks"
| project vnetName = name, Location= location, subnets = (properties.subnets),  SubName
| mvexpand subnets
| extend subnetName = (subnets.name)
| extend pe = subnets.properties.privateEndpointNetworkPolicies
| extend subscripitonName = SubName
| where pe == 'Disabled'
| project vnetName, subnetName, subscripitonName, pe, Location
```


# Flow logs with Traffic analysis
```
Resources 
| where type =~ 'Microsoft.Network/networkWatchers/flowlogs' 
| extend provisioningState = parse_json(properties).provisioningState 
| extend workspaceResourceId = tostring(parse_json(parse_json(parse_json(properties).flowAnalyticsConfiguration).networkWatcherFlowAnalyticsConfiguration).workspaceResourceId) 
| extend targetResourceId = tostring(parse_json(properties).targetResourceId) 
| where workspaceResourceId != "" and provisioningState == "Succeeded" 
| project ["NSG with Traffic Analytics"]=targetResourceId
```