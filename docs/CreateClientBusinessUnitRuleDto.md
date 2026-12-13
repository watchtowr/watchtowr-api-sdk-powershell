# CreateClientBusinessUnitRuleDto
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **String** | Rule name | 
**Type** | **String** | Rule type | 
**KeywordMatcher** | **String** | Keyword for matching assets (required when type is keyword, unless keyword_matchers is set). Supports wildcard patterns: %.sg, %abc%, %abc.com, abc.com. Wildcards can be defined using %. The value is matched as one pattern: a comma is not a separator. To create several rules in one request, use keyword_matchers. | [optional] 
**KeywordMatchers** | **String[]** | Keywords for matching assets (type keyword). The request creates one rule for each keyword, with the same name, keyword_rule_type, certificate_fields and cascade settings. Same wildcard patterns as keyword_matcher. Values are trimmed, and empty and duplicate values are ignored. Can be sent with keyword_matcher: the request then creates rules for all the keywords of the two fields. Maximum 500 entries. Each keyword is at most 255 characters. | [optional] 
**KeywordRuleType** | **String** | Keyword rule type (optional, defaults to HOSTNAME when keyword_matcher or keyword_matchers is provided). HOSTNAME: matches domain/subdomain names. CNAME: matches CNAME DNS record values. TLS_SSL: matches TLS/SSL certificate subject names. CNAME and TLS_SSL rules do not cascade to subdomains (cascade_subdomain is ignored). | [optional] 
**CertificateFields** | **String[]** | Certificate fields that a TLS_SSL keyword rule matches against (optional, at least one when set). Applies only when keyword_rule_type is TLS_SSL and is ignored otherwise, including when type is not keyword. When omitted, the rule matches the SAN list and the common name. | [optional] 
**CountryCode** | **String** | Geographical location 2-letter country code (ISO 3166-1 alpha-2) for matching IPs (required when type is country). Examples: SG, US, GB, AU | [optional] 
**Integrations** | [**ClientIntegrationItemDto[]**](ClientIntegrationItemDto.md) | List of integrations for matching cloud assets (required when type is integration) | [optional] 
**CascadeSubdomain** | **Boolean** | Whether to cascade rule to subdomains. Not supported for CNAME and TLS_SSL keyword rules: for these rule types the value is ignored and the rule is always created with cascade_subdomain set to false. To cover subdomains, create a HOSTNAME rule on the same pattern. | [optional] [default to $true]
**CascadeIp** | **Boolean** | Whether to cascade rule to IPs | [optional] [default to $true]
**IncludeAllIntegrations** | **Boolean** | Whether to include all integrations | [optional] [default to $false]

## Examples

- Prepare the resource
```powershell
$CreateClientBusinessUnitRuleDto = Initialize-WatchtowrAPICreateClientBusinessUnitRuleDto  -Name Singapore Assets Rule `
 -Type keyword `
 -KeywordMatcher example.com `
 -KeywordMatchers [&quot;example.com&quot;,&quot;%.example.org&quot;] `
 -KeywordRuleType HOSTNAME `
 -CertificateFields [&quot;SUBJECT_ALT_NAME&quot;] `
 -CountryCode SG `
 -Integrations null `
 -CascadeSubdomain true `
 -CascadeIp true `
 -IncludeAllIntegrations false
```

- Convert the resource to JSON
```powershell
$CreateClientBusinessUnitRuleDto | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

