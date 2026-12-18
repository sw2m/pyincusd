# DebugPowerIdleState

The time is in microseconds and the share is the percentage of the total CPU time spent in the state.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** |  | [optional] 
**disabled** | **bool** |  | [optional] 
**entries** | **int** |  | [optional] 
**exit_latency** | **int** |  | [optional] 
**name** | **str** |  | [optional] 
**share** | **float** |  | [optional] 
**time** | **int** |  | [optional] 

## Example

```python
from pyincusd.models.debug_power_idle_state import DebugPowerIdleState

# TODO update the JSON string below
json = "{}"
# create an instance of DebugPowerIdleState from a JSON string
debug_power_idle_state_instance = DebugPowerIdleState.from_json(json)
# print the JSON string representation of the object
print(DebugPowerIdleState.to_json())

# convert the object into a dict
debug_power_idle_state_dict = debug_power_idle_state_instance.to_dict()
# create an instance of DebugPowerIdleState from a dict
debug_power_idle_state_from_dict = DebugPowerIdleState.from_dict(debug_power_idle_state_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


