## Great resources
* https://www.blueboxes.co.uk/working-with-tags-in-azure-resource-graph-explorer
* https://learn.microsoft.com/en-us/azure/governance/resource-graph/samples/starter?tabs=azure-cli

# Get Azure VM details - OS, Version, Type with subscription name with a join!
```
Resources
| join kind=leftouter (ResourceContainers | where type=='microsoft.resources/subscriptions' | project SubName=name, subscriptionId) on subscriptionId
| where type =~ 'Microsoft.Compute/virtualMachines'
//| extend os = tostring(split(properties['storageProfile']['imageReference']['id'],'/')[(-1)])
| project name, subscriptionId, SubName, properties['storageProfile']['osDisk']['osType'], properties['extended']['instanceView']['osName'], properties['extended']['instanceView']['osVersion']
```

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

# List all inbound and outbound NSG rules
```
resources
| where type =~ "microsoft.network/networksecuritygroups"
| join kind=leftouter (resourcecontainers | where type =='microsoft.resources/subscriptions' | project SubscriptionName=name, subscriptionId) on subscriptionId
|mv-expand rules=properties.securityRules
|extend direction=tostring(rules.properties.direction)
|extend priority=toint(rules.properties.priority)
|extend rule_name = rules.name
|extend nsg_name = name
|extend description=rules.properties.description
|extend destination_prefix=iif(rules.properties.destinationAddressPrefixes=='[]', rules.properties.destinationAddressPrefix, strcat_array(rules.properties.destinationAddressPrefixes, ","))
|extend destination_asgs=iif(isempty(rules.properties.destinationApplicationSecurityGroups), '', strcat_array(parse_json(rules.properties.destinationApplicationSecurityGroups), ","))
|extend destination=iif(isempty(destination_asgs), destination_prefix, destination_asgs)
|extend destination=iif(destination=='*', "Any", destination)
|extend destination_port=iif(isempty(rules.properties.destinationPortRange), strcat_array(rules.properties.destinationPortRanges,","), rules.properties.destinationPortRange)
|extend source_prefix=iif(rules.properties.sourceAddressPrefixes=='[]', rules.properties.sourceAddressPrefix, strcat_array(rules.properties.sourceAddressPrefixes, ","))
|extend source_asgs=iif(isempty(rules.properties.sourceApplicationSecurityGroups), "", strcat_array(parse_json(rules.properties.sourceApplicationSecurityGroups), ","))
|extend source=iif(isempty(source_asgs), source_prefix, tostring(source_asgs))
|extend source=iif(source=='*', 'Any', source)
|extend source_port=iif(isempty(rules.properties.sourcePortRange), strcat_array(rules.properties.sourcePortRanges,","), rules.properties.sourcePortRange)
|extend action=rules.properties.access
|extend subnets = strcat_array(properties.subnets, ",")
|project SubscriptionName, resourceGroup, nsg_name, rule_name, subnets, direction, priority, action, source, source_port, destination, destination_port, description, subscriptionId, id
|sort by SubscriptionName, resourceGroup asc, nsg_name, direction asc, priority asc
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

# TimeGenerated
```
Perf
| where TimeGenerated > ago(30d)
| count

Perf
| where TimeGenerated > now(-30d)
| count

Perf
| where TimeGenerated between (ago(30d)..ago(1d))
| count

Perf
| where TimeGenerated between (datetime(11-1-2022)..datetime(11-10-2022))
| count
```

# Summarize
```
Perf
| where TimeGenerated > now(-90d)
| summarize count() by bin(TimeGenerated,1d)
| render timechart 


UpdateSummary 
| where TimeGenerated > now(-2d)
| limit 100
| project TimeGenerated,TotalUpdatesMissing, SecurityUpdatesMissing, SubscriptionId, Computer
| summarize by Computer, TotalUpdatesMissing, SubscriptionId

VMComputer 
| where TimeGenerated > now(-30d)
| distinct DisplayName, OperatingSystemFamily, OperatingSystemFullName, TimeGenerated
| summarize count() by bin(TimeGenerated,1d)
| render timechart
```

# Extend
```
Perf 
| limit 5000
| extend k8inname = iff(CounterPath contains 'kubernetes', true, false)

```

# Tag KQL
```
ResourceContainers
| where type =~ 'microsoft.resources/subscriptions/resourcegroups'
| mvexpand tags
| extend tagKey = tostring(bag_keys(tags)[0])
| extend tagValue = tostring(tags[tagKey])
| where tagKey =~ "costcenter"
| where tagValue !startswith 'XXX'
| join kind=leftouter (resourcecontainers 
| where type=='microsoft.resources/subscriptions' 
| project SubcriptionName=name, subscriptionId) on subscriptionId
| project SubcriptionName, resourceGroup, tagKey, tagValue
```

# Back up
```
securityresources
| where type == "microsoft.security/assessments"
| where properties['displayName'] == "Azure Backup should be enabled for virtual machines"
| extend recommendationName=properties.displayName,
    resourceId=properties.resourceDetails.Id,
    source=properties.resourceDetails.Source,
    recommendationState=properties.status.code
    | project subscriptionId, resourceId, recommendationState
