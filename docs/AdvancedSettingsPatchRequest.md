# AdvancedSettingsPatchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Changes** | Pointer to **map[string]interface{}** | The new value of each key. Each value can be a boolean, a number, a text, a list, an object or null, and must have the type the settings schema gives the key: &#x60;null&#x60; only for a key that can be null. A value replaces the stored one whole: send the whole list or object. For &#x60;envoy.custom_certificate&#x60;, &#x60;tls_key&#x60; takes the private key itself: its &#x60;sha256:&#x60; fingerprint, as a 409 shows it, is refused. | [optional] 
**Reset** | Pointer to **[]string** | The keys to set back to their default value, which the operation&#39;s description gives. A key can&#39;t be both here and in &#x60;changes&#x60;. | [optional] 
**Expected** | Pointer to **map[string]interface{}** | The value the client read for keys of &#x60;changes&#x60; or &#x60;reset&#x60;. Each value can be a boolean, a number, a text, a list, an object or null. When a key&#39;s stored value is no longer this one, nothing is saved and the API answers 409. A key whose stored value already is the one the request sets is no conflict, so a request that succeeded can be sent again. For &#x60;envoy.custom_certificate&#x60;, &#x60;tls_key&#x60; can be the private key or its &#x60;sha256:&#x60; fingerprint. | [optional] 

## Methods

### NewAdvancedSettingsPatchRequest

`func NewAdvancedSettingsPatchRequest() *AdvancedSettingsPatchRequest`

NewAdvancedSettingsPatchRequest instantiates a new AdvancedSettingsPatchRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdvancedSettingsPatchRequestWithDefaults

`func NewAdvancedSettingsPatchRequestWithDefaults() *AdvancedSettingsPatchRequest`

NewAdvancedSettingsPatchRequestWithDefaults instantiates a new AdvancedSettingsPatchRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetChanges

`func (o *AdvancedSettingsPatchRequest) GetChanges() map[string]interface{}`

GetChanges returns the Changes field if non-nil, zero value otherwise.

### GetChangesOk

`func (o *AdvancedSettingsPatchRequest) GetChangesOk() (*map[string]interface{}, bool)`

GetChangesOk returns a tuple with the Changes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChanges

`func (o *AdvancedSettingsPatchRequest) SetChanges(v map[string]interface{})`

SetChanges sets Changes field to given value.

### HasChanges

`func (o *AdvancedSettingsPatchRequest) HasChanges() bool`

HasChanges returns a boolean if a field has been set.

### GetReset

`func (o *AdvancedSettingsPatchRequest) GetReset() []string`

GetReset returns the Reset field if non-nil, zero value otherwise.

### GetResetOk

`func (o *AdvancedSettingsPatchRequest) GetResetOk() (*[]string, bool)`

GetResetOk returns a tuple with the Reset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReset

`func (o *AdvancedSettingsPatchRequest) SetReset(v []string)`

SetReset sets Reset field to given value.

### HasReset

`func (o *AdvancedSettingsPatchRequest) HasReset() bool`

HasReset returns a boolean if a field has been set.

### GetExpected

`func (o *AdvancedSettingsPatchRequest) GetExpected() map[string]interface{}`

GetExpected returns the Expected field if non-nil, zero value otherwise.

### GetExpectedOk

`func (o *AdvancedSettingsPatchRequest) GetExpectedOk() (*map[string]interface{}, bool)`

GetExpectedOk returns a tuple with the Expected field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpected

`func (o *AdvancedSettingsPatchRequest) SetExpected(v map[string]interface{})`

SetExpected sets Expected field to given value.

### HasExpected

`func (o *AdvancedSettingsPatchRequest) HasExpected() bool`

HasExpected returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


