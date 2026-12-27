# WatchtowrAPI.WatchtowrAPI\Api.AssetsApi

All URIs are relative to *https://your-tenant-id.sg.client.watchtowr.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**Get-AssetDiscoveryReason**](AssetsApi.md#Get-AssetDiscoveryReason) | **GET** /api/client/assets/{assetType}/show/{id}/discovery-reason | Get Asset Discovery Reason


<a id="Get-AssetDiscoveryReason"></a>
# **Get-AssetDiscoveryReason**
> ClientDiscoveryReasonInfo Get-AssetDiscoveryReason<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Id] <Int64><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-AssetType] <String><br>

Get Asset Discovery Reason

Get the structured discovery reason of an asset: how the asset was found (technique and sub-technique), the value that led to it, the platform when known, and the supporting record.

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration

$Id = 789 # Int64 | The asset ID.
$AssetType = "domain" # String | The type of the asset.

# Get Asset Discovery Reason
try {
    $Result = Get-AssetDiscoveryReason -Id $Id -AssetType $AssetType
} catch {
    Write-Host ("Exception occurred when calling Get-AssetDiscoveryReason: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **Id** | **Int64**| The asset ID. | 
 **AssetType** | **String**| The type of the asset. | 

### Return type

[**ClientDiscoveryReasonInfo**](ClientDiscoveryReasonInfo.md) (PSCustomObject)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

