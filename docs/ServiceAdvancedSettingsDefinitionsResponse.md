# ServiceAdvancedSettingsDefinitionsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Categories** | Pointer to [**[]AdvancedSettingCategory**](AdvancedSettingCategory.md) | The categories that group the settings, in the order to show them, each with its topics. | [optional] 
**CommonNeeds** | Pointer to [**[]AdvancedSettingCommonNeed**](AdvancedSettingCommonNeed.md) | Ready searches to offer before people type, in the order to show them. | [optional] 
**Settings** | Pointer to [**[]ServiceAdvancedSettingDefinition**](ServiceAdvancedSettingDefinition.md) | One definition per service advanced setting, sorted by &#x60;position&#x60;. A key that several service types have is listed once. | [optional] 

## Methods

### NewServiceAdvancedSettingsDefinitionsResponse

`func NewServiceAdvancedSettingsDefinitionsResponse() *ServiceAdvancedSettingsDefinitionsResponse`

NewServiceAdvancedSettingsDefinitionsResponse instantiates a new ServiceAdvancedSettingsDefinitionsResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServiceAdvancedSettingsDefinitionsResponseWithDefaults

`func NewServiceAdvancedSettingsDefinitionsResponseWithDefaults() *ServiceAdvancedSettingsDefinitionsResponse`

NewServiceAdvancedSettingsDefinitionsResponseWithDefaults instantiates a new ServiceAdvancedSettingsDefinitionsResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCategories

`func (o *ServiceAdvancedSettingsDefinitionsResponse) GetCategories() []AdvancedSettingCategory`

GetCategories returns the Categories field if non-nil, zero value otherwise.

### GetCategoriesOk

`func (o *ServiceAdvancedSettingsDefinitionsResponse) GetCategoriesOk() (*[]AdvancedSettingCategory, bool)`

GetCategoriesOk returns a tuple with the Categories field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategories

`func (o *ServiceAdvancedSettingsDefinitionsResponse) SetCategories(v []AdvancedSettingCategory)`

SetCategories sets Categories field to given value.

### HasCategories

`func (o *ServiceAdvancedSettingsDefinitionsResponse) HasCategories() bool`

HasCategories returns a boolean if a field has been set.

### GetCommonNeeds

`func (o *ServiceAdvancedSettingsDefinitionsResponse) GetCommonNeeds() []AdvancedSettingCommonNeed`

GetCommonNeeds returns the CommonNeeds field if non-nil, zero value otherwise.

### GetCommonNeedsOk

`func (o *ServiceAdvancedSettingsDefinitionsResponse) GetCommonNeedsOk() (*[]AdvancedSettingCommonNeed, bool)`

GetCommonNeedsOk returns a tuple with the CommonNeeds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommonNeeds

`func (o *ServiceAdvancedSettingsDefinitionsResponse) SetCommonNeeds(v []AdvancedSettingCommonNeed)`

SetCommonNeeds sets CommonNeeds field to given value.

### HasCommonNeeds

`func (o *ServiceAdvancedSettingsDefinitionsResponse) HasCommonNeeds() bool`

HasCommonNeeds returns a boolean if a field has been set.

### GetSettings

`func (o *ServiceAdvancedSettingsDefinitionsResponse) GetSettings() []ServiceAdvancedSettingDefinition`

GetSettings returns the Settings field if non-nil, zero value otherwise.

### GetSettingsOk

`func (o *ServiceAdvancedSettingsDefinitionsResponse) GetSettingsOk() (*[]ServiceAdvancedSettingDefinition, bool)`

GetSettingsOk returns a tuple with the Settings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSettings

`func (o *ServiceAdvancedSettingsDefinitionsResponse) SetSettings(v []ServiceAdvancedSettingDefinition)`

SetSettings sets Settings field to given value.

### HasSettings

`func (o *ServiceAdvancedSettingsDefinitionsResponse) HasSettings() bool`

HasSettings returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


