# CryptographyTodayStatusCount
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TodayStatus** | **String** | Status against the attacks of today | 
**Count** | **Int32** | Number of TLS services with the status | 

## Examples

- Prepare the resource
```powershell
$CryptographyTodayStatusCount = Initialize-WatchtowrAPICryptographyTodayStatusCount  -TodayStatus DEPRECATED `
 -Count 12
```

- Convert the resource to JSON
```powershell
$CryptographyTodayStatusCount | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

