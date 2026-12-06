# WatchtowrAPI.WatchtowrAPI\Api.CryptographyApi

All URIs are relative to *https://your-tenant-id.sg.client.watchtowr.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**Get-CryptographySummary**](CryptographyApi.md#Get-CryptographySummary) | **GET** /api/client/cryptography/summary | Get Cryptography Summary
[**Get-ListCryptographyAlgorithms**](CryptographyApi.md#Get-ListCryptographyAlgorithms) | **GET** /api/client/cryptography/algorithms | List Cryptographic Algorithms
[**Get-ListCryptographyServices**](CryptographyApi.md#Get-ListCryptographyServices) | **GET** /api/client/cryptography/services | List TLS Services


<a id="Get-CryptographySummary"></a>
# **Get-CryptographySummary**
> CryptographySummaryResponse Get-CryptographySummary<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-BusinessUnitIds] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-TrendStartDate] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-TrendEndDate] <String><br>

Get Cryptography Summary

Get the number of TLS services for each quantum status and for each status against the attacks of today, the daily history of the quantum status numbers for the full organization, and the rule set that gives the ratings.

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration

$BusinessUnitIds = "1,2,3" # String | Count only the services of a list of comma-separated business unit IDs. Each ID must be a positive integer. The trend is not available with this filter. (optional)
$TrendStartDate = "2026-01-01T00:00:00.000Z" # String | The first day of the trend. If the trendStartDate field is not specified, it defaults to 30 days before the last day. (optional)
$TrendEndDate = "2026-01-31T00:00:00.000Z" # String | The last day of the trend. If the trendEndDate field is not specified, it defaults to today. (optional)

# Get Cryptography Summary
try {
    $Result = Get-CryptographySummary -BusinessUnitIds $BusinessUnitIds -TrendStartDate $TrendStartDate -TrendEndDate $TrendEndDate
} catch {
    Write-Host ("Exception occurred when calling Get-CryptographySummary: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **BusinessUnitIds** | **String**| Count only the services of a list of comma-separated business unit IDs. Each ID must be a positive integer. The trend is not available with this filter. | [optional] 
 **TrendStartDate** | **String**| The first day of the trend. If the trendStartDate field is not specified, it defaults to 30 days before the last day. | [optional] 
 **TrendEndDate** | **String**| The last day of the trend. If the trendEndDate field is not specified, it defaults to today. | [optional] 

### Return type

[**CryptographySummaryResponse**](CryptographySummaryResponse.md) (PSCustomObject)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="Get-ListCryptographyAlgorithms"></a>
# **Get-ListCryptographyAlgorithms**
> PaginatedCryptographyAlgorithms Get-ListCryptographyAlgorithms<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Page] <System.Nullable[Decimal]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-PageSize] <System.Nullable[Decimal]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Search] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Kinds] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-QuantumVerdicts] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-TodayStatuses] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-BusinessUnitIds] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-SortBy] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-OrderBy] <String><br>

List Cryptographic Algorithms

List the protocol versions, cipher suites and key exchange groups that TLS services use, and the signature algorithms and key types that certificates use, each with its quantum verdict, its status against the attacks of today and the number of services or certificates that use it.

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration

$Page = 1 # Decimal | The page number for paginated results. If the page field is not provided in the request, it defaults to 1, which corresponds to the first page of results. (optional)
$PageSize = 10 # Decimal | The number of items to be included on each page of paginated results. If the pageSize field is not specified, it defaults to 10. The minimum for pageSize is 1 and the maximum is 30. (optional)
$Search = "aes" # String | Search algorithms by a part of their name. Only letters and digits count, without regard to case. (optional)
$Kinds = "cipherSuite,keyExchange" # String | Filter algorithms by a list of comma-separated kinds. Possible values: protocolVersion, cipherSuite, keyExchange, signatureAlgorithm, publicKeyType. (optional)
$QuantumVerdicts = "QUANTUM_VULNERABLE" # String | Filter algorithms by a list of comma-separated quantum verdicts. Possible values: QUANTUM_SAFE, QUANTUM_VULNERABLE, NOT_AFFECTED. (optional)
$TodayStatuses = "DISALLOWED,DEPRECATED" # String | Filter algorithms by a list of comma-separated statuses against the attacks of today. Possible values: DISALLOWED, DEPRECATED, ACCEPTABLE. (optional)
$BusinessUnitIds = "1,2,3" # String | Count only the services and the certificates of a list of comma-separated business unit IDs. Each ID must be a positive integer. (optional)
$SortBy = "NAME" # String | Sort results by the given field. (optional) (default to "AMOUNT")
$OrderBy = "ASC" # String | The direction of the sort. (optional) (default to "DESC")

