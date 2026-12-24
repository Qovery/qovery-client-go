# \BlueprintMainCallsAPI

All URIs are relative to *https://api.qovery.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CheckBlueprintUpdate**](BlueprintMainCallsAPI.md#CheckBlueprintUpdate) | **Get** /blueprint/{blueprintId}/update | Check if a blueprint service has an available update
[**CreateBlueprint**](BlueprintMainCallsAPI.md#CreateBlueprint) | **Post** /environment/{environmentId}/blueprint | Create a blueprint service in an environment
[**CreateBlueprintDeployment**](BlueprintMainCallsAPI.md#CreateBlueprintDeployment) | **Post** /environment/{environmentId}/blueprintDeployment | Create a blueprint service and report the dispatch it started
[**DeleteBlueprint**](BlueprintMainCallsAPI.md#DeleteBlueprint) | **Delete** /blueprint/{blueprintId} | Delete a blueprint and the services it created
[**DeployBlueprint**](BlueprintMainCallsAPI.md#DeployBlueprint) | **Post** /blueprint/{blueprintId}/deploy | Deploy (apply) the current blueprint spec
[**GetBlueprint**](BlueprintMainCallsAPI.md#GetBlueprint) | **Get** /blueprint/{blueprintId} | Get a blueprint service and the status of its latest dispatch
[**GetBlueprintCatalog**](BlueprintMainCallsAPI.md#GetBlueprintCatalog) | **Get** /organization/{organizationId}/blueprint/catalog | Get the blueprint service catalog
[**GetBlueprintDatabase**](BlueprintMainCallsAPI.md#GetBlueprintDatabase) | **Get** /blueprint/{blueprintId}/database | Get the database a blueprint manages
[**GetBlueprintDatabaseMasterCredentials**](BlueprintMainCallsAPI.md#GetBlueprintDatabaseMasterCredentials) | **Get** /blueprint/{blueprintId}/database/masterCredentials | Get master credentials of a blueprint database
[**GetBlueprintVariables**](BlueprintMainCallsAPI.md#GetBlueprintVariables) | **Get** /blueprint/{blueprintId}/variables | Get persisted blueprint variables
[**ListBlueprintStacks**](BlueprintMainCallsAPI.md#ListBlueprintStacks) | **Get** /environment/{environmentId}/blueprintStack | List the blueprint stacks of an environment
[**PreviewBlueprintUpdate**](BlueprintMainCallsAPI.md#PreviewBlueprintUpdate) | **Post** /blueprint/{blueprintId}/update/preview | Preview a blueprint update
[**UpdateBlueprint**](BlueprintMainCallsAPI.md#UpdateBlueprint) | **Patch** /blueprint/{blueprintId} | Update a blueprint service



## CheckBlueprintUpdate

> BlueprintUpdateResponse CheckBlueprintUpdate(ctx, blueprintId).Execute()

Check if a blueprint service has an available update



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
	blueprintId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Blueprint ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BlueprintMainCallsAPI.CheckBlueprintUpdate(context.Background(), blueprintId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BlueprintMainCallsAPI.CheckBlueprintUpdate``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CheckBlueprintUpdate`: BlueprintUpdateResponse
	fmt.Fprintf(os.Stdout, "Response from `BlueprintMainCallsAPI.CheckBlueprintUpdate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**blueprintId** | **string** | Blueprint ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiCheckBlueprintUpdateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**BlueprintUpdateResponse**](BlueprintUpdateResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateBlueprint

> BlueprintResponse CreateBlueprint(ctx, environmentId).BlueprintCreateRequest(blueprintCreateRequest).Deploy(deploy).Execute()

Create a blueprint service in an environment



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
	blueprintCreateRequest := *openapiclient.NewBlueprintCreateRequest("my-postgres", "aws/postgres/17/1.0.1", "https://cdn.qovery.com/icons/postgresql.svg") // BlueprintCreateRequest | 
	deploy := true // bool | Trigger a deployment immediately after creation (optional) (default to false)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BlueprintMainCallsAPI.CreateBlueprint(context.Background(), environmentId).BlueprintCreateRequest(blueprintCreateRequest).Deploy(deploy).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BlueprintMainCallsAPI.CreateBlueprint``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateBlueprint`: BlueprintResponse
	fmt.Fprintf(os.Stdout, "Response from `BlueprintMainCallsAPI.CreateBlueprint`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**environmentId** | **string** | Environment ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateBlueprintRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **blueprintCreateRequest** | [**BlueprintCreateRequest**](BlueprintCreateRequest.md) |  | 
 **deploy** | **bool** | Trigger a deployment immediately after creation | [default to false]

### Return type

[**BlueprintResponse**](BlueprintResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateBlueprintDeployment

> BlueprintCreationResponse CreateBlueprintDeployment(ctx, environmentId).BlueprintCreateRequest(blueprintCreateRequest).Deploy(deploy).Execute()

Create a blueprint service and report the dispatch it started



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
	blueprintCreateRequest := *openapiclient.NewBlueprintCreateRequest("my-postgres", "aws/postgres/17/1.0.1", "https://cdn.qovery.com/icons/postgresql.svg") // BlueprintCreateRequest | 
	deploy := true // bool | Trigger a deployment immediately after creation (optional) (default to false)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BlueprintMainCallsAPI.CreateBlueprintDeployment(context.Background(), environmentId).BlueprintCreateRequest(blueprintCreateRequest).Deploy(deploy).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BlueprintMainCallsAPI.CreateBlueprintDeployment``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateBlueprintDeployment`: BlueprintCreationResponse
	fmt.Fprintf(os.Stdout, "Response from `BlueprintMainCallsAPI.CreateBlueprintDeployment`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**environmentId** | **string** | Environment ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateBlueprintDeploymentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **blueprintCreateRequest** | [**BlueprintCreateRequest**](BlueprintCreateRequest.md) |  | 
 **deploy** | **bool** | Trigger a deployment immediately after creation | [default to false]

### Return type

[**BlueprintCreationResponse**](BlueprintCreationResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteBlueprint

> DeleteBlueprint(ctx, blueprintId).Execute()

Delete a blueprint and the services it created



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
	blueprintId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Blueprint ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.BlueprintMainCallsAPI.DeleteBlueprint(context.Background(), blueprintId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BlueprintMainCallsAPI.DeleteBlueprint``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**blueprintId** | **string** | Blueprint ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteBlueprintRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeployBlueprint

> BlueprintDeploymentAckResponse DeployBlueprint(ctx, blueprintId).Execute()

Deploy (apply) the current blueprint spec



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
	blueprintId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Blueprint ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BlueprintMainCallsAPI.DeployBlueprint(context.Background(), blueprintId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BlueprintMainCallsAPI.DeployBlueprint``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeployBlueprint`: BlueprintDeploymentAckResponse
	fmt.Fprintf(os.Stdout, "Response from `BlueprintMainCallsAPI.DeployBlueprint`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**blueprintId** | **string** | Blueprint ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeployBlueprintRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**BlueprintDeploymentAckResponse**](BlueprintDeploymentAckResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetBlueprint

> BlueprintDetailsResponse GetBlueprint(ctx, blueprintId).Execute()

Get a blueprint service and the status of its latest dispatch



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
	blueprintId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Blueprint ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BlueprintMainCallsAPI.GetBlueprint(context.Background(), blueprintId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BlueprintMainCallsAPI.GetBlueprint``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBlueprint`: BlueprintDetailsResponse
	fmt.Fprintf(os.Stdout, "Response from `BlueprintMainCallsAPI.GetBlueprint`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**blueprintId** | **string** | Blueprint ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetBlueprintRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**BlueprintDetailsResponse**](BlueprintDetailsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetBlueprintCatalog

> BlueprintCatalogResponse GetBlueprintCatalog(ctx, organizationId).Execute()

Get the blueprint service catalog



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

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BlueprintMainCallsAPI.GetBlueprintCatalog(context.Background(), organizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BlueprintMainCallsAPI.GetBlueprintCatalog``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBlueprintCatalog`: BlueprintCatalogResponse
	fmt.Fprintf(os.Stdout, "Response from `BlueprintMainCallsAPI.GetBlueprintCatalog`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**organizationId** | **string** | Organization ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetBlueprintCatalogRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**BlueprintCatalogResponse**](BlueprintCatalogResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetBlueprintDatabase

> BlueprintDatabaseResponse GetBlueprintDatabase(ctx, blueprintId).Execute()

Get the database a blueprint manages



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
	blueprintId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Blueprint ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BlueprintMainCallsAPI.GetBlueprintDatabase(context.Background(), blueprintId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BlueprintMainCallsAPI.GetBlueprintDatabase``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBlueprintDatabase`: BlueprintDatabaseResponse
	fmt.Fprintf(os.Stdout, "Response from `BlueprintMainCallsAPI.GetBlueprintDatabase`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**blueprintId** | **string** | Blueprint ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetBlueprintDatabaseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**BlueprintDatabaseResponse**](BlueprintDatabaseResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetBlueprintDatabaseMasterCredentials

> Credentials GetBlueprintDatabaseMasterCredentials(ctx, blueprintId).Execute()

Get master credentials of a blueprint database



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
	blueprintId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Blueprint ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BlueprintMainCallsAPI.GetBlueprintDatabaseMasterCredentials(context.Background(), blueprintId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BlueprintMainCallsAPI.GetBlueprintDatabaseMasterCredentials``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBlueprintDatabaseMasterCredentials`: Credentials
	fmt.Fprintf(os.Stdout, "Response from `BlueprintMainCallsAPI.GetBlueprintDatabaseMasterCredentials`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**blueprintId** | **string** | Blueprint ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetBlueprintDatabaseMasterCredentialsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**Credentials**](Credentials.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetBlueprintVariables

> []BlueprintConfigurationVariable GetBlueprintVariables(ctx, blueprintId).Execute()

Get persisted blueprint variables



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
	blueprintId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Blueprint ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BlueprintMainCallsAPI.GetBlueprintVariables(context.Background(), blueprintId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BlueprintMainCallsAPI.GetBlueprintVariables``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBlueprintVariables`: []BlueprintConfigurationVariable
	fmt.Fprintf(os.Stdout, "Response from `BlueprintMainCallsAPI.GetBlueprintVariables`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**blueprintId** | **string** | Blueprint ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetBlueprintVariablesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**[]BlueprintConfigurationVariable**](BlueprintConfigurationVariable.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListBlueprintStacks

> BlueprintStackListResponse ListBlueprintStacks(ctx, environmentId).Execute()

List the blueprint stacks of an environment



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
	resp, r, err := apiClient.BlueprintMainCallsAPI.ListBlueprintStacks(context.Background(), environmentId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BlueprintMainCallsAPI.ListBlueprintStacks``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListBlueprintStacks`: BlueprintStackListResponse
	fmt.Fprintf(os.Stdout, "Response from `BlueprintMainCallsAPI.ListBlueprintStacks`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**environmentId** | **string** | Environment ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiListBlueprintStacksRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**BlueprintStackListResponse**](BlueprintStackListResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PreviewBlueprintUpdate

> BlueprintUpdatePreviewResponse PreviewBlueprintUpdate(ctx, blueprintId).BlueprintUpdateRequest(blueprintUpdateRequest).Execute()

Preview a blueprint update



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
	blueprintId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Blueprint ID
	blueprintUpdateRequest := *openapiclient.NewBlueprintUpdateRequest("my-postgres", "aws/postgres/17/1.1.0", "https://cdn.qovery.com/icons/postgresql.svg") // BlueprintUpdateRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BlueprintMainCallsAPI.PreviewBlueprintUpdate(context.Background(), blueprintId).BlueprintUpdateRequest(blueprintUpdateRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BlueprintMainCallsAPI.PreviewBlueprintUpdate``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PreviewBlueprintUpdate`: BlueprintUpdatePreviewResponse
	fmt.Fprintf(os.Stdout, "Response from `BlueprintMainCallsAPI.PreviewBlueprintUpdate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**blueprintId** | **string** | Blueprint ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiPreviewBlueprintUpdateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **blueprintUpdateRequest** | [**BlueprintUpdateRequest**](BlueprintUpdateRequest.md) |  | 

### Return type

[**BlueprintUpdatePreviewResponse**](BlueprintUpdatePreviewResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateBlueprint

> BlueprintResponse UpdateBlueprint(ctx, blueprintId).BlueprintUpdateRequest(blueprintUpdateRequest).Execute()

Update a blueprint service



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
	blueprintId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Blueprint ID
	blueprintUpdateRequest := *openapiclient.NewBlueprintUpdateRequest("my-postgres", "aws/postgres/17/1.1.0", "https://cdn.qovery.com/icons/postgresql.svg") // BlueprintUpdateRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BlueprintMainCallsAPI.UpdateBlueprint(context.Background(), blueprintId).BlueprintUpdateRequest(blueprintUpdateRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BlueprintMainCallsAPI.UpdateBlueprint``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateBlueprint`: BlueprintResponse
	fmt.Fprintf(os.Stdout, "Response from `BlueprintMainCallsAPI.UpdateBlueprint`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**blueprintId** | **string** | Blueprint ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateBlueprintRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **blueprintUpdateRequest** | [**BlueprintUpdateRequest**](BlueprintUpdateRequest.md) |  | 

### Return type

[**BlueprintResponse**](BlueprintResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

