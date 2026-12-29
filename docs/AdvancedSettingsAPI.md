# \AdvancedSettingsAPI

All URIs are relative to *https://api.qovery.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetClusterAdvancedSettingsDefinitions**](AdvancedSettingsAPI.md#GetClusterAdvancedSettingsDefinitions) | **Get** /v1/advancedSettings/cluster/definitions | List the definitions of the cluster advanced settings
[**GetServiceAdvancedSettingsDefinitions**](AdvancedSettingsAPI.md#GetServiceAdvancedSettingsDefinitions) | **Get** /v1/advancedSettings/service/definitions | List the definitions of the service advanced settings



## GetClusterAdvancedSettingsDefinitions

> ClusterAdvancedSettingsDefinitionsResponse GetClusterAdvancedSettingsDefinitions(ctx).IfNoneMatch(ifNoneMatch).Execute()

List the definitions of the cluster advanced settings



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
	ifNoneMatch := ""6b86b273ff34fce19d6b804eff5a3f5747ada4eaa22f1d49c01e52ddb7875b4b"" // string | The ETag of the caller's cached copy of the definitions. When it matches the current ETag, the response is a 304 with no body. A weak tag (`W/` before the quotes), a comma-separated list holding the ETag, and `*` match too. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AdvancedSettingsAPI.GetClusterAdvancedSettingsDefinitions(context.Background()).IfNoneMatch(ifNoneMatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AdvancedSettingsAPI.GetClusterAdvancedSettingsDefinitions``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetClusterAdvancedSettingsDefinitions`: ClusterAdvancedSettingsDefinitionsResponse
	fmt.Fprintf(os.Stdout, "Response from `AdvancedSettingsAPI.GetClusterAdvancedSettingsDefinitions`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetClusterAdvancedSettingsDefinitionsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ifNoneMatch** | **string** | The ETag of the caller&#39;s cached copy of the definitions. When it matches the current ETag, the response is a 304 with no body. A weak tag (&#x60;W/&#x60; before the quotes), a comma-separated list holding the ETag, and &#x60;*&#x60; match too. | 

### Return type

[**ClusterAdvancedSettingsDefinitionsResponse**](ClusterAdvancedSettingsDefinitionsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServiceAdvancedSettingsDefinitions

> ServiceAdvancedSettingsDefinitionsResponse GetServiceAdvancedSettingsDefinitions(ctx).IfNoneMatch(ifNoneMatch).Execute()

List the definitions of the service advanced settings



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
	ifNoneMatch := ""6b86b273ff34fce19d6b804eff5a3f5747ada4eaa22f1d49c01e52ddb7875b4b"" // string | The ETag of the caller's cached copy of the definitions. When it matches the current ETag, the response is a 304 with no body. A weak tag (`W/` before the quotes), a comma-separated list holding the ETag, and `*` match too. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AdvancedSettingsAPI.GetServiceAdvancedSettingsDefinitions(context.Background()).IfNoneMatch(ifNoneMatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AdvancedSettingsAPI.GetServiceAdvancedSettingsDefinitions``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServiceAdvancedSettingsDefinitions`: ServiceAdvancedSettingsDefinitionsResponse
	fmt.Fprintf(os.Stdout, "Response from `AdvancedSettingsAPI.GetServiceAdvancedSettingsDefinitions`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetServiceAdvancedSettingsDefinitionsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ifNoneMatch** | **string** | The ETag of the caller&#39;s cached copy of the definitions. When it matches the current ETag, the response is a 304 with no body. A weak tag (&#x60;W/&#x60; before the quotes), a comma-separated list holding the ETag, and &#x60;*&#x60; match too. | 

### Return type

[**ServiceAdvancedSettingsDefinitionsResponse**](ServiceAdvancedSettingsDefinitionsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

