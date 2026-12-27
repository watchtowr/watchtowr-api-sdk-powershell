# ClientDiscoveryReasonInfo
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Technique** | **String** | The discovery technique code. The value &#x60;unknown&#x60; means the technique could not be determined. New codes can be added. | 
**SubTechnique** | **String** | The sub-technique code, when the technique has one. | 
**Value** | **String** | The value that led to the asset (for example the host it resolved from). | 
**TechniqueLabel** | **String** | The display label of the technique. | 
**SubTechniqueLabel** | **String** | The display label of the sub-technique. | 
**IconKey** | **String** | The icon of the technique. Known values: &#x60;whois&#x60;, &#x60;certificate&#x60;, &#x60;dns&#x60;, &#x60;web&#x60;, &#x60;search&#x60;, &#x60;code&#x60;, &#x60;cloud&#x60;, &#x60;saas&#x60;, &#x60;package&#x60;, &#x60;container&#x60;, &#x60;mobile&#x60;, &#x60;credential&#x60;, &#x60;seed&#x60;, &#x60;network&#x60;, &#x60;generic&#x60;. | 
**Group** | **String** | The group of the technique. | 
**ValueKind** | **String** | The kind of the value. Known values: &#x60;domain&#x60;, &#x60;host&#x60;, &#x60;email&#x60;, &#x60;ip&#x60;, &#x60;cidr&#x60;, &#x60;url&#x60;, &#x60;text&#x60;. | 
**Platform** | **String** | The platform code where the technique found the asset (for example a container registry), or null. | 
**PlatformLabel** | **String** | The display label of the platform, or null. | 
**Module** | **String** | The source module of the asset at the time the reason was recorded. | 
**ObservedAt** | **System.DateTime** | The time the reason was last recorded. | 
**Evidence** | [**ClientDiscoveryReasonEvidence**](ClientDiscoveryReasonEvidence.md) | The supporting record of the reason, or null. | 
**Origin** | **String** | How the reason was recorded. Known values: &#x60;emitted&#x60;, &#x60;backfilled&#x60;, &#x60;derived&#x60;. | 

## Examples

- Prepare the resource
```powershell
$ClientDiscoveryReasonInfo = Initialize-WatchtowrAPIClientDiscoveryReasonInfo  -Technique dns_resolution `
 -SubTechnique a_record_of `
 -Value portal.example.com `
 -TechniqueLabel DNS Lookup `
 -SubTechniqueLabel A record `
 -IconKey dns `
 -Group DNS `
 -ValueKind host `
 -Platform null `
 -PlatformLabel null `
 -Module DNS Refresh (portal.example.com) `
 -ObservedAt 2026-11-18T10:00:00.123Z `
 -Evidence null `
 -Origin derived
```

- Convert the resource to JSON
```powershell
$ClientDiscoveryReasonInfo | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

