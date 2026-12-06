# HostnameBusinessUnitIDsDTO
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BusinessUnitIds** | **Decimal[]** | List of business unit IDs to assign the asset to. | 
**CascadeSubdomain** | **Boolean** | Cascade business units to the domain&#39;s subdomains. | 
**CascadeIp** | **Boolean** | Cascade business units to the domain&#39;s IP addresses | 

## Examples

- Prepare the resource
```powershell
$HostnameBusinessUnitIDsDTO = Initialize-WatchtowrAPIHostnameBusinessUnitIDsDTO  -BusinessUnitIds [1,2,3] `
 -CascadeSubdomain null `
 -CascadeIp null
```

- Convert the resource to JSON
```powershell
$HostnameBusinessUnitIDsDTO | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

