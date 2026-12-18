# DebugPower

Idle state use covers the requested duration, or the time since boot when it is zero.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cpus** | **int** |  | [optional] 
**duration** | **int** |  | [optional] 
**frequency** | [**DebugPowerFrequency**](https://github.com/anonhostpi/pyincusd/blob/v7.8.0/docs/DebugPowerFrequency.md) |  | [optional] 
**idle_driver** | **str** |  | [optional] 
**idle_governor** | **str** |  | [optional] 
**idle_states** | [**List[DebugPowerIdleState]**](https://github.com/anonhostpi/pyincusd/blob/v7.8.0/docs/DebugPowerIdleState.md) |  | [optional] 

## Example

```python
from pyincusd.models.debug_power import DebugPower

# TODO update the JSON string below
json = "{}"
# create an instance of DebugPower from a JSON string
debug_power_instance = DebugPower.from_json(json)
# print the JSON string representation of the object
print(DebugPower.to_json())

# convert the object into a dict
debug_power_dict = debug_power_instance.to_dict()
# create an instance of DebugPower from a dict
debug_power_from_dict = DebugPower.from_dict(debug_power_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