# List Cryptographic Algorithms
try {
    $Result = Get-ListCryptographyAlgorithms -Page $Page -PageSize $PageSize -Search $Search -Kinds $Kinds -QuantumVerdicts $QuantumVerdicts -TodayStatuses $TodayStatuses -BusinessUnitIds $BusinessUnitIds -SortBy $SortBy -OrderBy $OrderBy
} catch {
    Write-Host ("Exception occurred when calling Get-ListCryptographyAlgorithms: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **Page** | **Decimal**| The page number for paginated results. If the page field is not provided in the request, it defaults to 1, which corresponds to the first page of results. | [optional] 
 **PageSize** | **Decimal**| The number of items to be included on each page of paginated results. If the pageSize field is not specified, it defaults to 10. The minimum for pageSize is 1 and the maximum is 30. | [optional] 
 **Search** | **String**| Search algorithms by a part of their name. Only letters and digits count, without regard to case. | [optional] 
 **Kinds** | **String**| Filter algorithms by a list of comma-separated kinds. Possible values: protocolVersion, cipherSuite, keyExchange, signatureAlgorithm, publicKeyType. | [optional] 
 **QuantumVerdicts** | **String**| Filter algorithms by a list of comma-separated quantum verdicts. Possible values: QUANTUM_SAFE, QUANTUM_VULNERABLE, NOT_AFFECTED. | [optional] 
 **TodayStatuses** | **String**| Filter algorithms by a list of comma-separated statuses against the attacks of today. Possible values: DISALLOWED, DEPRECATED, ACCEPTABLE. | [optional] 
 **BusinessUnitIds** | **String**| Count only the services and the certificates of a list of comma-separated business unit IDs. Each ID must be a positive integer. | [optional] 
 **SortBy** | **String**| Sort results by the given field. | [optional] [default to &quot;AMOUNT&quot;]
 **OrderBy** | **String**| The direction of the sort. | [optional] [default to &quot;DESC&quot;]

### Return type

[**PaginatedCryptographyAlgorithms**](PaginatedCryptographyAlgorithms.md) (PSCustomObject)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="Get-ListCryptographyServices"></a>
# **Get-ListCryptographyServices**
> PaginatedCryptographyServices Get-ListCryptographyServices<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Page] <System.Nullable[Decimal]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-PageSize] <System.Nullable[Decimal]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Search] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-QuantumStatuses] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-TodayStatuses] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-SupportedProtocolVersions] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-BusinessUnitIds] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-SortBy] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-OrderBy] <String><br>

List TLS Services

List the services that have a TLS configuration on record, each with a summary of its TLS configuration, its quantum status and its status against the attacks of today.

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration

$Page = 1 # Decimal | The page number for paginated results. If the page field is not provided in the request, it defaults to 1, which corresponds to the first page of results. (optional)
$PageSize = 10 # Decimal | The number of items to be included on each page of paginated results. If the pageSize field is not specified, it defaults to 10. The minimum for pageSize is 1 and the maximum is 30. (optional)
$Search = "example.com" # String | Search services by the IP address or the hostname of their asset. (optional)
$QuantumStatuses = "QUANTUM_VULNERABLE,NO_TLS_1_3" # String | Filter services by a list of comma-separated quantum statuses. Possible values: QUANTUM_READY, QUANTUM_SAFE_KEY_EXCHANGE, POST_QUANTUM_NOT_PREFERRED, QUANTUM_VULNERABLE, NO_TLS_1_3, NOT_ASSESSED. (optional)
$TodayStatuses = "DISALLOWED,DEPRECATED" # String | Filter services by a list of comma-separated statuses against the attacks of today. Possible values: DISALLOWED, DEPRECATED, ACCEPTABLE, NOT_ASSESSED. (optional)
$SupportedProtocolVersions = "tls10,tls11" # String | Filter services that accept one or more of a list of comma-separated protocol versions. Possible values: ssl2, ssl3, tls10, tls11, tls12, tls13. (optional)
$BusinessUnitIds = "1,2,3" # String | Filter services by a list of comma-separated business unit IDs they're related to. Each ID must be a positive integer. (optional)
$SortBy = "last_seen" # String | Sort results by the given field. (optional) (default to "last_seen")
$OrderBy = "ASC" # String | The direction of the sort. (optional) (default to "DESC")

# List TLS Services
try {
    $Result = Get-ListCryptographyServices -Page $Page -PageSize $PageSize -Search $Search -QuantumStatuses $QuantumStatuses -TodayStatuses $TodayStatuses -SupportedProtocolVersions $SupportedProtocolVersions -BusinessUnitIds $BusinessUnitIds -SortBy $SortBy -OrderBy $OrderBy
} catch {
    Write-Host ("Exception occurred when calling Get-ListCryptographyServices: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **Page** | **Decimal**| The page number for paginated results. If the page field is not provided in the request, it defaults to 1, which corresponds to the first page of results. | [optional] 
 **PageSize** | **Decimal**| The number of items to be included on each page of paginated results. If the pageSize field is not specified, it defaults to 10. The minimum for pageSize is 1 and the maximum is 30. | [optional] 
 **Search** | **String**| Search services by the IP address or the hostname of their asset. | [optional] 
 **QuantumStatuses** | **String**| Filter services by a list of comma-separated quantum statuses. Possible values: QUANTUM_READY, QUANTUM_SAFE_KEY_EXCHANGE, POST_QUANTUM_NOT_PREFERRED, QUANTUM_VULNERABLE, NO_TLS_1_3, NOT_ASSESSED. | [optional] 
 **TodayStatuses** | **String**| Filter services by a list of comma-separated statuses against the attacks of today. Possible values: DISALLOWED, DEPRECATED, ACCEPTABLE, NOT_ASSESSED. | [optional] 
 **SupportedProtocolVersions** | **String**| Filter services that accept one or more of a list of comma-separated protocol versions. Possible values: ssl2, ssl3, tls10, tls11, tls12, tls13. | [optional] 
 **BusinessUnitIds** | **String**| Filter services by a list of comma-separated business unit IDs they&#39;re related to. Each ID must be a positive integer. | [optional] 
 **SortBy** | **String**| Sort results by the given field. | [optional] [default to &quot;last_seen&quot;]
 **OrderBy** | **String**| The direction of the sort. | [optional] [default to &quot;DESC&quot;]

### Return type

[**PaginatedCryptographyServices**](PaginatedCryptographyServices.md) (PSCustomObject)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

