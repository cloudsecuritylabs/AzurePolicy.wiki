# Useful resource when you have many subscriptions
https://adatis.co.uk/converting-json-with-nested-arrays-into-csv-in-azure-logic-apps-by-using-array-variable/
### Format datetime
https://www.tech-findings.com/2022/05/how-to-get-current-date-in-logic-app.html
### Loop over
https://powerusers.microsoft.com/t5/Building-Flows/GET-Restful-API-Loop-through-offset-requests/m-p/827130#M115608

# Get Public IP list Logic App
```
{
    "definition": {
        "$schema": "https://schema.management.azure.com/providers/Microsoft.Logic/schemas/2016-06-01/workflowdefinition.json#",
        "actions": {
            "Create_CSV_table": {
                "inputs": {
                    "format": "CSV",
                    "from": "@variables('ip_master_list')"
                },
                "runAfter": {
                    "For_each_subscription_try_using_ARM_to_list_public_IPs": [
                        "Succeeded"
                    ]
                },
                "type": "Table"
            },
            "For_each_subscription_try_using_ARM_to_list_public_IPs": {
                "actions": {
                    "For_each_iteration,_update_IP_Master_array": {
                        "actions": {
                            "Append_to_array_variable": {
                                "inputs": {
                                    "name": "ip_master_list",
                                    "value": "@outputs('Compose')"
                                },
                                "runAfter": {
                                    "Compose": [
                                        "Succeeded"
                                    ]
                                },
                                "type": "AppendToArrayVariable"
                            },
                            "Compose": {
                                "inputs": {
                                    "id": "@{items('For_each_iteration,_update_IP_Master_array')?['id']}",
                                    "name": " @{items('For_each_iteration,_update_IP_Master_array')?['name']}",
                                    "subscription-name": "@{items('For_each_subscription_try_using_ARM_to_list_public_IPs')?['displayName']}",
                                    "subscripton-id": "@{items('For_each_subscription_try_using_ARM_to_list_public_IPs')?['subscriptionId']}"
                                },
                                "runAfter": {},
                                "type": "Compose"
                            },
                            "Increment_variable": {
                                "inputs": {
                                    "name": "ip_counter",
                                    "value": 1
                                },
                                "runAfter": {
                                    "Append_to_array_variable": [
                                        "Succeeded"
                                    ]
                                },
                                "type": "IncrementVariable"
                            }
                        },
                        "foreach": "@body('List_resources_by_subscription_-_This_is_Azure_Resource_Manager')?['value']",
                        "runAfter": {
                            "List_resources_by_subscription_-_This_is_Azure_Resource_Manager": [
                                "Succeeded"
                            ]
                        },
                        "type": "Foreach"
                    },
                    "List_resources_by_subscription_-_This_is_Azure_Resource_Manager": {
                        "inputs": {
                            "host": {
                                "connection": {
                                    "name": "@parameters('$connections')['arm']['connectionId']"
                                }
                            },
                            "method": "get",
                            "path": "/subscriptions/@{encodeURIComponent(items('For_each_subscription_try_using_ARM_to_list_public_IPs')?['subscriptionId'])}/resources",
                            "queries": {
                                "$filter": "resourcetype eq 'Microsoft.Network/publicIPAddresses'",
                                "x-ms-api-version": "2016-06-01"
                            }
                        },
                        "runAfter": {},
                        "type": "ApiConnection"
                    }
                },
                "foreach": "@body('List_subscriptions')?['value']",
                "runAfter": {
                    "List_subscriptions": [
                        "Succeeded"
                    ]
                },
                "type": "Foreach"
            },
            "Initialize_variable": {
                "inputs": {
                    "variables": [
                        {
                            "name": "ip_counter",
                            "type": "integer",
                            "value": 0
                        }
                    ]
                },
                "runAfter": {
                    "Initialize_variable_2": [
                        "Succeeded"
                    ]
                },
                "type": "InitializeVariable"
            },
            "Initialize_variable_-_create_an_array": {
                "inputs": {
                    "variables": [
                        {
                            "name": "ip_master_list",
                            "type": "array"
                        }
                    ]
                },
                "runAfter": {},
                "type": "InitializeVariable"
            },
            "Initialize_variable_2": {
                "inputs": {
                    "variables": [
                        {
                            "name": "final_ip_detail_array",
                            "type": "array"
                        }
                    ]
                },
                "runAfter": {
                    "Initialize_variable_-_create_an_array": [
                        "Succeeded"
                    ]
                },
                "type": "InitializeVariable"
            },
            "List_subscriptions": {
                "inputs": {
                    "host": {
                        "connection": {
                            "name": "@parameters('$connections')['arm']['connectionId']"
                        }
                    },
                    "method": "get",
                    "path": "/subscriptions",
                    "queries": {
                        "x-ms-api-version": "2016-06-01"
                    }
                },
                "runAfter": {
                    "Initialize_variable": [
                        "Succeeded"
                    ]
                },
                "type": "ApiConnection"
            },
            "Send_an_email_(V2)": {
                "inputs": {
                    "body": {
                        "Attachments": [
                            {
                                "ContentBytes": "@{base64(body('Create_CSV_table'))}",
                                "Name": "iplist.csv"
                            }
                        ],
                        "Body": "<p>The total number of public IPs in the YOUR tenant is: @{variables('ip_counter')} as of @{utcNow()}<br>\n</p>",
                        "Importance": "Normal",
                        "Subject": "Public IP List - YOUR Tenant @{utcNow()} ",
                        "To": "your.email@your.com"
                    },
                    "host": {
                        "connection": {
                            "name": "@parameters('$connections')['office365']['connectionId']"
                        }
                    },
                    "method": "post",
                    "path": "/v2/Mail"
                },
                "runAfter": {
                    "Create_CSV_table": [
                        "Succeeded"
                    ]
                },
                "type": "ApiConnection"
            }
        },
        "contentVersion": "1.0.0.0",
        "outputs": {},
        "parameters": {
            "$connections": {
                "defaultValue": {},
                "type": "Object"
            }
        },
        "triggers": {
            "Recurrence": {
                "evaluatedRecurrence": {
                    "frequency": "Month",
                    "interval": 1
                },
                "recurrence": {
                    "frequency": "Month",
                    "interval": 1
                },
                "type": "Recurrence"
            }
        }
    },
    "parameters": {
        "$connections": {
            "value": {
                "arm": {
                    "connectionId": "/subscriptions/YOURSUBID/resourceGroups/YOUR_RG/providers/Microsoft.Web/connections/arm-1",
                    "connectionName": "arm-1",
                    "connectionProperties": {
                        "authentication": {
                            "type": "ManagedServiceIdentity"
                        }
                    },
                    "id": "/subscriptions/YOURSUBID/providers/Microsoft.Web/locations/eastus2/managedApis/arm"
                },
                "office365": {
                    "connectionId": "/subscriptions/YOURSUBID/resourceGroups/YOUR_RG/providers/Microsoft.Web/connections/office365",
                    "connectionName": "office365",
                    "id": "/subscriptions/YOURSUBID/providers/Microsoft.Web/locations/eastus2/managedApis/office365"
                }
            }
        }
    }
}
```

