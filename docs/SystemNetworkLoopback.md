# SystemNetworkLoopback

SystemNetworkLoopback contains information about a loopback interface, a dummy interface whose addresses are local to the system on every interface.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**addresses** | **List[str]** |  | [optional] 
**dns** | [**SystemNetworkLoopbackDNS**](https://github.com/anonhostpi/pyincusd/blob/v7.8.0/docs/SystemNetworkLoopbackDNS.md) |  | [optional] 
**name** | **str** |  | [optional] 

## Example

```python
from pyincusd.models.system_network_loopback import SystemNetworkLoopback

# TODO update the JSON string below
json = "{}"
# create an instance of SystemNetworkLoopback from a JSON string
system_network_loopback_instance = SystemNetworkLoopback.from_json(json)
# print the JSON string representation of the object
print(SystemNetworkLoopback.to_json())

# convert the object into a dict
system_network_loopback_dict = system_network_loopback_instance.to_dict()
# create an instance of SystemNetworkLoopback from a dict
system_network_loopback_from_dict = SystemNetworkLoopback.from_dict(system_network_loopback_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


