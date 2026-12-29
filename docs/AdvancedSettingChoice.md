# AdvancedSettingChoice

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Value** | Pointer to **interface{}** | The value, as &#x60;stored_as&#x60; says. It can be a boolean, a number, a text, a list, an object or null. | [optional] 
**Title** | Pointer to **string** | The title to show. | [optional] 
**Explanation** | Pointer to **string** | What the value does. Can be empty. | [optional] 
**WhenToUse** | Pointer to **string** | When to pick it. Can be empty. | [optional] 
**Caution** | Pointer to **string** | What to check before picking it. Can be empty. | [optional] 

## Methods

### NewAdvancedSettingChoice

`func NewAdvancedSettingChoice() *AdvancedSettingChoice`

NewAdvancedSettingChoice instantiates a new AdvancedSettingChoice object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdvancedSettingChoiceWithDefaults

`func NewAdvancedSettingChoiceWithDefaults() *AdvancedSettingChoice`

NewAdvancedSettingChoiceWithDefaults instantiates a new AdvancedSettingChoice object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetValue

`func (o *AdvancedSettingChoice) GetValue() interface{}`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *AdvancedSettingChoice) GetValueOk() (*interface{}, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *AdvancedSettingChoice) SetValue(v interface{})`

SetValue sets Value field to given value.

### HasValue

`func (o *AdvancedSettingChoice) HasValue() bool`

HasValue returns a boolean if a field has been set.

### SetValueNil

`func (o *AdvancedSettingChoice) SetValueNil(b bool)`

 SetValueNil sets the value for Value to be an explicit nil

### UnsetValue
`func (o *AdvancedSettingChoice) UnsetValue()`

UnsetValue ensures that no value is present for Value, not even an explicit nil
### GetTitle

`func (o *AdvancedSettingChoice) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *AdvancedSettingChoice) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *AdvancedSettingChoice) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *AdvancedSettingChoice) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### GetExplanation

`func (o *AdvancedSettingChoice) GetExplanation() string`

GetExplanation returns the Explanation field if non-nil, zero value otherwise.

### GetExplanationOk

`func (o *AdvancedSettingChoice) GetExplanationOk() (*string, bool)`

GetExplanationOk returns a tuple with the Explanation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExplanation

`func (o *AdvancedSettingChoice) SetExplanation(v string)`

SetExplanation sets Explanation field to given value.

### HasExplanation

`func (o *AdvancedSettingChoice) HasExplanation() bool`

HasExplanation returns a boolean if a field has been set.

### GetWhenToUse

`func (o *AdvancedSettingChoice) GetWhenToUse() string`

GetWhenToUse returns the WhenToUse field if non-nil, zero value otherwise.

### GetWhenToUseOk

`func (o *AdvancedSettingChoice) GetWhenToUseOk() (*string, bool)`

GetWhenToUseOk returns a tuple with the WhenToUse field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWhenToUse

`func (o *AdvancedSettingChoice) SetWhenToUse(v string)`

SetWhenToUse sets WhenToUse field to given value.

### HasWhenToUse

`func (o *AdvancedSettingChoice) HasWhenToUse() bool`

HasWhenToUse returns a boolean if a field has been set.

### GetCaution

`func (o *AdvancedSettingChoice) GetCaution() string`

GetCaution returns the Caution field if non-nil, zero value otherwise.

### GetCautionOk

`func (o *AdvancedSettingChoice) GetCautionOk() (*string, bool)`

GetCautionOk returns a tuple with the Caution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCaution

`func (o *AdvancedSettingChoice) SetCaution(v string)`

SetCaution sets Caution field to given value.

### HasCaution

`func (o *AdvancedSettingChoice) HasCaution() bool`

HasCaution returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


