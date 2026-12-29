# AdvancedSettingRequirement

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | Pointer to **string** | The key of the setting that must hold &#x60;value&#x60;, in the advanced settings that &#x60;scope&#x60; names. | [optional] 
**Value** | Pointer to **interface{}** | The value &#x60;key&#x60; must hold. It can be a boolean, a number, a text, a list, an object or null. | [optional] 
**Scope** | Pointer to **string** | Where &#x60;key&#x60; lives: &#x60;CLUSTER&#x60;, the advanced settings of the cluster (the service&#39;s cluster for a service setting), or &#x60;SERVICE&#x60;, those of the same service; more values can appear. | [optional] 

## Methods

### NewAdvancedSettingRequirement

`func NewAdvancedSettingRequirement() *AdvancedSettingRequirement`

NewAdvancedSettingRequirement instantiates a new AdvancedSettingRequirement object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdvancedSettingRequirementWithDefaults

`func NewAdvancedSettingRequirementWithDefaults() *AdvancedSettingRequirement`

NewAdvancedSettingRequirementWithDefaults instantiates a new AdvancedSettingRequirement object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *AdvancedSettingRequirement) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *AdvancedSettingRequirement) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *AdvancedSettingRequirement) SetKey(v string)`

SetKey sets Key field to given value.

### HasKey

`func (o *AdvancedSettingRequirement) HasKey() bool`

HasKey returns a boolean if a field has been set.

### GetValue

`func (o *AdvancedSettingRequirement) GetValue() interface{}`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *AdvancedSettingRequirement) GetValueOk() (*interface{}, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *AdvancedSettingRequirement) SetValue(v interface{})`

SetValue sets Value field to given value.

### HasValue

`func (o *AdvancedSettingRequirement) HasValue() bool`

HasValue returns a boolean if a field has been set.

### SetValueNil

`func (o *AdvancedSettingRequirement) SetValueNil(b bool)`

 SetValueNil sets the value for Value to be an explicit nil

### UnsetValue
`func (o *AdvancedSettingRequirement) UnsetValue()`

UnsetValue ensures that no value is present for Value, not even an explicit nil
### GetScope

`func (o *AdvancedSettingRequirement) GetScope() string`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *AdvancedSettingRequirement) GetScopeOk() (*string, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *AdvancedSettingRequirement) SetScope(v string)`

SetScope sets Scope field to given value.

### HasScope

`func (o *AdvancedSettingRequirement) HasScope() bool`

HasScope returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


