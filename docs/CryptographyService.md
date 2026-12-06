# CryptographyService
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **Int64** | ID | 
**PortId** | **Int64** | Port ID | 
**Ip** | **String** | IP Address | [optional] 
**IpId** | **Int64** | IP ID | [optional] 
**Hostname** | **String** | Hostname | [optional] 
**Port** | **Int32** | Port number | 
**Type** | **String** | Protocol | 
**Service** | **String** | Service | [optional] 
**LastSeen** | **System.DateTime** | Date and time when the service was last seen | 
**BusinessUnits** | [**ClientBusinessUnit[]**](ClientBusinessUnit.md) | Business units of the asset of the service | 
**TlsProfile** | [**CryptographyServiceTlsProfile**](CryptographyServiceTlsProfile.md) | Summary of the TLS configuration of the service | [optional] 

## Examples

- Prepare the resource
```powershell
$CryptographyService = Initialize-WatchtowrAPICryptographyService  -Id 1 `
 -PortId 1 `
 -Ip 123.123.123.123 `
 -IpId 1 `
 -Hostname example.com `
 -Port 443 `
 -Type tcp `
 -Service https `
 -LastSeen 2026-01-01T00:00Z `
 -BusinessUnits null `
 -TlsProfile null
```

- Convert the resource to JSON
```powershell
$CryptographyService | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

