# AdvancedSettingUnsupportedChoice

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Value** | Pointer to **interface{}** | The refused value, as the settings hold it. Can be a boolean, a number, a text, a list, an object or null. | [optional] 
**UnsupportedReason** | Pointer to **string** | Why a save refuses it, as a sentence to show. | [optional] 

## Methods

### NewAdvancedSettingUnsupportedChoice

`func NewAdvancedSettingUnsupportedChoice() *AdvancedSettingUnsupportedChoice`

NewAdvancedSettingUnsupportedChoice instantiates a new AdvancedSettingUnsupportedChoice object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdvancedSettingUnsupportedChoiceWithDefaults

`func NewAdvancedSettingUnsupportedChoiceWithDefaults() *AdvancedSettingUnsupportedChoice`

NewAdvancedSettingUnsupportedChoiceWithDefaults instantiates a new AdvancedSettingUnsupportedChoice object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetValue

`func (o *AdvancedSettingUnsupportedChoice) GetValue() interface{}`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *AdvancedSettingUnsupportedChoice) GetValueOk() (*interface{}, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *AdvancedSettingUnsupportedChoice) SetValue(v interface{})`

SetValue sets Value field to given value.

### HasValue

`func (o *AdvancedSettingUnsupportedChoice) HasValue() bool`

HasValue returns a boolean if a field has been set.

### SetValueNil

`func (o *AdvancedSettingUnsupportedChoice) SetValueNil(b bool)`

 SetValueNil sets the value for Value to be an explicit nil

### UnsetValue
`func (o *AdvancedSettingUnsupportedChoice) UnsetValue()`

UnsetValue ensures that no value is present for Value, not even an explicit nil
### GetUnsupportedReason

`func (o *AdvancedSettingUnsupportedChoice) GetUnsupportedReason() string`

GetUnsupportedReason returns the UnsupportedReason field if non-nil, zero value otherwise.

### GetUnsupportedReasonOk

`func (o *AdvancedSettingUnsupportedChoice) GetUnsupportedReasonOk() (*string, bool)`

GetUnsupportedReasonOk returns a tuple with the UnsupportedReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnsupportedReason

`func (o *AdvancedSettingUnsupportedChoice) SetUnsupportedReason(v string)`

SetUnsupportedReason sets UnsupportedReason field to given value.

### HasUnsupportedReason

`func (o *AdvancedSettingUnsupportedChoice) HasUnsupportedReason() bool`

HasUnsupportedReason returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


