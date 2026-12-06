# CryptographySummary
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**QuantumStatusCounts** | [**CryptographyQuantumStatusCount[]**](CryptographyQuantumStatusCount.md) | Number of TLS services for each quantum status | 
**TodayStatusCounts** | [**CryptographyTodayStatusCount[]**](CryptographyTodayStatusCount.md) | Number of TLS services for each status against the attacks of today | 
**Trend** | [**CryptographyTrendDay[]**](CryptographyTrendDay.md) | Number of TLS services of the full organization for each quantum status, for each day, from the oldest day to the newest. A day with no record is not in the list. Null when the request has a business unit filter, and for a user that is limited to business units. | [optional] 
**Policy** | [**CryptographyPolicy**](CryptographyPolicy.md) | Rule set that gives the ratings of the algorithms and of the services | 

## Examples

- Prepare the resource
```powershell
$CryptographySummary = Initialize-WatchtowrAPICryptographySummary  -QuantumStatusCounts null `
 -TodayStatusCounts null `
 -Trend null `
 -Policy null
```

- Convert the resource to JSON
```powershell
$CryptographySummary | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

