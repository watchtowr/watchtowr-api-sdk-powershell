# CryptographyTrendDay
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Date** | **String** | The UTC day, as YYYY-MM-DD | 
**QuantumReady** | **Int32** |  | 
**QuantumSafeKeyExchange** | **Int32** |  | 
**PostQuantumNotPreferred** | **Int32** |  | 
**QuantumVulnerable** | **Int32** |  | 
**NoTls13** | **Int32** |  | 
**NotAssessed** | **Int32** |  | 

## Examples

- Prepare the resource
```powershell
$CryptographyTrendDay = Initialize-WatchtowrAPICryptographyTrendDay  -Date 2026-01-01 `
 -QuantumReady 0 `
 -QuantumSafeKeyExchange 3 `
 -PostQuantumNotPreferred 5 `
 -QuantumVulnerable 12 `
 -NoTls13 2 `
 -NotAssessed 1
```

- Convert the resource to JSON
```powershell
$CryptographyTrendDay | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

