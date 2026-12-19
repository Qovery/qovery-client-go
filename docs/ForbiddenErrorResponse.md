# ForbiddenErrorResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Error** | Pointer to **string** | Machine-readable reason. &#x60;IP_NOT_ALLOWED&#x60;: the request is made with an API or policy token from an address outside the token&#39;s &#x60;allowed_cidrs&#x60;. New codes can appear: do not reject an unknown value. | [optional] 
**Message** | Pointer to **string** | Plain text to show to the user. | [optional] 
**ClientIp** | Pointer to **NullableString** | The client address Qovery saw for this request. Null when Qovery could not tell it: a token with ranges is then refused. | [optional] 
**RequestId** | Pointer to **string** | Id of the request, to give Qovery support. | [optional] 

## Methods

### NewForbiddenErrorResponse

`func NewForbiddenErrorResponse() *ForbiddenErrorResponse`

NewForbiddenErrorResponse instantiates a new ForbiddenErrorResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewForbiddenErrorResponseWithDefaults

`func NewForbiddenErrorResponseWithDefaults() *ForbiddenErrorResponse`

NewForbiddenErrorResponseWithDefaults instantiates a new ForbiddenErrorResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetError

`func (o *ForbiddenErrorResponse) GetError() string`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *ForbiddenErrorResponse) GetErrorOk() (*string, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *ForbiddenErrorResponse) SetError(v string)`

SetError sets Error field to given value.

### HasError

`func (o *ForbiddenErrorResponse) HasError() bool`

HasError returns a boolean if a field has been set.

### GetMessage

`func (o *ForbiddenErrorResponse) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *ForbiddenErrorResponse) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *ForbiddenErrorResponse) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *ForbiddenErrorResponse) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetClientIp

`func (o *ForbiddenErrorResponse) GetClientIp() string`

GetClientIp returns the ClientIp field if non-nil, zero value otherwise.

### GetClientIpOk

`func (o *ForbiddenErrorResponse) GetClientIpOk() (*string, bool)`

GetClientIpOk returns a tuple with the ClientIp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientIp

`func (o *ForbiddenErrorResponse) SetClientIp(v string)`

SetClientIp sets ClientIp field to given value.

### HasClientIp

`func (o *ForbiddenErrorResponse) HasClientIp() bool`

HasClientIp returns a boolean if a field has been set.

### SetClientIpNil

`func (o *ForbiddenErrorResponse) SetClientIpNil(b bool)`

 SetClientIpNil sets the value for ClientIp to be an explicit nil

### UnsetClientIp
`func (o *ForbiddenErrorResponse) UnsetClientIp()`

UnsetClientIp ensures that no value is present for ClientIp, not even an explicit nil
### GetRequestId

`func (o *ForbiddenErrorResponse) GetRequestId() string`

GetRequestId returns the RequestId field if non-nil, zero value otherwise.

### GetRequestIdOk

`func (o *ForbiddenErrorResponse) GetRequestIdOk() (*string, bool)`

GetRequestIdOk returns a tuple with the RequestId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestId

`func (o *ForbiddenErrorResponse) SetRequestId(v string)`

SetRequestId sets RequestId field to given value.

### HasRequestId

`func (o *ForbiddenErrorResponse) HasRequestId() bool`

HasRequestId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


