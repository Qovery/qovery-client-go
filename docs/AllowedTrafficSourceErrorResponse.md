# AllowedTrafficSourceErrorResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | [**AllowedTrafficSourceErrorCode**](AllowedTrafficSourceErrorCode.md) |  | 
**Index** | **NullableInt32** | Position of the entry in the request&#39;s &#x60;sources&#x60;, from 0. Null for &#x60;TOO_MANY_SOURCES&#x60; and &#x60;NOT_AVAILABLE_YET&#x60;, which concern the whole request. | 
**Kind** | [**NullableAllowedTrafficSourceKind**](AllowedTrafficSourceKind.md) | The entry&#39;s &#x60;kind&#x60; as sent. Null when &#x60;index&#x60; is null. | 
**Id** | **NullableString** | The entry&#39;s &#x60;id&#x60; as sent. Null when &#x60;index&#x60; is null. | 
**Message** | **string** | Text to show beside the entry, or above the list when &#x60;index&#x60; is null. | 

## Methods

### NewAllowedTrafficSourceErrorResponse

`func NewAllowedTrafficSourceErrorResponse(code AllowedTrafficSourceErrorCode, index NullableInt32, kind NullableAllowedTrafficSourceKind, id NullableString, message string, ) *AllowedTrafficSourceErrorResponse`

NewAllowedTrafficSourceErrorResponse instantiates a new AllowedTrafficSourceErrorResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAllowedTrafficSourceErrorResponseWithDefaults

`func NewAllowedTrafficSourceErrorResponseWithDefaults() *AllowedTrafficSourceErrorResponse`

NewAllowedTrafficSourceErrorResponseWithDefaults instantiates a new AllowedTrafficSourceErrorResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCode

`func (o *AllowedTrafficSourceErrorResponse) GetCode() AllowedTrafficSourceErrorCode`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *AllowedTrafficSourceErrorResponse) GetCodeOk() (*AllowedTrafficSourceErrorCode, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *AllowedTrafficSourceErrorResponse) SetCode(v AllowedTrafficSourceErrorCode)`

SetCode sets Code field to given value.


### GetIndex

`func (o *AllowedTrafficSourceErrorResponse) GetIndex() int32`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *AllowedTrafficSourceErrorResponse) GetIndexOk() (*int32, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *AllowedTrafficSourceErrorResponse) SetIndex(v int32)`

SetIndex sets Index field to given value.


### SetIndexNil

`func (o *AllowedTrafficSourceErrorResponse) SetIndexNil(b bool)`

 SetIndexNil sets the value for Index to be an explicit nil

### UnsetIndex
`func (o *AllowedTrafficSourceErrorResponse) UnsetIndex()`

UnsetIndex ensures that no value is present for Index, not even an explicit nil
### GetKind

`func (o *AllowedTrafficSourceErrorResponse) GetKind() AllowedTrafficSourceKind`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *AllowedTrafficSourceErrorResponse) GetKindOk() (*AllowedTrafficSourceKind, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *AllowedTrafficSourceErrorResponse) SetKind(v AllowedTrafficSourceKind)`

SetKind sets Kind field to given value.


### SetKindNil

`func (o *AllowedTrafficSourceErrorResponse) SetKindNil(b bool)`

 SetKindNil sets the value for Kind to be an explicit nil

### UnsetKind
`func (o *AllowedTrafficSourceErrorResponse) UnsetKind()`

UnsetKind ensures that no value is present for Kind, not even an explicit nil
### GetId

`func (o *AllowedTrafficSourceErrorResponse) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AllowedTrafficSourceErrorResponse) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AllowedTrafficSourceErrorResponse) SetId(v string)`

SetId sets Id field to given value.


### SetIdNil

`func (o *AllowedTrafficSourceErrorResponse) SetIdNil(b bool)`

 SetIdNil sets the value for Id to be an explicit nil

### UnsetId
`func (o *AllowedTrafficSourceErrorResponse) UnsetId()`

UnsetId ensures that no value is present for Id, not even an explicit nil
### GetMessage

`func (o *AllowedTrafficSourceErrorResponse) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *AllowedTrafficSourceErrorResponse) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *AllowedTrafficSourceErrorResponse) SetMessage(v string)`

SetMessage sets Message field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


