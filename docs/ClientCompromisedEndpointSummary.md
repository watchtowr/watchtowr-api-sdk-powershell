# ClientCompromisedEndpointSummary
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TotalCompromisedEndpoints** | **Int64** | The number of compromised endpoints. | 
**TotalHarvestedCredentials** | **Int64** | The number of credentials harvested from all compromised endpoints. | 
**TotalPendingCompromisedEndpoints** | **Int64** | The number of compromised endpoints with the pending status. | 
**TotalStealerFamilies** | **Int64** | The number of distinct stealer families. | 
**UniqueCountries** | **String[]** | The ISO 3166-1 alpha-2 codes of the countries with compromised endpoints. | 
**TopCountriesBreakdown** | [**ClientCompromisedEndpointBreakdownItem[]**](ClientCompromisedEndpointBreakdownItem.md) | The three countries with the most compromised endpoints. | 
**StealerFamilyBreakdown** | [**ClientCompromisedEndpointBreakdownItem[]**](ClientCompromisedEndpointBreakdownItem.md) | The compromised endpoints by stealer family, most common first (top 20). | 
**OperatingSystemBreakdown** | [**ClientCompromisedEndpointBreakdownItem[]**](ClientCompromisedEndpointBreakdownItem.md) | The compromised endpoints by operating system family. | 
**StatusBreakdown** | [**ClientCompromisedEndpointBreakdownItem[]**](ClientCompromisedEndpointBreakdownItem.md) | The compromised endpoints by status. | 

## Examples

- Prepare the resource
```powershell
$ClientCompromisedEndpointSummary = Initialize-WatchtowrAPIClientCompromisedEndpointSummary  -TotalCompromisedEndpoints 42 `
 -TotalHarvestedCredentials 512 `
 -TotalPendingCompromisedEndpoints 7 `
 -TotalStealerFamilies 6 `
 -UniqueCountries [&quot;US&quot;,&quot;SG&quot;] `
 -TopCountriesBreakdown null `
 -StealerFamilyBreakdown null `
 -OperatingSystemBreakdown null `
 -StatusBreakdown null
```

- Convert the resource to JSON
```powershell
$ClientCompromisedEndpointSummary | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

