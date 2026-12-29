# AdvancedSettingImpact

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **string** | What it causes. Today &#x60;DOWNTIME&#x60;, &#x60;CLOUD_COST&#x60;, &#x60;SERVICES_REDEPLOY&#x60; or &#x60;PENDING_INSTANCES&#x60;; more values can appear. | [optional] 
**Text** | Pointer to **string** | The sentence to show. | [optional] 

## Methods

### NewAdvancedSettingImpact

`func NewAdvancedSettingImpact() *AdvancedSettingImpact`

NewAdvancedSettingImpact instantiates a new AdvancedSettingImpact object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdvancedSettingImpactWithDefaults

`func NewAdvancedSettingImpactWithDefaults() *AdvancedSettingImpact`

NewAdvancedSettingImpactWithDefaults instantiates a new AdvancedSettingImpact object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *AdvancedSettingImpact) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *AdvancedSettingImpact) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *AdvancedSettingImpact) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *AdvancedSettingImpact) HasType() bool`

HasType returns a boolean if a field has been set.

### GetText

`func (o *AdvancedSettingImpact) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *AdvancedSettingImpact) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *AdvancedSettingImpact) SetText(v string)`

SetText sets Text field to given value.

### HasText

`func (o *AdvancedSettingImpact) HasText() bool`

HasText returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


