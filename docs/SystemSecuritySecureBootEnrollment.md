# SystemSecuritySecureBootEnrollment


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**file** | **str** |  | [optional] 
**fingerprint** | **str** |  | [optional] 
**signature_guid** | **str** |  | [optional] 
**type** | **str** |  | [optional] 

## Example

```python
from pyincusd.models.system_security_secure_boot_enrollment import SystemSecuritySecureBootEnrollment

# TODO update the JSON string below
json = "{}"
# create an instance of SystemSecuritySecureBootEnrollment from a JSON string
system_security_secure_boot_enrollment_instance = SystemSecuritySecureBootEnrollment.from_json(json)
# print the JSON string representation of the object
print(SystemSecuritySecureBootEnrollment.to_json())

# convert the object into a dict
system_security_secure_boot_enrollment_dict = system_security_secure_boot_enrollment_instance.to_dict()
# create an instance of SystemSecuritySecureBootEnrollment from a dict
system_security_secure_boot_enrollment_from_dict = SystemSecuritySecureBootEnrollment.from_dict(system_security_secure_boot_enrollment_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


