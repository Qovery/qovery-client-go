# AdvancedSettingsConflictResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | **string** | The setting key. | 
**CurrentValue** | Pointer to **interface{}** | The value the key holds now. It can be a boolean, a number, a text, a list, an object or null. For &#x60;envoy.custom_certificate&#x60;, &#x60;tls_key&#x60; is its &#x60;sha256:&#x60; fingerprint: &#x60;expected&#x60; accepts it as it is. | [optional] 
**ChangedAt** | Pointer to **NullableTime** | When a save set the key to &#x60;current_value&#x60;, if a save of the last 3 days did. Null otherwise. | [optional] 
**Origin** | Pointer to **string** | The client the change came from, as that client reported it, not a verified identity. Today &#x60;API&#x60;, &#x60;CLI&#x60;, &#x60;CONSOLE&#x60;, &#x60;GIT&#x60;, &#x60;QOVERY_INTERNAL&#x60;, &#x60;SKILL&#x60;, &#x60;TERRAFORM_PROVIDER&#x60; or &#x60;UNKNOWN&#x60;, which goes with a null &#x60;changed_at&#x60;; more values can appear. | [optional] 

## Methods

### NewAdvancedSettingsConflictResponse

`func NewAdvancedSettingsConflictResponse(key string, ) *AdvancedSettingsConflictResponse`

NewAdvancedSettingsConflictResponse instantiates a new AdvancedSettingsConflictResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdvancedSettingsConflictResponseWithDefaults

`func NewAdvancedSettingsConflictResponseWithDefaults() *AdvancedSettingsConflictResponse`

NewAdvancedSettingsConflictResponseWithDefaults instantiates a new AdvancedSettingsConflictResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *AdvancedSettingsConflictResponse) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *AdvancedSettingsConflictResponse) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *AdvancedSettingsConflictResponse) SetKey(v string)`

SetKey sets Key field to given value.


### GetCurrentValue

`func (o *AdvancedSettingsConflictResponse) GetCurrentValue() interface{}`

GetCurrentValue returns the CurrentValue field if non-nil, zero value otherwise.

### GetCurrentValueOk

`func (o *AdvancedSettingsConflictResponse) GetCurrentValueOk() (*interface{}, bool)`

GetCurrentValueOk returns a tuple with the CurrentValue field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentValue

`func (o *AdvancedSettingsConflictResponse) SetCurrentValue(v interface{})`

SetCurrentValue sets CurrentValue field to given value.

### HasCurrentValue

`func (o *AdvancedSettingsConflictResponse) HasCurrentValue() bool`

HasCurrentValue returns a boolean if a field has been set.

### SetCurrentValueNil

`func (o *AdvancedSettingsConflictResponse) SetCurrentValueNil(b bool)`

 SetCurrentValueNil sets the value for CurrentValue to be an explicit nil

### UnsetCurrentValue
`func (o *AdvancedSettingsConflictResponse) UnsetCurrentValue()`

UnsetCurrentValue ensures that no value is present for CurrentValue, not even an explicit nil
### GetChangedAt

`func (o *AdvancedSettingsConflictResponse) GetChangedAt() time.Time`

GetChangedAt returns the ChangedAt field if non-nil, zero value otherwise.

### GetChangedAtOk

`func (o *AdvancedSettingsConflictResponse) GetChangedAtOk() (*time.Time, bool)`

GetChangedAtOk returns a tuple with the ChangedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChangedAt

`func (o *AdvancedSettingsConflictResponse) SetChangedAt(v time.Time)`

SetChangedAt sets ChangedAt field to given value.

### HasChangedAt

`func (o *AdvancedSettingsConflictResponse) HasChangedAt() bool`

HasChangedAt returns a boolean if a field has been set.

### SetChangedAtNil

`func (o *AdvancedSettingsConflictResponse) SetChangedAtNil(b bool)`

 SetChangedAtNil sets the value for ChangedAt to be an explicit nil

### UnsetChangedAt
`func (o *AdvancedSettingsConflictResponse) UnsetChangedAt()`

UnsetChangedAt ensures that no value is present for ChangedAt, not even an explicit nil
### GetOrigin

`func (o *AdvancedSettingsConflictResponse) GetOrigin() string`

GetOrigin returns the Origin field if non-nil, zero value otherwise.

### GetOriginOk

`func (o *AdvancedSettingsConflictResponse) GetOriginOk() (*string, bool)`

GetOriginOk returns a tuple with the Origin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrigin

`func (o *AdvancedSettingsConflictResponse) SetOrigin(v string)`

SetOrigin sets Origin field to given value.

### HasOrigin

`func (o *AdvancedSettingsConflictResponse) HasOrigin() bool`

HasOrigin returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


