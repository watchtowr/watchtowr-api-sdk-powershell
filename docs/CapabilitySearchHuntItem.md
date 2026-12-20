# CapabilitySearchHuntItem
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **Int64** | ID | 
**Type** | **String** | Type | 
**CreatedAt** | **System.DateTime** | Created at | 
**UpdatedAt** | **System.DateTime** | Updated at | 
**TotalFindings** | **Int32** | Total findings related to this hunt | 
**TotalAssets** | **Int32** | Total assets related to this hunt | 
**HuntRequestType** | **String** | Hunt request type | 
**RapidExposureMechanism** | **String** | Rapid exposure mechanism | [optional] 
**Confidence** | **String** | How sure watchTowr is of the hunt result. watchTowr sets it from the rapid exposure mechanism of the hunt. Null when the hunt has no confidence, when the hunt is not covered, or when hunt confidence is not enabled for your organization. | 
**Tlp** | **String** | The Traffic Light Protocol (TLP) marking of the hunt. | 
**Title** | **String** | Title | 
**Status** | **String** | Status | 
**CveIds** | **String[]** | CVE IDs associated with this hunt | 

## Examples

- Prepare the resource
```powershell
$CapabilitySearchHuntItem = Initialize-WatchtowrAPICapabilitySearchHuntItem  -Id 1 `
 -Type bespoke `
 -CreatedAt 2023-06-28T02:22:36Z `
 -UpdatedAt 2023-06-28T02:22:36Z `
 -TotalFindings 1 `
 -TotalAssets 10 `
 -HuntRequestType Others `
 -RapidExposureMechanism impactLessPoc `
 -Confidence high `
 -Tlp AMBER `
 -Title ... `
 -Status completed `
 -CveIds [&quot;CVE-2024-3400&quot;,&quot;CVE-2024-5678&quot;]
```

- Convert the resource to JSON
```powershell
$CapabilitySearchHuntItem | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

