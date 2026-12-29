# AdvancedSettingSpecialValue

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Value** | Pointer to **interface{}** | The value, for example -1. It can be a boolean, a number, a text, a list, an object or null. | [optional] 
**Meaning** | Pointer to **string** | What it means, for example \&quot;No limit\&quot;. | [optional] 

## Methods

### NewAdvancedSettingSpecialValue

`func NewAdvancedSettingSpecialValue() *AdvancedSettingSpecialValue`

NewAdvancedSettingSpecialValue instantiates a new AdvancedSettingSpecialValue object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdvancedSettingSpecialValueWithDefaults

`func NewAdvancedSettingSpecialValueWithDefaults() *AdvancedSettingSpecialValue`

NewAdvancedSettingSpecialValueWithDefaults instantiates a new AdvancedSettingSpecialValue object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetValue

`func (o *AdvancedSettingSpecialValue) GetValue() interface{}`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *AdvancedSettingSpecialValue) GetValueOk() (*interface{}, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *AdvancedSettingSpecialValue) SetValue(v interface{})`

SetValue sets Value field to given value.

### HasValue

`func (o *AdvancedSettingSpecialValue) HasValue() bool`

HasValue returns a boolean if a field has been set.

### SetValueNil

`func (o *AdvancedSettingSpecialValue) SetValueNil(b bool)`

 SetValueNil sets the value for Value to be an explicit nil

### UnsetValue
`func (o *AdvancedSettingSpecialValue) UnsetValue()`

UnsetValue ensures that no value is present for Value, not even an explicit nil
### GetMeaning

`func (o *AdvancedSettingSpecialValue) GetMeaning() string`

GetMeaning returns the Meaning field if non-nil, zero value otherwise.

### GetMeaningOk

`func (o *AdvancedSettingSpecialValue) GetMeaningOk() (*string, bool)`

GetMeaningOk returns a tuple with the Meaning field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeaning

`func (o *AdvancedSettingSpecialValue) SetMeaning(v string)`

SetMeaning sets Meaning field to given value.

### HasMeaning

`func (o *AdvancedSettingSpecialValue) HasMeaning() bool`

HasMeaning returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


