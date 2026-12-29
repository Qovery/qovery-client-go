# AdvancedSettingCommonValue

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Value** | Pointer to **interface{}** | The value, for example 60. It can be a boolean, a number, a text, a list, an object or null. | [optional] 
**Explanation** | Pointer to **string** | A short explanation, for example \&quot;One minute\&quot;. | [optional] 

## Methods

### NewAdvancedSettingCommonValue

`func NewAdvancedSettingCommonValue() *AdvancedSettingCommonValue`

NewAdvancedSettingCommonValue instantiates a new AdvancedSettingCommonValue object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdvancedSettingCommonValueWithDefaults

`func NewAdvancedSettingCommonValueWithDefaults() *AdvancedSettingCommonValue`

NewAdvancedSettingCommonValueWithDefaults instantiates a new AdvancedSettingCommonValue object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetValue

`func (o *AdvancedSettingCommonValue) GetValue() interface{}`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *AdvancedSettingCommonValue) GetValueOk() (*interface{}, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *AdvancedSettingCommonValue) SetValue(v interface{})`

SetValue sets Value field to given value.

### HasValue

`func (o *AdvancedSettingCommonValue) HasValue() bool`

HasValue returns a boolean if a field has been set.

### SetValueNil

`func (o *AdvancedSettingCommonValue) SetValueNil(b bool)`

 SetValueNil sets the value for Value to be an explicit nil

### UnsetValue
`func (o *AdvancedSettingCommonValue) UnsetValue()`

UnsetValue ensures that no value is present for Value, not even an explicit nil
### GetExplanation

`func (o *AdvancedSettingCommonValue) GetExplanation() string`

GetExplanation returns the Explanation field if non-nil, zero value otherwise.

### GetExplanationOk

`func (o *AdvancedSettingCommonValue) GetExplanationOk() (*string, bool)`

GetExplanationOk returns a tuple with the Explanation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExplanation

`func (o *AdvancedSettingCommonValue) SetExplanation(v string)`

SetExplanation sets Explanation field to given value.

### HasExplanation

`func (o *AdvancedSettingCommonValue) HasExplanation() bool`

HasExplanation returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


