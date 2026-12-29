# AdvancedSettingsHistory

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Available** | Pointer to **bool** | False when the last changes couldn&#39;t be read: every &#x60;last_change&#x60; is then null, and clients show the last change as unknown. | [optional] 
**WindowDays** | Pointer to **NullableInt32** | How many days back the last changes were read: as far back as the organization keeps its events, at most 30. Null when &#x60;available&#x60; is false. | [optional] 

## Methods

### NewAdvancedSettingsHistory

`func NewAdvancedSettingsHistory() *AdvancedSettingsHistory`

NewAdvancedSettingsHistory instantiates a new AdvancedSettingsHistory object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdvancedSettingsHistoryWithDefaults

`func NewAdvancedSettingsHistoryWithDefaults() *AdvancedSettingsHistory`

NewAdvancedSettingsHistoryWithDefaults instantiates a new AdvancedSettingsHistory object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAvailable

`func (o *AdvancedSettingsHistory) GetAvailable() bool`

GetAvailable returns the Available field if non-nil, zero value otherwise.

### GetAvailableOk

`func (o *AdvancedSettingsHistory) GetAvailableOk() (*bool, bool)`

GetAvailableOk returns a tuple with the Available field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailable

`func (o *AdvancedSettingsHistory) SetAvailable(v bool)`

SetAvailable sets Available field to given value.

### HasAvailable

`func (o *AdvancedSettingsHistory) HasAvailable() bool`

HasAvailable returns a boolean if a field has been set.

### GetWindowDays

`func (o *AdvancedSettingsHistory) GetWindowDays() int32`

GetWindowDays returns the WindowDays field if non-nil, zero value otherwise.

### GetWindowDaysOk

`func (o *AdvancedSettingsHistory) GetWindowDaysOk() (*int32, bool)`

GetWindowDaysOk returns a tuple with the WindowDays field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWindowDays

`func (o *AdvancedSettingsHistory) SetWindowDays(v int32)`

SetWindowDays sets WindowDays field to given value.

### HasWindowDays

`func (o *AdvancedSettingsHistory) HasWindowDays() bool`

HasWindowDays returns a boolean if a field has been set.

### SetWindowDaysNil

`func (o *AdvancedSettingsHistory) SetWindowDaysNil(b bool)`

 SetWindowDaysNil sets the value for WindowDays to be an explicit nil

### UnsetWindowDays
`func (o *AdvancedSettingsHistory) UnsetWindowDays()`

UnsetWindowDays ensures that no value is present for WindowDays, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


