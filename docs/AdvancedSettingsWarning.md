# AdvancedSettingsWarning

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | **string** | The key as the body sent it. It names no setting of the resource: the save ignored its value. | 
**Message** | Pointer to **string** | What happened to the key, in English, to show to the user who sent the request. | [optional] 

## Methods

### NewAdvancedSettingsWarning

`func NewAdvancedSettingsWarning(key string, ) *AdvancedSettingsWarning`

NewAdvancedSettingsWarning instantiates a new AdvancedSettingsWarning object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdvancedSettingsWarningWithDefaults

`func NewAdvancedSettingsWarningWithDefaults() *AdvancedSettingsWarning`

NewAdvancedSettingsWarningWithDefaults instantiates a new AdvancedSettingsWarning object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *AdvancedSettingsWarning) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *AdvancedSettingsWarning) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *AdvancedSettingsWarning) SetKey(v string)`

SetKey sets Key field to given value.


### GetMessage

`func (o *AdvancedSettingsWarning) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *AdvancedSettingsWarning) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *AdvancedSettingsWarning) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *AdvancedSettingsWarning) HasMessage() bool`

HasMessage returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


