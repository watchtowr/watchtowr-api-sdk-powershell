# ClientCompromisedEndpointDetails
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **Int64** | Compromised endpoint ID | 
**Hostname** | **String** | Hostname of the compromised endpoint | 
**Ip** | **String** | IP address of the compromised endpoint | 
**StealerId** | **String** | Unique stealer identifier | 
**StealerFamily** | **String** | Stealer malware family | 
**Status** | **String** | Status of the compromised endpoint | 
**DateCompromised** | **String** | Date and time when the endpoint was compromised | 
**OperatingSystem** | **String** | Operating system of the compromised endpoint | 
**MalwarePath** | **String** | File path where the malware was located | 
**Country** | **String** | The ISO 3166-1 alpha-2 code of the country where the compromised endpoint is located, worked out from its IP address. N/A when unknown. | 
**DiscoveryType** | **String** | The type of the monitored value that matched the compromised endpoint. | 
**DiscoveryValue** | **String** | The monitored email address or URL that matched the compromised endpoint. | 
**DiscoveryUrl** | **String** | The URL that the discovered credentials were used on. | 
**DiscoveryLoginUsername** | **String** | The username that the discovered credentials logged in with. | 
**StatusReason** | **String** | The reason given for the current status. | 
**ResolvedBy** | [**Causer**](Causer.md) | The user who marked the compromised endpoint as resolved. | 
**ResolvedAt** | **String** | The date and time when the compromised endpoint was marked as resolved. | 
**UnrelatedBy** | [**Causer**](Causer.md) | The user who marked the compromised endpoint as unrelated to the organization. | 
**UnrelatedAt** | **String** | The date and time when the compromised endpoint was marked as unrelated to the organization. | 
**HarvestedCredentialsCount** | **Int64** | The number of credentials harvested from the compromised endpoint. | 
**CreatedAt** | **String** | Date when the endpoint was first discovered | 
**UpdatedAt** | **String** | Date when the endpoint record was last updated | 
**CredentialsLogsCount** | **Int64** | The number of credential attempts made with the credentials of the compromised endpoint. Null when the caller cannot view credential attempt logs. | 
**SuccessfulCredentialsLogsCount** | **Int64** | The number of successful credential attempts made with the credentials of the compromised endpoint. Null when the caller cannot view credential attempt logs. | 
**AppearedInStealerLogsAt** | **String** | The date and time of the first credential attempt made with the credentials of the compromised endpoint. Null when there is none, or when the caller cannot view credential attempt logs. | 

## Examples

- Prepare the resource
```powershell
$ClientCompromisedEndpointDetails = Initialize-WatchtowrAPIClientCompromisedEndpointDetails  -Id 123 `
 -Hostname DESKTOP-ABC123 `
 -Ip 192.168.1.100 `
 -StealerId abc123def456 `
 -StealerFamily Redline `
 -Status pending `
 -DateCompromised 2023-01-01T12:00:00.000Z `
 -OperatingSystem Windows 10 Pro `
 -MalwarePath C:\Users\User\AppData\Local\Temp\malware.exe `
 -Country US `
 -DiscoveryType email `
 -DiscoveryValue admin@example.com `
 -DiscoveryUrl https://login.example.com `
 -DiscoveryLoginUsername admin@example.com `
 -StatusReason Device reimaged and credentials rotated `
 -ResolvedBy null `
 -ResolvedAt 2023-01-03T12:00:00.000Z `
 -UnrelatedBy null `
 -UnrelatedAt 2023-01-03T12:00:00.000Z `
 -HarvestedCredentialsCount 12 `
 -CreatedAt 2023-01-01T12:00:00.000Z `
 -UpdatedAt 2023-01-02T12:00:00.000Z `
 -CredentialsLogsCount 5 `
 -SuccessfulCredentialsLogsCount 1 `
 -AppearedInStealerLogsAt 2023-01-02T12:00:00.000Z
```

- Convert the resource to JSON
```powershell
$ClientCompromisedEndpointDetails | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

