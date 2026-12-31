# \OrganizationAnomalyAPI

All URIs are relative to *https://api.qovery.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetOrganizationAnomaly**](OrganizationAnomalyAPI.md#GetOrganizationAnomaly) | **Get** /organization/{organizationId}/anomaly/{anomalyId} | Get an organization anomaly
[**ListOrganizationAnomalies**](OrganizationAnomalyAPI.md#ListOrganizationAnomalies) | **Get** /organization/{organizationId}/anomaly | List organization anomalies



## GetOrganizationAnomaly

> OrganizationAnomalyResponse GetOrganizationAnomaly(ctx, organizationId, anomalyId).Execute()

Get an organization anomaly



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
	anomalyId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Id of the anomaly.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.OrganizationAnomalyAPI.GetOrganizationAnomaly(context.Background(), organizationId, anomalyId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `OrganizationAnomalyAPI.GetOrganizationAnomaly``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetOrganizationAnomaly`: OrganizationAnomalyResponse
	fmt.Fprintf(os.Stdout, "Response from `OrganizationAnomalyAPI.GetOrganizationAnomaly`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**organizationId** | **string** | Organization ID | 
**anomalyId** | **string** | Id of the anomaly. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetOrganizationAnomalyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**OrganizationAnomalyResponse**](OrganizationAnomalyResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListOrganizationAnomalies

> OrganizationAnomalyPaginatedResponseList ListOrganizationAnomalies(ctx, organizationId).Kind(kind).TargetId(targetId).CredentialId(credentialId).FromTimestamp(fromTimestamp).ToTimestamp(toTimestamp).Page(page).PageSize(pageSize).Execute()

List organization anomalies



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/qovery/qovery-client-go"
)

func main() {
	organizationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Organization ID
	kind := openapiclient.OrganizationAnomalyKind("REFUSED_REQUESTS") // OrganizationAnomalyKind | Only list the anomalies of this kind. An unknown kind returns 400. (optional)
	targetId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Only list the anomalies that name this resource in their `targets`. (optional)
	credentialId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Only list the anomalies about this API or policy token, the `credential.id` of the anomaly. (optional)
	fromTimestamp := time.Now() // time.Time | Only list the anomalies whose `created_at` is at or after this time. (optional)
	toTimestamp := time.Now() // time.Time | Only list the anomalies whose `created_at` is before this time. (optional)
	page := int32(56) // int32 | The page to return, starting at 1. A page after the last one has no results. (optional) (default to 1)
	pageSize := int32(56) // int32 | The number of anomalies per page. (optional) (default to 20)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.OrganizationAnomalyAPI.ListOrganizationAnomalies(context.Background(), organizationId).Kind(kind).TargetId(targetId).CredentialId(credentialId).FromTimestamp(fromTimestamp).ToTimestamp(toTimestamp).Page(page).PageSize(pageSize).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `OrganizationAnomalyAPI.ListOrganizationAnomalies``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListOrganizationAnomalies`: OrganizationAnomalyPaginatedResponseList
	fmt.Fprintf(os.Stdout, "Response from `OrganizationAnomalyAPI.ListOrganizationAnomalies`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**organizationId** | **string** | Organization ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiListOrganizationAnomaliesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **kind** | [**OrganizationAnomalyKind**](OrganizationAnomalyKind.md) | Only list the anomalies of this kind. An unknown kind returns 400. | 
 **targetId** | **string** | Only list the anomalies that name this resource in their &#x60;targets&#x60;. | 
 **credentialId** | **string** | Only list the anomalies about this API or policy token, the &#x60;credential.id&#x60; of the anomaly. | 
 **fromTimestamp** | **time.Time** | Only list the anomalies whose &#x60;created_at&#x60; is at or after this time. | 
 **toTimestamp** | **time.Time** | Only list the anomalies whose &#x60;created_at&#x60; is before this time. | 
 **page** | **int32** | The page to return, starting at 1. A page after the last one has no results. | [default to 1]
 **pageSize** | **int32** | The number of anomalies per page. | [default to 20]

### Return type

[**OrganizationAnomalyPaginatedResponseList**](OrganizationAnomalyPaginatedResponseList.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

