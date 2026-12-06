# CryptographyPolicyProtocolVersion
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Version** | **String** | Protocol version | 
**TodayStatus** | **String** | Status of the protocol version against the attacks of today | 
**TodayBasis** | **String** | Basis of the status, with the document that it comes from | 
**KnownAttacks** | **String** | Named, published attacks on the protocol version, with the document that names each attack. Null when no document names an attack, and when the status is ACCEPTABLE. | [optional] 
**Fix** | **String** | What to turn off and what to use in its place. Null when the status is ACCEPTABLE. | [optional] 

## Examples

- Prepare the resource
```powershell
$CryptographyPolicyProtocolVersion = Initialize-WatchtowrAPICryptographyPolicyProtocolVersion  -Version tls11 `
 -TodayStatus DEPRECATED `
 -TodayBasis NIST SP 800-52 Rev. 2: servers that support government-only applications should not be configured to use TLS 1.1. RFC 8996 deprecates TLS 1.1. `
 -KnownAttacks The integrity of the handshake depends on SHA-1, which makes a downgrade attack possible (RFC 8996, Section 3). `
 -Fix Turn off TLS 1.1 on the server. Offer TLS 1.2 and TLS 1.3.
```

- Convert the resource to JSON
```powershell
$CryptographyPolicyProtocolVersion | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

