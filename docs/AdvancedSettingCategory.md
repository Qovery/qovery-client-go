# AdvancedSettingCategory

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | The category&#39;s identifier, which a setting&#39;s &#x60;category&#x60; names, for example &#x60;traffic&#x60;. | [optional] 
**Title** | Pointer to **string** | The title to show. | [optional] 
**Topics** | Pointer to [**[]AdvancedSettingTopic**](AdvancedSettingTopic.md) | The topics of the category, in the order to show them. | [optional] 

## Methods

### NewAdvancedSettingCategory

`func NewAdvancedSettingCategory() *AdvancedSettingCategory`

NewAdvancedSettingCategory instantiates a new AdvancedSettingCategory object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdvancedSettingCategoryWithDefaults

`func NewAdvancedSettingCategoryWithDefaults() *AdvancedSettingCategory`

NewAdvancedSettingCategoryWithDefaults instantiates a new AdvancedSettingCategory object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *AdvancedSettingCategory) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AdvancedSettingCategory) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AdvancedSettingCategory) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *AdvancedSettingCategory) HasId() bool`

HasId returns a boolean if a field has been set.

### GetTitle

`func (o *AdvancedSettingCategory) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *AdvancedSettingCategory) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *AdvancedSettingCategory) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *AdvancedSettingCategory) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### GetTopics

`func (o *AdvancedSettingCategory) GetTopics() []AdvancedSettingTopic`

GetTopics returns the Topics field if non-nil, zero value otherwise.

### GetTopicsOk

`func (o *AdvancedSettingCategory) GetTopicsOk() (*[]AdvancedSettingTopic, bool)`

GetTopicsOk returns a tuple with the Topics field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTopics

`func (o *AdvancedSettingCategory) SetTopics(v []AdvancedSettingTopic)`

SetTopics sets Topics field to given value.

### HasTopics

`func (o *AdvancedSettingCategory) HasTopics() bool`

HasTopics returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


