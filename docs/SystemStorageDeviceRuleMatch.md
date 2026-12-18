# SystemStorageDeviceRuleMatch


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**model** | **str** | Shell pattern matched against the model of the drive. | [optional] 
**transport** | **str** | Transport of the drive, as reported in the drive state. | [optional] 
**vendor** | **str** | Shell pattern matched against the vendor of the drive. | [optional] 
**wwn_prefix** | **str** | Prefix of the WWN of the drive. | [optional] 

## Example

```python
from pyincusd.models.system_storage_device_rule_match import SystemStorageDeviceRuleMatch

# TODO update the JSON string below
json = "{}"
# create an instance of SystemStorageDeviceRuleMatch from a JSON string
system_storage_device_rule_match_instance = SystemStorageDeviceRuleMatch.from_json(json)
# print the JSON string representation of the object
print(SystemStorageDeviceRuleMatch.to_json())

# convert the object into a dict
system_storage_device_rule_match_dict = system_storage_device_rule_match_instance.to_dict()
# create an instance of SystemStorageDeviceRuleMatch from a dict
system_storage_device_rule_match_from_dict = SystemStorageDeviceRuleMatch.from_dict(system_storage_device_rule_match_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


