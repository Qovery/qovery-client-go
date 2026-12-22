# AllowedTrafficSourcesProblemResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **string** | A URI that identifies the problem type. | [optional] 
**Title** | Pointer to **string** | A short summary of the problem. | [optional] 
**Status** | Pointer to **int32** | The HTTP status code. | [optional] 
**Detail** | Pointer to **string** | All the error messages, joined. | [optional] 
**Instance** | Pointer to **string** | The path of the request. | [optional] 
**Errors** | Pointer to [**[]AllowedTrafficSourceErrorResponse**](AllowedTrafficSourceErrorResponse.md) | The errors that concern the whole request, and every refused entry among those checked: after &#x60;TOO_MANY_SOURCES&#x60; no entry is checked, and after &#x60;NOT_AVAILABLE_YET&#x60; no added entry is, so fixing those can reveal more refused entries. Nothing was saved. Absent for a body that can&#39;t be read, for example an unknown &#x60;kind&#x60; or an id that is not a UUID. | [optional] 

## Methods

### NewAllowedTrafficSourcesProblemResponse

`func NewAllowedTrafficSourcesProblemResponse() *AllowedTrafficSourcesProblemResponse`

NewAllowedTrafficSourcesProblemResponse instantiates a new AllowedTrafficSourcesProblemResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAllowedTrafficSourcesProblemResponseWithDefaults

`func NewAllowedTrafficSourcesProblemResponseWithDefaults() *AllowedTrafficSourcesProblemResponse`

NewAllowedTrafficSourcesProblemResponseWithDefaults instantiates a new AllowedTrafficSourcesProblemResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *AllowedTrafficSourcesProblemResponse) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *AllowedTrafficSourcesProblemResponse) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *AllowedTrafficSourcesProblemResponse) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *AllowedTrafficSourcesProblemResponse) HasType() bool`

HasType returns a boolean if a field has been set.

### GetTitle

`func (o *AllowedTrafficSourcesProblemResponse) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *AllowedTrafficSourcesProblemResponse) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *AllowedTrafficSourcesProblemResponse) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *AllowedTrafficSourcesProblemResponse) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### GetStatus

`func (o *AllowedTrafficSourcesProblemResponse) GetStatus() int32`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *AllowedTrafficSourcesProblemResponse) GetStatusOk() (*int32, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *AllowedTrafficSourcesProblemResponse) SetStatus(v int32)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *AllowedTrafficSourcesProblemResponse) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetDetail

`func (o *AllowedTrafficSourcesProblemResponse) GetDetail() string`

GetDetail returns the Detail field if non-nil, zero value otherwise.

### GetDetailOk

`func (o *AllowedTrafficSourcesProblemResponse) GetDetailOk() (*string, bool)`

GetDetailOk returns a tuple with the Detail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetail

`func (o *AllowedTrafficSourcesProblemResponse) SetDetail(v string)`

SetDetail sets Detail field to given value.

### HasDetail

`func (o *AllowedTrafficSourcesProblemResponse) HasDetail() bool`

HasDetail returns a boolean if a field has been set.

### GetInstance

`func (o *AllowedTrafficSourcesProblemResponse) GetInstance() string`

GetInstance returns the Instance field if non-nil, zero value otherwise.

### GetInstanceOk

`func (o *AllowedTrafficSourcesProblemResponse) GetInstanceOk() (*string, bool)`

GetInstanceOk returns a tuple with the Instance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstance

`func (o *AllowedTrafficSourcesProblemResponse) SetInstance(v string)`

SetInstance sets Instance field to given value.

### HasInstance

`func (o *AllowedTrafficSourcesProblemResponse) HasInstance() bool`

HasInstance returns a boolean if a field has been set.

### GetErrors

`func (o *AllowedTrafficSourcesProblemResponse) GetErrors() []AllowedTrafficSourceErrorResponse`

GetErrors returns the Errors field if non-nil, zero value otherwise.

### GetErrorsOk

`func (o *AllowedTrafficSourcesProblemResponse) GetErrorsOk() (*[]AllowedTrafficSourceErrorResponse, bool)`

GetErrorsOk returns a tuple with the Errors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrors

`func (o *AllowedTrafficSourcesProblemResponse) SetErrors(v []AllowedTrafficSourceErrorResponse)`

SetErrors sets Errors field to given value.

### HasErrors

`func (o *AllowedTrafficSourcesProblemResponse) HasErrors() bool`

HasErrors returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


