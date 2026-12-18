# SystemStorageDeviceRule


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**match** | [**SystemStorageDeviceRuleMatch**](https://github.com/anonhostpi/pyincusd/blob/v7.8.0/docs/SystemStorageDeviceRuleMatch.md) |  | [optional] 
**max_sectors_kb** | **int** |  | [optional] 
**nr_requests** | **int** |  | [optional] 
**queue_depth** | **int** |  | [optional] 
**scheduler** | **str** |  | [optional] 
**write_cache** | **str** |  | [optional] 

## Example

```python
from pyincusd.models.system_storage_device_rule import SystemStorageDeviceRule

# TODO update the JSON string below
json = "{}"
# create an instance of SystemStorageDeviceRule from a JSON string
system_storage_device_rule_instance = SystemStorageDeviceRule.from_json(json)
# print the JSON string representation of the object
print(SystemStorageDeviceRule.to_json())

# convert the object into a dict
system_storage_device_rule_dict = system_storage_device_rule_instance.to_dict()
# create an instance of SystemStorageDeviceRule from a dict
system_storage_device_rule_from_dict = SystemStorageDeviceRule.from_dict(system_storage_device_rule_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


