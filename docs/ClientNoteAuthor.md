# ClientNoteAuthor
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **Int64** | The ID of the user who wrote the note. Null when a service account wrote it. | 
**Name** | **String** | The name of the author. Null when it is not known. | 

## Examples

- Prepare the resource
```powershell
$ClientNoteAuthor = Initialize-WatchtowrAPIClientNoteAuthor  -Id 1 `
 -Name Steve
```

- Convert the resource to JSON
```powershell
$ClientNoteAuthor | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

