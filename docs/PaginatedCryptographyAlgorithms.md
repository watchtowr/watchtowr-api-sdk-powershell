# PaginatedCryptographyAlgorithms
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarData** | [**CryptographyAlgorithm[]**](CryptographyAlgorithm.md) |  | 
**Meta** | [**Meta**](Meta.md) |  | 

## Examples

- Prepare the resource
```powershell
$PaginatedCryptographyAlgorithms = Initialize-WatchtowrAPIPaginatedCryptographyAlgorithms  -VarData null `
 -Meta null
```

- Convert the resource to JSON
```powershell
$PaginatedCryptographyAlgorithms | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

