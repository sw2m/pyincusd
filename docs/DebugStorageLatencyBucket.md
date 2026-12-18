# DebugStorageLatencyBucket

The bound is in microseconds, with zero standing for no upper bound.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | [optional] 
**up_to** | **int** |  | [optional] 

## Example

```python
from pyincusd.models.debug_storage_latency_bucket import DebugStorageLatencyBucket

# TODO update the JSON string below
json = "{}"
# create an instance of DebugStorageLatencyBucket from a JSON string
debug_storage_latency_bucket_instance = DebugStorageLatencyBucket.from_json(json)
# print the JSON string representation of the object
print(DebugStorageLatencyBucket.to_json())

# convert the object into a dict
debug_storage_latency_bucket_dict = debug_storage_latency_bucket_instance.to_dict()
# create an instance of DebugStorageLatencyBucket from a dict
debug_storage_latency_bucket_from_dict = DebugStorageLatencyBucket.from_dict(debug_storage_latency_bucket_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


