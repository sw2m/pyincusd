# DebugStorageLatencyOperation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**average** | **int** |  | [optional] 
**count** | **int** |  | [optional] 
**histogram** | [**List[DebugStorageLatencyBucket]**](https://github.com/anonhostpi/pyincusd/blob/v7.8.0/docs/DebugStorageLatencyBucket.md) |  | [optional] 
**maximum** | **int** |  | [optional] 
**minimum** | **int** |  | [optional] 
**operation** | **str** |  | [optional] 
**p50** | **int** |  | [optional] 
**p95** | **int** |  | [optional] 
**p99** | **int** |  | [optional] 

## Example

```python
from pyincusd.models.debug_storage_latency_operation import DebugStorageLatencyOperation

# TODO update the JSON string below
json = "{}"
# create an instance of DebugStorageLatencyOperation from a JSON string
debug_storage_latency_operation_instance = DebugStorageLatencyOperation.from_json(json)
# print the JSON string representation of the object
print(DebugStorageLatencyOperation.to_json())

# convert the object into a dict
debug_storage_latency_operation_dict = debug_storage_latency_operation_instance.to_dict()
# create an instance of DebugStorageLatencyOperation from a dict
debug_storage_latency_operation_from_dict = DebugStorageLatencyOperation.from_dict(debug_storage_latency_operation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


