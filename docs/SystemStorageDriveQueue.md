# SystemStorageDriveQueue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fua** | **bool** |  | [optional] 
**max_sectors_kb** | **int** |  | [optional] 
**nr_requests** | **int** |  | [optional] 
**queue_depth** | **int** |  | [optional] 
**rotational** | **bool** |  | [optional] 
**rq_affinity** | **int** |  | [optional] 
**scheduler** | **str** |  | [optional] 
**write_cache** | **str** |  | [optional] 

## Example

```python
from pyincusd.models.system_storage_drive_queue import SystemStorageDriveQueue

# TODO update the JSON string below
json = "{}"
# create an instance of SystemStorageDriveQueue from a JSON string
system_storage_drive_queue_instance = SystemStorageDriveQueue.from_json(json)
# print the JSON string representation of the object
print(SystemStorageDriveQueue.to_json())

# convert the object into a dict
system_storage_drive_queue_dict = system_storage_drive_queue_instance.to_dict()
# create an instance of SystemStorageDriveQueue from a dict
system_storage_drive_queue_from_dict = SystemStorageDriveQueue.from_dict(system_storage_drive_queue_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


