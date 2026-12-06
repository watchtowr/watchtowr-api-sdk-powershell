# CryptographyQuantumStatusCount
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**QuantumStatus** | **String** | Quantum status | 
**Count** | **Int32** | Number of TLS services with the quantum status | 

## Examples

- Prepare the resource
```powershell
$CryptographyQuantumStatusCount = Initialize-WatchtowrAPICryptographyQuantumStatusCount  -QuantumStatus QUANTUM_VULNERABLE `
 -Count 12
```

- Convert the resource to JSON
```powershell
$CryptographyQuantumStatusCount | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

