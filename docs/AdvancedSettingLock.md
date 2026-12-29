# AdvancedSettingLock

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **string** | When it locks. Today &#x60;AFTER_FIRST_DEPLOYMENT&#x60; (it can&#39;t change after the first deployment) or &#x60;ONCE_SET&#x60; (once it holds a value, it can&#39;t be emptied); more values can appear. | [optional] 
**Reason** | Pointer to **string** | The sentence to show, which says why and what to do instead. | [optional] 

## Methods

### NewAdvancedSettingLock

`func NewAdvancedSettingLock() *AdvancedSettingLock`

NewAdvancedSettingLock instantiates a new AdvancedSettingLock object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdvancedSettingLockWithDefaults

`func NewAdvancedSettingLockWithDefaults() *AdvancedSettingLock`

NewAdvancedSettingLockWithDefaults instantiates a new AdvancedSettingLock object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *AdvancedSettingLock) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *AdvancedSettingLock) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *AdvancedSettingLock) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *AdvancedSettingLock) HasType() bool`

HasType returns a boolean if a field has been set.

### GetReason

`func (o *AdvancedSettingLock) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *AdvancedSettingLock) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *AdvancedSettingLock) SetReason(v string)`

SetReason sets Reason field to given value.

### HasReason

`func (o *AdvancedSettingLock) HasReason() bool`

HasReason returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


