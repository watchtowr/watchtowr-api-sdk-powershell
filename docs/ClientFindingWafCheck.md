# ClientFindingWafCheck
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **Int64** |  | 
**FindingId** | **Int64** |  | 
**WafCheckStatus** | **String** |  | 
**StatusOccurredAt** | **System.DateTime** |  | 

## Examples

- Prepare the resource
```powershell
$ClientFindingWafCheck = Initialize-WatchtowrAPIClientFindingWafCheck  -Id 1 `
 -FindingId 456 `
 -WafCheckStatus IN_PROGRESS `
 -StatusOccurredAt 2024-01-29T08:05:09Z
```

- Convert the resource to JSON
```powershell
$ClientFindingWafCheck | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

