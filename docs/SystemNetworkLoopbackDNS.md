# SystemNetworkLoopbackDNS

SystemNetworkLoopbackDNS contains the DNS configuration of a loopback interface. It applies to the whole system, as a loopback interface is always up.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**nameservers** | **List[str]** |  | [optional] 
**search_domains** | **List[str]** |  | [optional] 

## Example

```python
from pyincusd.models.system_network_loopback_dns import SystemNetworkLoopbackDNS

# TODO update the JSON string below
json = "{}"
# create an instance of SystemNetworkLoopbackDNS from a JSON string
system_network_loopback_dns_instance = SystemNetworkLoopbackDNS.from_json(json)
# print the JSON string representation of the object
print(SystemNetworkLoopbackDNS.to_json())

# convert the object into a dict
system_network_loopback_dns_dict = system_network_loopback_dns_instance.to_dict()
# create an instance of SystemNetworkLoopbackDNS from a dict
system_network_loopback_dns_from_dict = SystemNetworkLoopbackDNS.from_dict(system_network_loopback_dns_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


