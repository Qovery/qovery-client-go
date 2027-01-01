# \OrganizationAccessHistoryAPI

All URIs are relative to *https://api.qovery.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ListOrganizationAccessHistory**](OrganizationAccessHistoryAPI.md#ListOrganizationAccessHistory) | **Get** /organization/{organizationId}/accessHistory | List the organization&#39;s access history
[**ListOrganizationAccessHistoryCredentials**](OrganizationAccessHistoryAPI.md#ListOrganizationAccessHistoryCredentials) | **Get** /organization/{organizationId}/accessHistory/credentials | List the members and tokens of the organization&#39;s access history
[**ListOrganizationAccessHistoryIpAddresses**](OrganizationAccessHistoryAPI.md#ListOrganizationAccessHistoryIpAddresses) | **Get** /organization/{organizationId}/accessHistory/ipAddresses | List the IP addresses of the organization&#39;s access history



## ListOrganizationAccessHistory

> OrganizationAccessHistoryResponseList ListOrganizationAccessHistory(ctx, organizationId).From(from).To(to).CredentialKind(credentialKind).CredentialId(credentialId).IpAddress(ipAddress).IpStatus(ipStatus).ClientFamily(clientFamily).PageSize(pageSize).ContinueToken(continueToken).Execute()

List the organization's access history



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
	from := time.Now() // time.Time | Start of the period, inclusive. Defaults to 30 days before `to`. Clamped, as `to` is, to the retention, from 30 days before now to now, and not refused: the response's `from` is the value used. (optional)
	to := time.Now() // time.Time | End of the period, exclusive. Defaults to now. The period is worked out in this order: the defaults first, then `from` and `to` are each clamped to the retention, from 30 days before now to now. A period that clamping leaves empty, such as one that ends before the retention starts, returns an empty list with 200, not a 400. The only 400 is for `to` not after `from` as sent, when both are sent. The response's `to` is the value used. (optional)
	credentialKind := openapiclient.AccessHistoryCredentialKind("MEMBER") // AccessHistoryCredentialKind | Only list the requests of this kind of credential. Alone, it lists every member, or every token of that kind. The organization's overflow rows have no credential, so this filter leaves them out. (optional)
	credentialId := "credentialId_example" // string | Only list the requests of this member or token, by the `id` of its `credential`. Requires `credentialKind`, otherwise the request is refused with 400. An empty value selects the empty `id`: with `API_TOKEN` or `POLICY_TOKEN`, the tokens of that kind Qovery could not identify. (optional)
	ipAddress := "ipAddress_example" // string | Only list the requests from this IPv4 or IPv6 address. Qovery stores and returns addresses in canonical form (IPv6 as in RFC 5952: lowercase, zeros compressed) and normalizes this filter the same way, so any valid writing of an address matches. An IPv4-mapped IPv6 address is stored, returned and matched as its IPv4 address. A value that is not an IP address is refused with 400. Rows with no IP address never match. (optional)
	ipStatus := openapiclient.AccessHistoryIpStatus("RESOLVED") // AccessHistoryIpStatus | Only list the rows with this `ip_status`. `UNRESOLVED` lists the requests whose IP address Qovery could not see. (optional)
	clientFamily := openapiclient.AccessHistoryClientFamily("CHROME") // AccessHistoryClientFamily | Only list the requests from this client family. (optional)
	pageSize := int32(56) // int32 | The number of results per page. (optional) (default to 30)
	continueToken := "continueToken_example" // string | Opaque token for another page: the `next_page_token` or `previous_page_token` of a page. Send the same filters with it. It keeps the first page's period, whatever `from` and `to` say. It pins the results to the first page's snapshot: rows first written after the first page was read stay off the later pages, so no row moves from one page to another. The counts of the rows already there can still grow. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.OrganizationAccessHistoryAPI.ListOrganizationAccessHistory(context.Background(), organizationId).From(from).To(to).CredentialKind(credentialKind).CredentialId(credentialId).IpAddress(ipAddress).IpStatus(ipStatus).ClientFamily(clientFamily).PageSize(pageSize).ContinueToken(continueToken).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `OrganizationAccessHistoryAPI.ListOrganizationAccessHistory``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListOrganizationAccessHistory`: OrganizationAccessHistoryResponseList
	fmt.Fprintf(os.Stdout, "Response from `OrganizationAccessHistoryAPI.ListOrganizationAccessHistory`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**organizationId** | **string** | Organization ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiListOrganizationAccessHistoryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **from** | **time.Time** | Start of the period, inclusive. Defaults to 30 days before &#x60;to&#x60;. Clamped, as &#x60;to&#x60; is, to the retention, from 30 days before now to now, and not refused: the response&#39;s &#x60;from&#x60; is the value used. | 
 **to** | **time.Time** | End of the period, exclusive. Defaults to now. The period is worked out in this order: the defaults first, then &#x60;from&#x60; and &#x60;to&#x60; are each clamped to the retention, from 30 days before now to now. A period that clamping leaves empty, such as one that ends before the retention starts, returns an empty list with 200, not a 400. The only 400 is for &#x60;to&#x60; not after &#x60;from&#x60; as sent, when both are sent. The response&#39;s &#x60;to&#x60; is the value used. | 
 **credentialKind** | [**AccessHistoryCredentialKind**](AccessHistoryCredentialKind.md) | Only list the requests of this kind of credential. Alone, it lists every member, or every token of that kind. The organization&#39;s overflow rows have no credential, so this filter leaves them out. | 
 **credentialId** | **string** | Only list the requests of this member or token, by the &#x60;id&#x60; of its &#x60;credential&#x60;. Requires &#x60;credentialKind&#x60;, otherwise the request is refused with 400. An empty value selects the empty &#x60;id&#x60;: with &#x60;API_TOKEN&#x60; or &#x60;POLICY_TOKEN&#x60;, the tokens of that kind Qovery could not identify. | 
 **ipAddress** | **string** | Only list the requests from this IPv4 or IPv6 address. Qovery stores and returns addresses in canonical form (IPv6 as in RFC 5952: lowercase, zeros compressed) and normalizes this filter the same way, so any valid writing of an address matches. An IPv4-mapped IPv6 address is stored, returned and matched as its IPv4 address. A value that is not an IP address is refused with 400. Rows with no IP address never match. | 
 **ipStatus** | [**AccessHistoryIpStatus**](AccessHistoryIpStatus.md) | Only list the rows with this &#x60;ip_status&#x60;. &#x60;UNRESOLVED&#x60; lists the requests whose IP address Qovery could not see. | 
 **clientFamily** | [**AccessHistoryClientFamily**](AccessHistoryClientFamily.md) | Only list the requests from this client family. | 
 **pageSize** | **int32** | The number of results per page. | [default to 30]
 **continueToken** | **string** | Opaque token for another page: the &#x60;next_page_token&#x60; or &#x60;previous_page_token&#x60; of a page. Send the same filters with it. It keeps the first page&#39;s period, whatever &#x60;from&#x60; and &#x60;to&#x60; say. It pins the results to the first page&#39;s snapshot: rows first written after the first page was read stay off the later pages, so no row moves from one page to another. The counts of the rows already there can still grow. | 

### Return type

[**OrganizationAccessHistoryResponseList**](OrganizationAccessHistoryResponseList.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListOrganizationAccessHistoryCredentials

> OrganizationAccessHistoryCredentialResponseList ListOrganizationAccessHistoryCredentials(ctx, organizationId).From(from).To(to).PageSize(pageSize).ContinueToken(continueToken).Execute()

List the members and tokens of the organization's access history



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
	from := time.Now() // time.Time | Start of the period, inclusive. Defaults to 30 days before `to`. Clamped, as `to` is, to the retention, from 30 days before now to now, and not refused: the response's `from` is the value used. (optional)
	to := time.Now() // time.Time | End of the period, exclusive. Defaults to now. The period is worked out in this order: the defaults first, then `from` and `to` are each clamped to the retention, from 30 days before now to now. A period that clamping leaves empty, such as one that ends before the retention starts, returns an empty list with 200, not a 400. The only 400 is for `to` not after `from` as sent, when both are sent. The response's `to` is the value used. (optional)
	pageSize := int32(56) // int32 | The number of results per page. (optional) (default to 30)
	continueToken := "continueToken_example" // string | Opaque token for another page: the `next_page_token` or `previous_page_token` of a page. It keeps the first page's period, whatever `from` and `to` say. It pins the results to the first page's snapshot: hourly rows first written after the first page was read don't count on the later pages. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.OrganizationAccessHistoryAPI.ListOrganizationAccessHistoryCredentials(context.Background(), organizationId).From(from).To(to).PageSize(pageSize).ContinueToken(continueToken).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `OrganizationAccessHistoryAPI.ListOrganizationAccessHistoryCredentials``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListOrganizationAccessHistoryCredentials`: OrganizationAccessHistoryCredentialResponseList
	fmt.Fprintf(os.Stdout, "Response from `OrganizationAccessHistoryAPI.ListOrganizationAccessHistoryCredentials`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**organizationId** | **string** | Organization ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiListOrganizationAccessHistoryCredentialsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **from** | **time.Time** | Start of the period, inclusive. Defaults to 30 days before &#x60;to&#x60;. Clamped, as &#x60;to&#x60; is, to the retention, from 30 days before now to now, and not refused: the response&#39;s &#x60;from&#x60; is the value used. | 
 **to** | **time.Time** | End of the period, exclusive. Defaults to now. The period is worked out in this order: the defaults first, then &#x60;from&#x60; and &#x60;to&#x60; are each clamped to the retention, from 30 days before now to now. A period that clamping leaves empty, such as one that ends before the retention starts, returns an empty list with 200, not a 400. The only 400 is for &#x60;to&#x60; not after &#x60;from&#x60; as sent, when both are sent. The response&#39;s &#x60;to&#x60; is the value used. | 
 **pageSize** | **int32** | The number of results per page. | [default to 30]
 **continueToken** | **string** | Opaque token for another page: the &#x60;next_page_token&#x60; or &#x60;previous_page_token&#x60; of a page. It keeps the first page&#39;s period, whatever &#x60;from&#x60; and &#x60;to&#x60; say. It pins the results to the first page&#39;s snapshot: hourly rows first written after the first page was read don&#39;t count on the later pages. | 

### Return type

[**OrganizationAccessHistoryCredentialResponseList**](OrganizationAccessHistoryCredentialResponseList.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListOrganizationAccessHistoryIpAddresses

> OrganizationAccessHistoryIpAddressResponseList ListOrganizationAccessHistoryIpAddresses(ctx, organizationId).From(from).To(to).CredentialKind(credentialKind).CredentialId(credentialId).IpAddress(ipAddress).IpStatus(ipStatus).ClientFamily(clientFamily).PageSize(pageSize).ContinueToken(continueToken).Execute()

List the IP addresses of the organization's access history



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
	from := time.Now() // time.Time | Start of the period, inclusive. Defaults to 30 days before `to`. Clamped, as `to` is, to the retention, from 30 days before now to now, and not refused: the response's `from` is the value used. (optional)
	to := time.Now() // time.Time | End of the period, exclusive. Defaults to now. The period is worked out in this order: the defaults first, then `from` and `to` are each clamped to the retention, from 30 days before now to now. A period that clamping leaves empty, such as one that ends before the retention starts, returns an empty list with 200, not a 400. The only 400 is for `to` not after `from` as sent, when both are sent. The response's `to` is the value used. (optional)
	credentialKind := openapiclient.AccessHistoryCredentialKind("MEMBER") // AccessHistoryCredentialKind | Only count the requests of this kind of credential. Alone, it counts every member, or every token of that kind. The organization's overflow rows have no credential, so this filter leaves them out. (optional)
	credentialId := "credentialId_example" // string | Only count the requests of this member or token, by the `id` of its `credential`. Requires `credentialKind`, otherwise the request is refused with 400. An empty value selects the empty `id`: with `API_TOKEN` or `POLICY_TOKEN`, the tokens of that kind Qovery could not identify. (optional)
	ipAddress := "ipAddress_example" // string | Only return this IPv4 or IPv6 address. Qovery stores and returns addresses in canonical form (IPv6 as in RFC 5952: lowercase, zeros compressed) and normalizes this filter the same way, so any valid writing of an address matches. An IPv4-mapped IPv6 address is stored, returned and matched as its IPv4 address. A value that is not an IP address is refused with 400. Requests with no IP address never match. (optional)
	ipStatus := openapiclient.AccessHistoryIpStatus("RESOLVED") // AccessHistoryIpStatus | Only return the results with this `ip_status`. `UNRESOLVED` returns the one result for the requests whose IP address Qovery could not see. (optional)
	clientFamily := openapiclient.AccessHistoryClientFamily("CHROME") // AccessHistoryClientFamily | Only count the requests from this client family. (optional)
	pageSize := int32(56) // int32 | The number of results per page. (optional) (default to 30)
	continueToken := "continueToken_example" // string | Opaque token for another page: the `next_page_token` or `previous_page_token` of a page. Send the same filters with it. It keeps the first page's period, whatever `from` and `to` say. It pins the results to the first page's snapshot: hourly rows first written after the first page was read don't count on the later pages. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.OrganizationAccessHistoryAPI.ListOrganizationAccessHistoryIpAddresses(context.Background(), organizationId).From(from).To(to).CredentialKind(credentialKind).CredentialId(credentialId).IpAddress(ipAddress).IpStatus(ipStatus).ClientFamily(clientFamily).PageSize(pageSize).ContinueToken(continueToken).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `OrganizationAccessHistoryAPI.ListOrganizationAccessHistoryIpAddresses``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListOrganizationAccessHistoryIpAddresses`: OrganizationAccessHistoryIpAddressResponseList
	fmt.Fprintf(os.Stdout, "Response from `OrganizationAccessHistoryAPI.ListOrganizationAccessHistoryIpAddresses`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**organizationId** | **string** | Organization ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiListOrganizationAccessHistoryIpAddressesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **from** | **time.Time** | Start of the period, inclusive. Defaults to 30 days before &#x60;to&#x60;. Clamped, as &#x60;to&#x60; is, to the retention, from 30 days before now to now, and not refused: the response&#39;s &#x60;from&#x60; is the value used. | 
 **to** | **time.Time** | End of the period, exclusive. Defaults to now. The period is worked out in this order: the defaults first, then &#x60;from&#x60; and &#x60;to&#x60; are each clamped to the retention, from 30 days before now to now. A period that clamping leaves empty, such as one that ends before the retention starts, returns an empty list with 200, not a 400. The only 400 is for &#x60;to&#x60; not after &#x60;from&#x60; as sent, when both are sent. The response&#39;s &#x60;to&#x60; is the value used. | 
 **credentialKind** | [**AccessHistoryCredentialKind**](AccessHistoryCredentialKind.md) | Only count the requests of this kind of credential. Alone, it counts every member, or every token of that kind. The organization&#39;s overflow rows have no credential, so this filter leaves them out. | 
 **credentialId** | **string** | Only count the requests of this member or token, by the &#x60;id&#x60; of its &#x60;credential&#x60;. Requires &#x60;credentialKind&#x60;, otherwise the request is refused with 400. An empty value selects the empty &#x60;id&#x60;: with &#x60;API_TOKEN&#x60; or &#x60;POLICY_TOKEN&#x60;, the tokens of that kind Qovery could not identify. | 
 **ipAddress** | **string** | Only return this IPv4 or IPv6 address. Qovery stores and returns addresses in canonical form (IPv6 as in RFC 5952: lowercase, zeros compressed) and normalizes this filter the same way, so any valid writing of an address matches. An IPv4-mapped IPv6 address is stored, returned and matched as its IPv4 address. A value that is not an IP address is refused with 400. Requests with no IP address never match. | 
 **ipStatus** | [**AccessHistoryIpStatus**](AccessHistoryIpStatus.md) | Only return the results with this &#x60;ip_status&#x60;. &#x60;UNRESOLVED&#x60; returns the one result for the requests whose IP address Qovery could not see. | 
 **clientFamily** | [**AccessHistoryClientFamily**](AccessHistoryClientFamily.md) | Only count the requests from this client family. | 
 **pageSize** | **int32** | The number of results per page. | [default to 30]
 **continueToken** | **string** | Opaque token for another page: the &#x60;next_page_token&#x60; or &#x60;previous_page_token&#x60; of a page. Send the same filters with it. It keeps the first page&#39;s period, whatever &#x60;from&#x60; and &#x60;to&#x60; say. It pins the results to the first page&#39;s snapshot: hourly rows first written after the first page was read don&#39;t count on the later pages. | 

### Return type

[**OrganizationAccessHistoryIpAddressResponseList**](OrganizationAccessHistoryIpAddressResponseList.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

