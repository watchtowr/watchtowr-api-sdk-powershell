# UpdateClientUserBodyDto
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RoleType** | **String** | Role type to assign to the user | 
**BusinessUnitIds** | **Decimal[]** | Business unit IDs to assign. Required when &#x60;roleType&#x60; is &#x60;BU_USER&#x60; or &#x60;BU_USER_READ_ONLY&#x60;. | 
**Locked** | **Boolean** | Whether the user is locked (prevented from logging in). &#x60;true&#x60; on a user locked by failed logins turns it into an admin lock: their sessions end, and a password reset no longer unlocks them. | 

## Examples

- Prepare the resource
```powershell
$UpdateClientUserBodyDto = Initialize-WatchtowrAPIUpdateClientUserBodyDto  -RoleType USER `
 -BusinessUnitIds [1,2] `
 -Locked false
```

- Convert the resource to JSON
```powershell
$UpdateClientUserBodyDto | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

