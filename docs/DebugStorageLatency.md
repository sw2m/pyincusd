# DebugStorageLatency


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**device** | **str** |  | [optional] 
**duration** | **int** |  | [optional] 
**operations** | [**List[DebugStorageLatencyOperation]**](https://github.com/anonhostpi/pyincusd/blob/v7.8.0/docs/DebugStorageLatencyOperation.md) |  | [optional] 

## Example

```python
from pyincusd.models.debug_storage_latency import DebugStorageLatency

# TODO update the JSON string below
json = "{}"
# create an instance of DebugStorageLatency from a JSON string
debug_storage_latency_instance = DebugStorageLatency.from_json(json)
# print the JSON string representation of the object
print(DebugStorageLatency.to_json())

# convert the object into a dict
debug_storage_latency_dict = debug_storage_latency_instance.to_dict()
# create an instance of DebugStorageLatency from a dict
debug_storage_latency_from_dict = DebugStorageLatency.from_dict(debug_storage_latency_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


