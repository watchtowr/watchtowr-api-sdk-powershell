# ClientCompromisedEndpointBreakdownItem
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **String** | The name of the group. | 
**Amount** | **Int64** | The number of compromised endpoints in the group. | 

## Examples

- Prepare the resource
```powershell
$ClientCompromisedEndpointBreakdownItem = Initialize-WatchtowrAPIClientCompromisedEndpointBreakdownItem  -Name Redline `
 -Amount 4
```

- Convert the resource to JSON
```powershell
$ClientCompromisedEndpointBreakdownItem | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

