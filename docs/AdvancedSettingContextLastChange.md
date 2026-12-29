# AdvancedSettingContextLastChange

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ChangedAt** | Pointer to **NullableTime** | When the change was made. Null, with &#x60;origin&#x60; &#x60;UNKNOWN&#x60;, when the key changed but no recorded change explains its current value: something that records no change set it since, such as a migration. It doesn&#39;t mean the key never changed. | [optional] 
**Origin** | Pointer to **string** | The client the change came from, as that client reported it: not a verified identity, nor an audit record. Today &#x60;API&#x60;, &#x60;CLI&#x60;, &#x60;CONSOLE&#x60;, &#x60;GIT&#x60;, &#x60;QOVERY_INTERNAL&#x60; (a Qovery team member made the change; no client can claim it), &#x60;SKILL&#x60;, &#x60;TERRAFORM_PROVIDER&#x60; or &#x60;UNKNOWN&#x60; (with a null &#x60;changed_at&#x60;); more values can appear. | [optional] 

## Methods

### NewAdvancedSettingContextLastChange

`func NewAdvancedSettingContextLastChange() *AdvancedSettingContextLastChange`

NewAdvancedSettingContextLastChange instantiates a new AdvancedSettingContextLastChange object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdvancedSettingContextLastChangeWithDefaults

`func NewAdvancedSettingContextLastChangeWithDefaults() *AdvancedSettingContextLastChange`

NewAdvancedSettingContextLastChangeWithDefaults instantiates a new AdvancedSettingContextLastChange object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetChangedAt

`func (o *AdvancedSettingContextLastChange) GetChangedAt() time.Time`

GetChangedAt returns the ChangedAt field if non-nil, zero value otherwise.

### GetChangedAtOk

`func (o *AdvancedSettingContextLastChange) GetChangedAtOk() (*time.Time, bool)`

GetChangedAtOk returns a tuple with the ChangedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChangedAt

`func (o *AdvancedSettingContextLastChange) SetChangedAt(v time.Time)`

SetChangedAt sets ChangedAt field to given value.

### HasChangedAt

`func (o *AdvancedSettingContextLastChange) HasChangedAt() bool`

HasChangedAt returns a boolean if a field has been set.

### SetChangedAtNil

`func (o *AdvancedSettingContextLastChange) SetChangedAtNil(b bool)`

 SetChangedAtNil sets the value for ChangedAt to be an explicit nil

### UnsetChangedAt
`func (o *AdvancedSettingContextLastChange) UnsetChangedAt()`

UnsetChangedAt ensures that no value is present for ChangedAt, not even an explicit nil
### GetOrigin

`func (o *AdvancedSettingContextLastChange) GetOrigin() string`

GetOrigin returns the Origin field if non-nil, zero value otherwise.

### GetOriginOk

`func (o *AdvancedSettingContextLastChange) GetOriginOk() (*string, bool)`

GetOriginOk returns a tuple with the Origin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrigin

`func (o *AdvancedSettingContextLastChange) SetOrigin(v string)`

SetOrigin sets Origin field to given value.

### HasOrigin

`func (o *AdvancedSettingContextLastChange) HasOrigin() bool`

HasOrigin returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