```

# Supported Locations within a Tenant
```
Resources
| join (ResourceContainers | where type=='microsoft.resources/subscriptions' | project SubName=name, subscriptionId) on subscriptionId
| project-away subscriptionId, subscriptionId1
| distinct  location
```

# Count of VMs with Defender Standard
```
Resources
| where type == 'microsoft.compute/virtualmachines'
| summarize resourceCount=count() by subscriptionId
| join (ResourceContainers | where type=='microsoft.resources/subscriptions' | project SubName=name, subscriptionId) on subscriptionId
| join (SecurityResources | where type == 'microsoft.security/pricings' and name == 'VirtualMachines' and properties.pricingTier == 'Standard' | project  subscriptionId= subscriptionId, Azure_Defender_plan= name, Status= properties.pricingTier) on subscriptionId
| project-away subscriptionId, subscriptionId1
| order by ['Azure_Defender_plan'] desc
| order by ['resourceCount'] desc
```

# Joining
```
Resources
| where type == 'microsoft.compute/virtualmachines'
| join (ResourceContainers | where type=='microsoft.resources/subscriptions' ) on subscriptionId
| join (securityresources  | where type=="microsoft.security/assessments") on subscriptionId
| where ['type'] == 'microsoft.compute/virtualmachines'
| where properties2['displayName'] contains "Azure Backup"
| where isempty(tags.backuprequired) or tags.backuprequired=="no"
| where properties1['managementGroupAncestorsChain'][0]['displayName'] startswith_cs("mg")
| project name, location, tags.backuprequired, properties2.displayName, properties1['managementGroupAncestorsChain'][0]['displayName']
```

# Identify Azure Defender Storage Plan
SecurityResources 
| where type == 'microsoft.security/pricings' and name =='StorageAccounts'
| project id, properties.pricingTier, properties.subPlan

# Report on Flowlog Setting, Workspace ID and Traffic Analytics Interval
resources
| where type == "microsoft.network/networkwatchers/flowlogs"
| extend flog=properties['flowAnalyticsConfiguration']['networkWatcherFlowAnalyticsConfiguration']
| project properties['targetResourceId'], flog['workspaceId'], flog['trafficAnalyticsInterval']


# Report from an Assignment
```
PolicyResources
| where properties.policyAssignmentId == '/providers/microsoft.management/managementgroups/mg/providers/microsoft.authorization/policyassignments/d8a6f2d1e1f2473db3e296cb'
| where type == 'microsoft.policyinsights/policystates'
| where properties.complianceState == 'NonCompliant'
| extend NonCompliantResourceId = properties.resourceId, PolicyAssignmentName = properties.policyAssignmentName
```

# Distinct VM names
```
PolicyResources
| where properties.policyAssignmentId == '/providers/microsoft.management/managementgroups/mg/providers/microsoft.authorization/policyassignments/d8a6f2d1e1f2473db3e296cb'
| where type == 'microsoft.policyinsights/policystates'
| where properties.complianceState == 'NonCompliant'
| extend vmname=tostring(split(tostring(properties.resourceId), "/")[-1])
| distinct vmname
```

# Count of containerRegistry Defender with Standard plan
```
SecurityResources | where type == 'microsoft.security/pricings'
| where name =='ContainerRegistry' and properties.pricingTier == 'Standard'
| project subscriptionId, name, properties.pricingTier
```

# Count of containers
```
SecurityResources | where type == 'microsoft.security/pricings'
//| distinct  name
| where name =='Containers' and properties.pricingTier == 'Standard'
| project subscriptionId, name, properties.pricingTier
```

# Kubernetes service - Defender
```
SecurityResources | where type == 'microsoft.security/pricings'
//| distinct  name
| where name =='KubernetesService' and properties.pricingTier == 'Standard'
| project subscriptionId, name, properties.pricingTier
```

# Virtual Machines - Defender
```
SecurityResources | where type == 'microsoft.security/pricings'
//| distinct  name
| where name =='VirtualMachines' and properties.pricingTier == 'Standard'
| project subscriptionId, name, properties.pricingTier
```

# Enable/Disable MSFT defender:
```
Set-AzSecurityPricing -Name "VirtualMachines" -PricingTier "Standard"
https://learn.microsoft.com/en-us/azure/defender-for-cloud/powershell-onboarding
```

# Azure Diagnostic logs -- got to LA for this one
```
// | distinct _ResourceId
AzureDiagnostics
| distinct ResourceId
| limit 50
```

# Split
```
AzureDiagnostics
| where ResourceType == "WORKFLOWS/RUNS/ACTIONS"
| distinct tostring(split(_ResourceId,"runs")[(0)])
```
