# Calculate Average Security score!
```
import requests
import adal
tenant_id = 'your tid'
application_id = 'your aphid'
application_secret = 'your app secret' # move this to KV

authentication_endpoint = 'https://login.microsoftonline.com/'
resource  = 'https://management.core.windows.net/'

# get an Azure access token using the adal library
context = adal.AuthenticationContext(authentication_endpoint + tenant_id)
token_response = context.acquire_token_with_client_credentials(resource, application_id, application_secret)
access_token = token_response.get('accessToken')

# We are using Azure Resource Graph
arg_endpoint = 'https://management.azure.com/providers/Microsoft.ResourceGraph/resources?api-version=2021-03-01'
headers = {"Authorization": 'Bearer ' + access_token}


def process_file():
    final_security_score = []
    query_dict = {"query":
                      "securityresources| where type == 'microsoft.security/securescores'",
                  }
    json_output = requests.post(arg_endpoint, json=query_dict, headers=headers).json()
    print(json_output['totalRecords'])
    print(json_output['count'])
    data = json_output['data']
    for item in data:
        final_security_score.append(item['properties']['score']['percentage'])
    while True:
        try:
            skiptoken = json_output['$skipToken']
            print(skiptoken)
            query_dict = {
                            "query":
                                  "securityresources| where type == 'microsoft.security/securescores'",
                            "options":
                                {
                                  "$skipToken": skiptoken
                                }
                          }
            json_output = requests.post(arg_endpoint, json=query_dict, headers=headers).json()
            print(json_output['totalRecords'])
            print(json_output['count'])
            data = json_output['data']
            for item in data:
                final_security_score(item['properties']['score']['percentage'])
        except KeyError:
            print("exit here!")
            print(len(final_security_score))
            average_score = sum(final_security_score)*100/len(final_security_score)
            print(f"The average security score is : {average_score:.2f}")
            break

process_file()
```