# AdvancedSettingTopic

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | The topic&#39;s identifier, which a setting&#39;s &#x60;topic&#x60; names, for example &#x60;timeouts_and_retries&#x60;. No two topics of one answer share it. | [optional] 
**Title** | Pointer to **string** | The title to show. | [optional] 
**Description** | Pointer to **string** | One sentence on what the topic&#39;s settings are for. | [optional] 
**SearchWords** | Pointer to **[]string** | Words and error codes people type to find the topic&#39;s settings, such as &#x60;504&#x60; or &#x60;websocket&#x60;. | [optional] 

## Methods

### NewAdvancedSettingTopic

`func NewAdvancedSettingTopic() *AdvancedSettingTopic`

NewAdvancedSettingTopic instantiates a new AdvancedSettingTopic object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdvancedSettingTopicWithDefaults

`func NewAdvancedSettingTopicWithDefaults() *AdvancedSettingTopic`

NewAdvancedSettingTopicWithDefaults instantiates a new AdvancedSettingTopic object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *AdvancedSettingTopic) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AdvancedSettingTopic) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AdvancedSettingTopic) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *AdvancedSettingTopic) HasId() bool`

HasId returns a boolean if a field has been set.

### GetTitle

`func (o *AdvancedSettingTopic) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *AdvancedSettingTopic) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *AdvancedSettingTopic) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *AdvancedSettingTopic) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### GetDescription

`func (o *AdvancedSettingTopic) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *AdvancedSettingTopic) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *AdvancedSettingTopic) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *AdvancedSettingTopic) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetSearchWords

`func (o *AdvancedSettingTopic) GetSearchWords() []string`

GetSearchWords returns the SearchWords field if non-nil, zero value otherwise.

### GetSearchWordsOk

`func (o *AdvancedSettingTopic) GetSearchWordsOk() (*[]string, bool)`

GetSearchWordsOk returns a tuple with the SearchWords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSearchWords

`func (o *AdvancedSettingTopic) SetSearchWords(v []string)`

SetSearchWords sets SearchWords field to given value.

### HasSearchWords

`func (o *AdvancedSettingTopic) HasSearchWords() bool`

HasSearchWords returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


