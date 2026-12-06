# CryptographyPolicy
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProfileId** | **String** | ID of the rule set that gives the ratings | 
**ProfileName** | **String** | Name of the standard | 
**Description** | **String** | Documents that the rule set follows, and where the rating follows the IETF | 
**CatalogVersion** | **Int32** | Version of the rule set. It increases when a change changes a status or a verdict. | 
**ProtocolVersions** | [**CryptographyPolicyProtocolVersion[]**](CryptographyPolicyProtocolVersion.md) | Status of each protocol version against the attacks of today, from the newest version to the oldest | 
**QuantumVulnerableDeprecatedAfter** | **Int32** | Last year in which a quantum-vulnerable public-key algorithm is not deprecated | 
**QuantumVulnerableDisallowedAfter** | **Int32** | Last year in which a quantum-vulnerable public-key algorithm is allowed | 
**QuantumMigrationBasis** | **String** | Basis of the two years, with the document that it comes from | 

## Examples

- Prepare the resource
```powershell
$CryptographyPolicy = Initialize-WatchtowrAPICryptographyPolicy  -ProfileId NIST `
 -ProfileName NIST `
 -Description NIST SP 800-131A Rev. 2, NIST SP 800-52 Rev. 2 and the FIPS that specify the algorithms (for example FIPS 186-5 and FIPS 203) for the status of today. NIST IR 8547 for the quantum status. The rating follows the IETF where NIST has no rule, and for X25519, X448 and ChaCha20-Poly1305, which the IETF recommends and NIST has not approved. `
 -CatalogVersion 2 `
 -ProtocolVersions null `
 -QuantumVulnerableDeprecatedAfter 2030 `
 -QuantumVulnerableDisallowedAfter 2035 `
 -QuantumMigrationBasis NIST IR 8547: quantum-vulnerable public-key algorithms are deprecated after 2030 and disallowed after 2035.
```

- Convert the resource to JSON
```powershell
$CryptographyPolicy | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

