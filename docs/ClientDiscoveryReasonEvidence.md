# ClientDiscoveryReasonEvidence
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **String** | The kind of record that supports the reason. Known values: &#x60;dns_record&#x60;, &#x60;seed&#x60;, &#x60;integration&#x60;, &#x60;whois&#x60;, &#x60;certificate&#x60;, &#x60;http&#x60;. Other values can be added. | 
**Id** | **String** | The ID of the supporting record, when it has one. | 
**Key** | **String** | The key of the supporting record, when it has one (for example a seed title). | 
**ServiceInfoId** | **String** | The ID of the service information record of the certificate, when known. | 

## Examples

- Prepare the resource
```powershell
$ClientDiscoveryReasonEvidence = Initialize-WatchtowrAPIClientDiscoveryReasonEvidence  -Type dns_record `
 -Id 1532 `
 -Key null `
 -ServiceInfoId null
```

- Convert the resource to JSON
```powershell
$ClientDiscoveryReasonEvidence | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

