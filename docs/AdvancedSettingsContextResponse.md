# AdvancedSettingsContextResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**History** | Pointer to [**AdvancedSettingsHistory**](AdvancedSettingsHistory.md) |  | [optional] 
**Settings** | Pointer to [**[]AdvancedSettingContext**](AdvancedSettingContext.md) | The keys with something to say, ordered by key. A key that isn&#39;t listed takes the definitions&#39; default, can be changed, applies, and has no known last change. Each entry answers for its own key only: a save can still be refused because of another key&#39;s value. | [optional] 

## Methods

### NewAdvancedSettingsContextResponse

`func NewAdvancedSettingsContextResponse() *AdvancedSettingsContextResponse`

NewAdvancedSettingsContextResponse instantiates a new AdvancedSettingsContextResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdvancedSettingsContextResponseWithDefaults

`func NewAdvancedSettingsContextResponseWithDefaults() *AdvancedSettingsContextResponse`

NewAdvancedSettingsContextResponseWithDefaults instantiates a new AdvancedSettingsContextResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetHistory

`func (o *AdvancedSettingsContextResponse) GetHistory() AdvancedSettingsHistory`

GetHistory returns the History field if non-nil, zero value otherwise.

### GetHistoryOk

`func (o *AdvancedSettingsContextResponse) GetHistoryOk() (*AdvancedSettingsHistory, bool)`

GetHistoryOk returns a tuple with the History field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHistory

`func (o *AdvancedSettingsContextResponse) SetHistory(v AdvancedSettingsHistory)`

SetHistory sets History field to given value.

### HasHistory

`func (o *AdvancedSettingsContextResponse) HasHistory() bool`

HasHistory returns a boolean if a field has been set.

### GetSettings

`func (o *AdvancedSettingsContextResponse) GetSettings() []AdvancedSettingContext`

GetSettings returns the Settings field if non-nil, zero value otherwise.

### GetSettingsOk

`func (o *AdvancedSettingsContextResponse) GetSettingsOk() (*[]AdvancedSettingContext, bool)`

GetSettingsOk returns a tuple with the Settings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSettings

`func (o *AdvancedSettingsContextResponse) SetSettings(v []AdvancedSettingContext)`

SetSettings sets Settings field to given value.

### HasSettings

`func (o *AdvancedSettingsContextResponse) HasSettings() bool`

HasSettings returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


