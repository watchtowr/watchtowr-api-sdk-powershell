# CryptographyServiceTlsProfile
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**QuantumStatus** | **String** | Quantum status of the service | 
**TodayStatus** | **String** | Status of the service against the attacks of today: the worst status of its protocol versions, cipher suites, key exchange groups and certificate. NOT_ASSESSED when no algorithm of the service is DISALLOWED or DEPRECATED, and the protocol versions are not assessed or the scan did not report the service as a TLS service. | 
**NotAssessedReason** | **String** | Why the quantum status is NOT_ASSESSED. Null for the other statuses. | [optional] 
**SupportedProtocolVersions** | **String[]** | Protocol versions that the service accepts, from the newest to the oldest | 
**UnsupportedProtocolVersions** | **String[]** | Protocol versions that the service refuses, from the newest to the oldest | 
**ChosenGroup** | **String** | Key exchange group that the service chooses | [optional] 
**IsChosenGroupPostQuantum** | **Boolean** | True when the chosen key exchange group is a post-quantum group | 
**AcceptsPostQuantumGroup** | **Boolean** | True when the service accepts one or more post-quantum key exchange groups | 
**AcceptedGroupCount** | **Int32** | Number of key exchange groups that the service accepts. Null when the key exchange is not assessed. | [optional] 
**CipherSuiteCount** | **Int32** | Number of cipher suites that the service accepts. Null when the cipher suites are not assessed. | [optional] 
**WeakCipherSuiteCount** | **Int32** | Number of weak cipher suites that the service accepts. Null when the cipher suites are not assessed. | [optional] 
**AssessedAt** | **System.DateTime** | Date and time of the newest assessment | [optional] 
**Certificate** | [**CryptographyServiceCertificate**](CryptographyServiceCertificate.md) | Certificate of the service | [optional] 

## Examples

- Prepare the resource
```powershell
$CryptographyServiceTlsProfile = Initialize-WatchtowrAPICryptographyServiceTlsProfile  -QuantumStatus QUANTUM_VULNERABLE `
 -TodayStatus ACCEPTABLE `
 -NotAssessedReason null `
 -SupportedProtocolVersions [&quot;tls13&quot;,&quot;tls12&quot;] `
 -UnsupportedProtocolVersions [&quot;tls11&quot;,&quot;tls10&quot;] `
 -ChosenGroup x25519 `
 -IsChosenGroupPostQuantum false `
 -AcceptsPostQuantumGroup false `
 -AcceptedGroupCount 3 `
 -CipherSuiteCount 9 `
 -WeakCipherSuiteCount 2 `
 -AssessedAt 2026-01-01T00:00Z `
 -Certificate null
```

- Convert the resource to JSON
```powershell
$CryptographyServiceTlsProfile | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

