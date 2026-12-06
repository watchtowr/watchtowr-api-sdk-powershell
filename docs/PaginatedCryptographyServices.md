# PaginatedCryptographyServices
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarData** | [**CryptographyService[]**](CryptographyService.md) |  | 
**Meta** | [**Meta**](Meta.md) |  | 

## Examples

- Prepare the resource
```powershell
$PaginatedCryptographyServices = Initialize-WatchtowrAPIPaginatedCryptographyServices  -VarData null `
 -Meta null
```

- Convert the resource to JSON
```powershell
$PaginatedCryptographyServices | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

