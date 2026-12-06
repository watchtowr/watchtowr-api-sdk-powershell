# CryptographyAlgorithm
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Kind** | **String** | Kind of the algorithm | 
**Name** | **String** | Name of the algorithm: a protocol version, a cipher suite, a key exchange group, a signature algorithm or a key type | 
**QuantumVerdict** | **String** | Quantum verdict of the algorithm. Null when the algorithm has no rating. | [optional] 
**QuantumBasis** | **String** | Basis of the quantum verdict, with the document that it comes from. Null when the algorithm is not known. | [optional] 
**TodayStatus** | **String** | Status of the algorithm against the attacks of today. Null when the rule set has no rating for the algorithm. | [optional] 
**TodayBasis** | **String** | Basis of the status against the attacks of today, with the document that it comes from. Null when the status is null. | [optional] 
**KnownAttacks** | **String** | Named, published attacks on the algorithm, with the document that names each attack. Null when no document names an attack, and when the status of today is ACCEPTABLE or null. The example is that of a cipher suite with RC4. | [optional] 
**Fix** | **String** | What to turn off and what to use in its place. Null when the status of today is ACCEPTABLE or null. The example is that of a cipher suite with RC4. | [optional] 
**Amount** | **Int32** | Number of TLS services that use a protocol version, a cipher suite or a key exchange group. Number of certificates that use a signature algorithm or a key type. | 

## Examples

- Prepare the resource
```powershell
$CryptographyAlgorithm = Initialize-WatchtowrAPICryptographyAlgorithm  -Kind cipherSuite `
 -Name TLS_AES_128_GCM_SHA256 `
 -QuantumVerdict NOT_AFFECTED `
 -QuantumBasis A TLS 1.3 suite has a symmetric cipher and a hash function only. They are not quantum-vulnerable (NIST IR 8547); the key exchange group is rated separately. `
 -TodayStatus ACCEPTABLE `
 -TodayBasis NIST SP 800-131A Rev. 2, Table 1: AES is acceptable. NIST SP 800-52 Rev. 2 lists the AES cipher suites. `
 -KnownAttacks Biases in the RC4 keystream let an attacker recover plaintext that is encrypted many times (RFC 7465, Section 1). `
 -Fix Remove the RC4 cipher suites from the server. Offer cipher suites with ECDHE and AES-GCM. `
 -Amount 12
```

- Convert the resource to JSON
```powershell
$CryptographyAlgorithm | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

