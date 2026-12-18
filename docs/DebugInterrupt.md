# DebugInterrupt


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**affinity** | **str** |  | [optional] 
**chip** | **str** |  | [optional] 
**count** | **int** |  | [optional] 
**cpus** | **Dict[str, int]** |  | [optional] 
**devices** | **List[str]** |  | [optional] 
**effective_affinity** | **str** |  | [optional] 
**id** | **int** |  | [optional] 
**numa_node** | **int** |  | [optional] 

## Example

```python
from pyincusd.models.debug_interrupt import DebugInterrupt

# TODO update the JSON string below
json = "{}"
# create an instance of DebugInterrupt from a JSON string
debug_interrupt_instance = DebugInterrupt.from_json(json)
# print the JSON string representation of the object
print(DebugInterrupt.to_json())

# convert the object into a dict
debug_interrupt_dict = debug_interrupt_instance.to_dict()
# create an instance of DebugInterrupt from a dict
debug_interrupt_from_dict = DebugInterrupt.from_dict(debug_interrupt_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


