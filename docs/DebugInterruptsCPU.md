# DebugInterruptsCPU


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | [optional] 
**id** | **int** |  | [optional] 

## Example

```python
from pyincusd.models.debug_interrupts_cpu import DebugInterruptsCPU

# TODO update the JSON string below
json = "{}"
# create an instance of DebugInterruptsCPU from a JSON string
debug_interrupts_cpu_instance = DebugInterruptsCPU.from_json(json)
# print the JSON string representation of the object
print(DebugInterruptsCPU.to_json())

# convert the object into a dict
debug_interrupts_cpu_dict = debug_interrupts_cpu_instance.to_dict()
# create an instance of DebugInterruptsCPU from a dict
debug_interrupts_cpu_from_dict = DebugInterruptsCPU.from_dict(debug_interrupts_cpu_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


