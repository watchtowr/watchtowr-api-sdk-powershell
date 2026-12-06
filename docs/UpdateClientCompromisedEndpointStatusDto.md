# UpdateClientCompromisedEndpointStatusDto
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | **String** | The new status of the compromised endpoint. | 
**StatusReason** | **String** | The reason for the new status. | [optional] 

## Examples

- Prepare the resource
```powershell
$UpdateClientCompromisedEndpointStatusDto = Initialize-WatchtowrAPIUpdateClientCompromisedEndpointStatusDto  -Status resolved `
 -StatusReason Device reimaged and credentials rotated
```

- Convert the resource to JSON
```powershell
$UpdateClientCompromisedEndpointStatusDto | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

