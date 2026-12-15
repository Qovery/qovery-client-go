# \OrganizationCustomDomainAPI

All URIs are relative to *https://api.qovery.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**BulkDeleteOrganizationCustomDomain**](OrganizationCustomDomainAPI.md#BulkDeleteOrganizationCustomDomain) | **Post** /organization/{organizationId}/customDomain/bulkDelete | Delete custom domains of several environments
[**CheckOrganizationCustomDomains**](OrganizationCustomDomainAPI.md#CheckOrganizationCustomDomains) | **Get** /organization/{organizationId}/customDomain/check | Check the DNS of the organization&#39;s custom domains
[**ListOrganizationCustomDomain**](OrganizationCustomDomainAPI.md#ListOrganizationCustomDomain) | **Get** /organization/{organizationId}/customDomain | List organization custom domains



## BulkDeleteOrganizationCustomDomain

> CustomDomainDeletionResponse BulkDeleteOrganizationCustomDomain(ctx, organizationId).CustomDomainBulkDeleteItemRequest(customDomainBulkDeleteItemRequest).Execute()

Delete custom domains of several environments



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/qovery/qovery-client-go"
)

func main() {
	organizationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Organization ID
	customDomainBulkDeleteItemRequest := []openapiclient.CustomDomainBulkDeleteItemRequest{*openapiclient.NewCustomDomainBulkDeleteItemRequest("EnvironmentId_example", "my.domain.tld")} // []CustomDomainBulkDeleteItemRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.OrganizationCustomDomainAPI.BulkDeleteOrganizationCustomDomain(context.Background(), organizationId).CustomDomainBulkDeleteItemRequest(customDomainBulkDeleteItemRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `OrganizationCustomDomainAPI.BulkDeleteOrganizationCustomDomain``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `BulkDeleteOrganizationCustomDomain`: CustomDomainDeletionResponse
	fmt.Fprintf(os.Stdout, "Response from `OrganizationCustomDomainAPI.BulkDeleteOrganizationCustomDomain`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**organizationId** | **string** | Organization ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiBulkDeleteOrganizationCustomDomainRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **customDomainBulkDeleteItemRequest** | [**[]CustomDomainBulkDeleteItemRequest**](CustomDomainBulkDeleteItemRequest.md) |  | 

### Return type

[**CustomDomainDeletionResponse**](CustomDomainDeletionResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CheckOrganizationCustomDomains

> OrganizationCustomDomainCheckListResponse CheckOrganizationCustomDomains(ctx, organizationId).ProjectId(projectId).EnvironmentId(environmentId).Search(search).Page(page).PageSize(pageSize).EnvironmentName(environmentName).SortBy(sortBy).SortOrder(sortOrder).Execute()

Check the DNS of the organization's custom domains



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/qovery/qovery-client-go"
)

func main() {
	organizationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Organization ID
	projectId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Only check the domains of this project. A project of another organization gives an empty list. (optional)
	environmentId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Only check the domains of this environment. An environment of another organization gives an empty list. (optional)
	search := "search_example" // string | Only check the domains whose name contains this text, ignoring case. The text is trimmed and matched literally, with no wildcard. A blank value does not filter. (optional)
	page := int32(56) // int32 | The page to check, starting at 1. A page after the last one has no results. (optional) (default to 1)
	pageSize := int32(56) // int32 | The number of domains per page. (optional) (default to 20)
	environmentName := "environmentName_example" // string | Only list the domains of the environments with this name, in every project. The name is trimmed and matched exactly, ignoring case. A blank value does not filter. (optional)
	sortBy := openapiclient.OrganizationCustomDomainSortBy("DOMAIN") // OrganizationCustomDomainSortBy | The primary sort key. Absent keeps the default order: project name, environment name, environment id, then domain.  - `DOMAIN`: domain name, then project name, environment name, environment id. - `PROJECT`: project name, then environment name, environment id, domain. - `ENVIRONMENT`: environment name, then project name, environment id, domain.  Names compare ignoring case. Sorting applies to the filtered results, before pagination. An unknown value returns 400.  (optional)
	sortOrder := openapiclient.SortOrder("ASC") // SortOrder | The direction of the `sortBy` key, `ASC` by default. `DESC` reverses only that key; the keys that break ties stay ascending. Ignored when `sortBy` is absent. An unknown value returns 400.  (optional) (default to "ASC")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.OrganizationCustomDomainAPI.CheckOrganizationCustomDomains(context.Background(), organizationId).ProjectId(projectId).EnvironmentId(environmentId).Search(search).Page(page).PageSize(pageSize).EnvironmentName(environmentName).SortBy(sortBy).SortOrder(sortOrder).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `OrganizationCustomDomainAPI.CheckOrganizationCustomDomains``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CheckOrganizationCustomDomains`: OrganizationCustomDomainCheckListResponse
	fmt.Fprintf(os.Stdout, "Response from `OrganizationCustomDomainAPI.CheckOrganizationCustomDomains`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**organizationId** | **string** | Organization ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiCheckOrganizationCustomDomainsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **projectId** | **string** | Only check the domains of this project. A project of another organization gives an empty list. | 
 **environmentId** | **string** | Only check the domains of this environment. An environment of another organization gives an empty list. | 
 **search** | **string** | Only check the domains whose name contains this text, ignoring case. The text is trimmed and matched literally, with no wildcard. A blank value does not filter. | 
 **page** | **int32** | The page to check, starting at 1. A page after the last one has no results. | [default to 1]
 **pageSize** | **int32** | The number of domains per page. | [default to 20]
 **environmentName** | **string** | Only list the domains of the environments with this name, in every project. The name is trimmed and matched exactly, ignoring case. A blank value does not filter. | 
 **sortBy** | [**OrganizationCustomDomainSortBy**](OrganizationCustomDomainSortBy.md) | The primary sort key. Absent keeps the default order: project name, environment name, environment id, then domain.  - &#x60;DOMAIN&#x60;: domain name, then project name, environment name, environment id. - &#x60;PROJECT&#x60;: project name, then environment name, environment id, domain. - &#x60;ENVIRONMENT&#x60;: environment name, then project name, environment id, domain.  Names compare ignoring case. Sorting applies to the filtered results, before pagination. An unknown value returns 400.  | 
 **sortOrder** | [**SortOrder**](SortOrder.md) | The direction of the &#x60;sortBy&#x60; key, &#x60;ASC&#x60; by default. &#x60;DESC&#x60; reverses only that key; the keys that break ties stay ascending. Ignored when &#x60;sortBy&#x60; is absent. An unknown value returns 400.  | [default to &quot;ASC&quot;]

### Return type

[**OrganizationCustomDomainCheckListResponse**](OrganizationCustomDomainCheckListResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListOrganizationCustomDomain

> OrganizationCustomDomainPaginatedResponseList ListOrganizationCustomDomain(ctx, organizationId).ProjectId(projectId).EnvironmentId(environmentId).Search(search).Page(page).PageSize(pageSize).EnvironmentName(environmentName).SortBy(sortBy).SortOrder(sortOrder).Execute()

List organization custom domains



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/qovery/qovery-client-go"
)

func main() {
	organizationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Organization ID
	projectId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Only list the domains of this project. A project of another organization gives an empty list. (optional)
	environmentId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Only list the domains of this environment. An environment of another organization gives an empty list. (optional)
	search := "search_example" // string | Only list the domains whose name contains this text, ignoring case. The text is trimmed and matched literally, with no wildcard. A blank value does not filter. (optional)
	page := int32(56) // int32 | The page to return, starting at 1. A page after the last one has no results. (optional) (default to 1)
	pageSize := int32(56) // int32 | The number of domains per page. (optional) (default to 20)
	environmentName := "environmentName_example" // string | Only list the domains of the environments with this name, in every project. The name is trimmed and matched exactly, ignoring case. A blank value does not filter. (optional)
	sortBy := openapiclient.OrganizationCustomDomainSortBy("DOMAIN") // OrganizationCustomDomainSortBy | The primary sort key. Absent keeps the default order: project name, environment name, environment id, then domain.  - `DOMAIN`: domain name, then project name, environment name, environment id. - `PROJECT`: project name, then environment name, environment id, domain. - `ENVIRONMENT`: environment name, then project name, environment id, domain.  Names compare ignoring case. Sorting applies to the filtered results, before pagination. An unknown value returns 400.  (optional)
	sortOrder := openapiclient.SortOrder("ASC") // SortOrder | The direction of the `sortBy` key, `ASC` by default. `DESC` reverses only that key; the keys that break ties stay ascending. Ignored when `sortBy` is absent. An unknown value returns 400.  (optional) (default to "ASC")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.OrganizationCustomDomainAPI.ListOrganizationCustomDomain(context.Background(), organizationId).ProjectId(projectId).EnvironmentId(environmentId).Search(search).Page(page).PageSize(pageSize).EnvironmentName(environmentName).SortBy(sortBy).SortOrder(sortOrder).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `OrganizationCustomDomainAPI.ListOrganizationCustomDomain``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListOrganizationCustomDomain`: OrganizationCustomDomainPaginatedResponseList
	fmt.Fprintf(os.Stdout, "Response from `OrganizationCustomDomainAPI.ListOrganizationCustomDomain`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**organizationId** | **string** | Organization ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiListOrganizationCustomDomainRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **projectId** | **string** | Only list the domains of this project. A project of another organization gives an empty list. | 
 **environmentId** | **string** | Only list the domains of this environment. An environment of another organization gives an empty list. | 
 **search** | **string** | Only list the domains whose name contains this text, ignoring case. The text is trimmed and matched literally, with no wildcard. A blank value does not filter. | 
 **page** | **int32** | The page to return, starting at 1. A page after the last one has no results. | [default to 1]
 **pageSize** | **int32** | The number of domains per page. | [default to 20]
 **environmentName** | **string** | Only list the domains of the environments with this name, in every project. The name is trimmed and matched exactly, ignoring case. A blank value does not filter. | 
 **sortBy** | [**OrganizationCustomDomainSortBy**](OrganizationCustomDomainSortBy.md) | The primary sort key. Absent keeps the default order: project name, environment name, environment id, then domain.  - &#x60;DOMAIN&#x60;: domain name, then project name, environment name, environment id. - &#x60;PROJECT&#x60;: project name, then environment name, environment id, domain. - &#x60;ENVIRONMENT&#x60;: environment name, then project name, environment id, domain.  Names compare ignoring case. Sorting applies to the filtered results, before pagination. An unknown value returns 400.  | 
 **sortOrder** | [**SortOrder**](SortOrder.md) | The direction of the &#x60;sortBy&#x60; key, &#x60;ASC&#x60; by default. &#x60;DESC&#x60; reverses only that key; the keys that break ties stay ascending. Ignored when &#x60;sortBy&#x60; is absent. An unknown value returns 400.  | [default to &quot;ASC&quot;]

### Return type

[**OrganizationCustomDomainPaginatedResponseList**](OrganizationCustomDomainPaginatedResponseList.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

