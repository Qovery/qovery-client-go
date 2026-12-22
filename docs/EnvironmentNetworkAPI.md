# \EnvironmentNetworkAPI

All URIs are relative to *https://api.qovery.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**EditEnvironmentAllowedTrafficSources**](EnvironmentNetworkAPI.md#EditEnvironmentAllowedTrafficSources) | **Put** /environment/{environmentId}/allowedTrafficSources | Edit the environment&#39;s allowed traffic sources
[**GetEnvironmentAllowedTrafficSources**](EnvironmentNetworkAPI.md#GetEnvironmentAllowedTrafficSources) | **Get** /environment/{environmentId}/allowedTrafficSources | Get the environment&#39;s allowed traffic sources
[**ListEnvironmentAllowedTrafficSourceCandidates**](EnvironmentNetworkAPI.md#ListEnvironmentAllowedTrafficSourceCandidates) | **Get** /environment/{environmentId}/allowedTrafficSourceCandidates | List the environment&#39;s allowed traffic source candidates



## EditEnvironmentAllowedTrafficSources

> EnvironmentAllowedTrafficSourcesResponse EditEnvironmentAllowedTrafficSources(ctx, environmentId).EnvironmentAllowedTrafficSourcesRequest(environmentAllowedTrafficSourcesRequest).Execute()

Edit the environment's allowed traffic sources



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
	environmentId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Environment ID
	environmentAllowedTrafficSourcesRequest := *openapiclient.NewEnvironmentAllowedTrafficSourcesRequest([]openapiclient.AllowedTrafficSourceRequest{*openapiclient.NewAllowedTrafficSourceRequest(openapiclient.AllowedTrafficSourceKind("ENVIRONMENT"), "Id_example")}) // EnvironmentAllowedTrafficSourcesRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.EnvironmentNetworkAPI.EditEnvironmentAllowedTrafficSources(context.Background(), environmentId).EnvironmentAllowedTrafficSourcesRequest(environmentAllowedTrafficSourcesRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `EnvironmentNetworkAPI.EditEnvironmentAllowedTrafficSources``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `EditEnvironmentAllowedTrafficSources`: EnvironmentAllowedTrafficSourcesResponse
	fmt.Fprintf(os.Stdout, "Response from `EnvironmentNetworkAPI.EditEnvironmentAllowedTrafficSources`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**environmentId** | **string** | Environment ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiEditEnvironmentAllowedTrafficSourcesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **environmentAllowedTrafficSourcesRequest** | [**EnvironmentAllowedTrafficSourcesRequest**](EnvironmentAllowedTrafficSourcesRequest.md) |  | 

### Return type

[**EnvironmentAllowedTrafficSourcesResponse**](EnvironmentAllowedTrafficSourcesResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetEnvironmentAllowedTrafficSources

> EnvironmentAllowedTrafficSourcesResponse GetEnvironmentAllowedTrafficSources(ctx, environmentId).Execute()

Get the environment's allowed traffic sources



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
	environmentId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Environment ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.EnvironmentNetworkAPI.GetEnvironmentAllowedTrafficSources(context.Background(), environmentId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `EnvironmentNetworkAPI.GetEnvironmentAllowedTrafficSources``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetEnvironmentAllowedTrafficSources`: EnvironmentAllowedTrafficSourcesResponse
	fmt.Fprintf(os.Stdout, "Response from `EnvironmentNetworkAPI.GetEnvironmentAllowedTrafficSources`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**environmentId** | **string** | Environment ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetEnvironmentAllowedTrafficSourcesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**EnvironmentAllowedTrafficSourcesResponse**](EnvironmentAllowedTrafficSourcesResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListEnvironmentAllowedTrafficSourceCandidates

> EnvironmentAllowedTrafficSourceCandidatesResponse ListEnvironmentAllowedTrafficSourceCandidates(ctx, environmentId).Execute()

List the environment's allowed traffic source candidates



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
	environmentId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Environment ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.EnvironmentNetworkAPI.ListEnvironmentAllowedTrafficSourceCandidates(context.Background(), environmentId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `EnvironmentNetworkAPI.ListEnvironmentAllowedTrafficSourceCandidates``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListEnvironmentAllowedTrafficSourceCandidates`: EnvironmentAllowedTrafficSourceCandidatesResponse
	fmt.Fprintf(os.Stdout, "Response from `EnvironmentNetworkAPI.ListEnvironmentAllowedTrafficSourceCandidates`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**environmentId** | **string** | Environment ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiListEnvironmentAllowedTrafficSourceCandidatesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**EnvironmentAllowedTrafficSourceCandidatesResponse**](EnvironmentAllowedTrafficSourceCandidatesResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

