# WhoisDataObject
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Org** | **String** | Organization of the registrant. | [optional] 
**City** | **String** | City of the registrant. | [optional] 
**Name** | **String** | Name of the registrant. | [optional] 
**State** | **String** | State or province of the registrant. | [optional] 
**Dnssec** | [**WhoisDataObjectDnssec**](WhoisDataObjectDnssec.md) |  | [optional] 
**Emails** | [**WhoisDataObjectEmails**](WhoisDataObjectEmails.md) |  | [optional] 
**Status** | [**WhoisDataObjectStatus**](WhoisDataObjectStatus.md) |  | [optional] 
**Address** | **String** | Street address of the registrant. | [optional] 
**Country** | **String** | Country of the registrant. | [optional] 
**Zipcode** | **String** | Postal code of the registrant. | [optional] 
**Registrar** | **String** | Registrar of the domain. | [optional] 
**DomainName** | **String** | Domain name. | [optional] 
**NameServers** | [**WhoisDataObjectNameServers**](WhoisDataObjectNameServers.md) |  | [optional] 
**ReferralUrl** | **String** | Referral URL of the registrar. | [optional] 
**WhoisServer** | **String** | WHOIS server of the registrar. | [optional] 
**CreationDate** | [**WhoisDataObjectCreationDate**](WhoisDataObjectCreationDate.md) |  | [optional] 
**ExpirationDate** | [**WhoisDataObjectExpirationDate**](WhoisDataObjectExpirationDate.md) |  | [optional] 
**Message** | **String** | Explains why no WHOIS record is present. When set, it is the only field returned. | [optional] 

## Examples

- Prepare the resource
```powershell
$WhoisDataObject = Initialize-WatchtowrAPIWhoisDataObject  -Org ACME Corp `
 -City Singapore `
 -Name John Doe `
 -State Singapore `
 -Dnssec null `
 -Emails null `
 -Status null `
 -Address Singapore 123456 `
 -Country Singapore `
 -Zipcode 123456 `
 -Registrar GoDaddy.com, LLC `
 -DomainName example.com `
 -NameServers null `
 -ReferralUrl  `
 -WhoisServer whois.godaddy.com `
 -CreationDate null `
 -ExpirationDate null `
 -Message This is a private ip address
```

- Convert the resource to JSON
```powershell
$WhoisDataObject | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

