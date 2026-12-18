# DebugPowerFrequency


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**average** | **int** |  | [optional] 
**maximum** | **int** |  | [optional] 
**minimum** | **int** |  | [optional] 

## Example

```python
from pyincusd.models.debug_power_frequency import DebugPowerFrequency

# TODO update the JSON string below
json = "{}"
# create an instance of DebugPowerFrequency from a JSON string
debug_power_frequency_instance = DebugPowerFrequency.from_json(json)
# print the JSON string representation of the object
print(DebugPowerFrequency.to_json())

# convert the object into a dict
debug_power_frequency_dict = debug_power_frequency_instance.to_dict()
# create an instance of DebugPowerFrequency from a dict
debug_power_frequency_from_dict = DebugPowerFrequency.from_dict(debug_power_frequency_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


