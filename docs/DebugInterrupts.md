# DebugInterrupts

Counts cover the requested duration, or the time since boot when it is zero.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**balancing** | **bool** |  | [optional] 
**cpus** | [**List[DebugInterruptsCPU]**](https://github.com/anonhostpi/pyincusd/blob/v7.8.0/docs/DebugInterruptsCPU.md) |  | [optional] 
**duration** | **int** |  | [optional] 
**interrupts** | [**List[DebugInterrupt]**](https://github.com/anonhostpi/pyincusd/blob/v7.8.0/docs/DebugInterrupt.md) |  | [optional] 

## Example

```python
from pyincusd.models.debug_interrupts import DebugInterrupts

# TODO update the JSON string below
json = "{}"
# create an instance of DebugInterrupts from a JSON string
debug_interrupts_instance = DebugInterrupts.from_json(json)
# print the JSON string representation of the object
print(DebugInterrupts.to_json())

# convert the object into a dict
debug_interrupts_dict = debug_interrupts_instance.to_dict()
# create an instance of DebugInterrupts from a dict
debug_interrupts_from_dict = DebugInterrupts.from_dict(debug_interrupts_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


