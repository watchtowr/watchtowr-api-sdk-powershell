# CryptographyServiceCertificate
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **Int64** | ID of the certificate | 
**PublicKeyInfoAlg** | **String** | Algorithm of the public key | [optional] 
**PublicKeyInfoSize** | **Int32** | Size of the public key, in bits | [optional] 
**PublicKeyInfoCurve** | **String** | Curve of the public key, for an elliptic curve key | [optional] 
**SignatureAlgorithm** | **String** | Signature algorithm | [optional] 
**IssuerOrganisation** | **String** | Organization of the issuer | [optional] 
**PublicKeyTodayStatus** | **String** | Status of the public key against the attacks of today. Null when the rule set has no rating for the key. | [optional] 
**SignatureAlgorithmTodayStatus** | **String** | Status of the signature algorithm against the attacks of today. Null when the rule set has no rating for the algorithm. | [optional] 
**PublicKeyQuantumVerdict** | **String** | Quantum verdict of the public key. Null when the key has no rating. | [optional] 
**SignatureAlgorithmQuantumVerdict** | **String** | Quantum verdict of the signature algorithm. Null when the algorithm has no rating. | [optional] 

## Examples

- Prepare the resource
```powershell
$CryptographyServiceCertificate = Initialize-WatchtowrAPICryptographyServiceCertificate  -Id 1 `
 -PublicKeyInfoAlg RSA `
 -PublicKeyInfoSize 2048 `
 -PublicKeyInfoCurve secp256r1 `
 -SignatureAlgorithm sha256WithRSAEncryption `
 -IssuerOrganisation Example Trust Services `
 -PublicKeyTodayStatus ACCEPTABLE `
 -SignatureAlgorithmTodayStatus ACCEPTABLE `
 -PublicKeyQuantumVerdict QUANTUM_VULNERABLE `
 -SignatureAlgorithmQuantumVerdict QUANTUM_VULNERABLE
```

- Convert the resource to JSON
```powershell
$CryptographyServiceCertificate | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

