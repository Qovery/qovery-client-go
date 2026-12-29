# AdvancedSettingUnmetRequirement

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | Pointer to **NullableString** | The setting that must be set first. Null when the requirement is not a setting, such as a container registry of the organization. | [optional] 
**Label** | Pointer to **string** | The label of the setting &#x60;key&#x60; names, or what is needed when &#x60;key&#x60; is null, as a text to show. | [optional] 
**NeededValue** | Pointer to **interface{}** | The value &#x60;key&#x60; needs, as the settings hold it, or true when &#x60;key&#x60; is null. Can be a boolean, a number, a text, a list, an object or null. | [optional] 
**Scope** | Pointer to **string** | Where the requirement lies. Today &#x60;CLUSTER&#x60;, &#x60;SERVICE&#x60; or &#x60;ORGANIZATION&#x60;; more values can appear. | [optional] 
**ClusterName** | Pointer to **NullableString** | The name of the cluster whose setting must be set. Null when the requirement is not a cluster&#39;s. | [optional] 

## Methods

### NewAdvancedSettingUnmetRequirement

`func NewAdvancedSettingUnmetRequirement() *AdvancedSettingUnmetRequirement`

NewAdvancedSettingUnmetRequirement instantiates a new AdvancedSettingUnmetRequirement object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdvancedSettingUnmetRequirementWithDefaults

`func NewAdvancedSettingUnmetRequirementWithDefaults() *AdvancedSettingUnmetRequirement`

NewAdvancedSettingUnmetRequirementWithDefaults instantiates a new AdvancedSettingUnmetRequirement object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *AdvancedSettingUnmetRequirement) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *AdvancedSettingUnmetRequirement) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *AdvancedSettingUnmetRequirement) SetKey(v string)`

SetKey sets Key field to given value.

### HasKey

`func (o *AdvancedSettingUnmetRequirement) HasKey() bool`

HasKey returns a boolean if a field has been set.

### SetKeyNil

`func (o *AdvancedSettingUnmetRequirement) SetKeyNil(b bool)`

 SetKeyNil sets the value for Key to be an explicit nil

### UnsetKey
`func (o *AdvancedSettingUnmetRequirement) UnsetKey()`

UnsetKey ensures that no value is present for Key, not even an explicit nil
### GetLabel

`func (o *AdvancedSettingUnmetRequirement) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *AdvancedSettingUnmetRequirement) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *AdvancedSettingUnmetRequirement) SetLabel(v string)`

SetLabel sets Label field to given value.

### HasLabel

`func (o *AdvancedSettingUnmetRequirement) HasLabel() bool`

HasLabel returns a boolean if a field has been set.

### GetNeededValue

`func (o *AdvancedSettingUnmetRequirement) GetNeededValue() interface{}`

GetNeededValue returns the NeededValue field if non-nil, zero value otherwise.

### GetNeededValueOk

`func (o *AdvancedSettingUnmetRequirement) GetNeededValueOk() (*interface{}, bool)`

GetNeededValueOk returns a tuple with the NeededValue field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNeededValue

`func (o *AdvancedSettingUnmetRequirement) SetNeededValue(v interface{})`

SetNeededValue sets NeededValue field to given value.

### HasNeededValue

`func (o *AdvancedSettingUnmetRequirement) HasNeededValue() bool`

HasNeededValue returns a boolean if a field has been set.

### SetNeededValueNil

`func (o *AdvancedSettingUnmetRequirement) SetNeededValueNil(b bool)`

 SetNeededValueNil sets the value for NeededValue to be an explicit nil

### UnsetNeededValue
`func (o *AdvancedSettingUnmetRequirement) UnsetNeededValue()`

UnsetNeededValue ensures that no value is present for NeededValue, not even an explicit nil
### GetScope

`func (o *AdvancedSettingUnmetRequirement) GetScope() string`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *AdvancedSettingUnmetRequirement) GetScopeOk() (*string, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *AdvancedSettingUnmetRequirement) SetScope(v string)`

SetScope sets Scope field to given value.

### HasScope

`func (o *AdvancedSettingUnmetRequirement) HasScope() bool`

HasScope returns a boolean if a field has been set.

### GetClusterName

`func (o *AdvancedSettingUnmetRequirement) GetClusterName() string`

GetClusterName returns the ClusterName field if non-nil, zero value otherwise.

### GetClusterNameOk

`func (o *AdvancedSettingUnmetRequirement) GetClusterNameOk() (*string, bool)`

GetClusterNameOk returns a tuple with the ClusterName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterName

`func (o *AdvancedSettingUnmetRequirement) SetClusterName(v string)`

SetClusterName sets ClusterName field to given value.

### HasClusterName

`func (o *AdvancedSettingUnmetRequirement) HasClusterName() bool`

HasClusterName returns a boolean if a field has been set.

### SetClusterNameNil

`func (o *AdvancedSettingUnmetRequirement) SetClusterNameNil(b bool)`

 SetClusterNameNil sets the value for ClusterName to be an explicit nil

### UnsetClusterName
`func (o *AdvancedSettingUnmetRequirement) UnsetClusterName()`

UnsetClusterName ensures that no value is present for ClusterName, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


