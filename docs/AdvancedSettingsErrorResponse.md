# AdvancedSettingsErrorResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | **string** | The setting key the error is about. &#x60;\&quot;\&quot;&#x60; when the error concerns no single key, such as a body that isn&#39;t JSON. | 
**RelatedKeys** | Pointer to **[]string** | The other settings the problem ties &#x60;key&#x60; to, such as the minimum a maximum must not go below. Empty when there are none. | [optional] 
**Code** | Pointer to **string** | Why the key is refused. Today &#x60;INVALID_BODY&#x60;, &#x60;UNKNOWN_KEY&#x60;, &#x60;ALIAS_KEY&#x60;, &#x60;CHANGED_AND_RESET&#x60;, &#x60;EXPECTED_WITHOUT_CHANGE&#x60;, &#x60;INVALID_TYPE&#x60;, &#x60;RESET_NOT_ALLOWED&#x60;, &#x60;NOT_EDITABLE&#x60; or &#x60;INVALID_VALUE&#x60;; more values can appear. The operation&#39;s description says which codes it sends and what they mean. | [optional] 
**Message** | Pointer to **string** | What to fix, in English, to show to the user who sent the request. It can quote the refused value. | [optional] 
**Source** | Pointer to **string** | &#x60;request&#x60; when the request brings the error. &#x60;stored&#x60; when the stored settings already fail the same check, so leaving the key out of the request doesn&#39;t fix it. More values can appear. | [optional] 

## Methods

### NewAdvancedSettingsErrorResponse

`func NewAdvancedSettingsErrorResponse(key string, ) *AdvancedSettingsErrorResponse`

NewAdvancedSettingsErrorResponse instantiates a new AdvancedSettingsErrorResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdvancedSettingsErrorResponseWithDefaults

`func NewAdvancedSettingsErrorResponseWithDefaults() *AdvancedSettingsErrorResponse`

NewAdvancedSettingsErrorResponseWithDefaults instantiates a new AdvancedSettingsErrorResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *AdvancedSettingsErrorResponse) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *AdvancedSettingsErrorResponse) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *AdvancedSettingsErrorResponse) SetKey(v string)`

SetKey sets Key field to given value.


### GetRelatedKeys

`func (o *AdvancedSettingsErrorResponse) GetRelatedKeys() []string`

GetRelatedKeys returns the RelatedKeys field if non-nil, zero value otherwise.

### GetRelatedKeysOk

`func (o *AdvancedSettingsErrorResponse) GetRelatedKeysOk() (*[]string, bool)`

GetRelatedKeysOk returns a tuple with the RelatedKeys field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRelatedKeys

`func (o *AdvancedSettingsErrorResponse) SetRelatedKeys(v []string)`

SetRelatedKeys sets RelatedKeys field to given value.

### HasRelatedKeys

`func (o *AdvancedSettingsErrorResponse) HasRelatedKeys() bool`

HasRelatedKeys returns a boolean if a field has been set.

### GetCode

`func (o *AdvancedSettingsErrorResponse) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *AdvancedSettingsErrorResponse) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *AdvancedSettingsErrorResponse) SetCode(v string)`

SetCode sets Code field to given value.

### HasCode

`func (o *AdvancedSettingsErrorResponse) HasCode() bool`

HasCode returns a boolean if a field has been set.

### GetMessage

`func (o *AdvancedSettingsErrorResponse) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *AdvancedSettingsErrorResponse) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *AdvancedSettingsErrorResponse) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *AdvancedSettingsErrorResponse) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetSource

`func (o *AdvancedSettingsErrorResponse) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *AdvancedSettingsErrorResponse) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *AdvancedSettingsErrorResponse) SetSource(v string)`

SetSource sets Source field to given value.

### HasSource

`func (o *AdvancedSettingsErrorResponse) HasSource() bool`

HasSource returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


