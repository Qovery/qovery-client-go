# BlueprintStackListItemSite

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | Pointer to **NullableString** | The HTTPS address the site is served at: the non-secret &#x60;url&#x60; output of the stack&#39;s member that has one (the CDN), as its last deploy reported it. Null before the CDN&#39;s first deploy. | [optional] 
**Source** | Pointer to [**NullableBlueprintStackListSiteSource**](BlueprintStackListSiteSource.md) |  | [optional] 

## Methods

### NewBlueprintStackListItemSite

`func NewBlueprintStackListItemSite() *BlueprintStackListItemSite`

NewBlueprintStackListItemSite instantiates a new BlueprintStackListItemSite object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBlueprintStackListItemSiteWithDefaults

`func NewBlueprintStackListItemSiteWithDefaults() *BlueprintStackListItemSite`

NewBlueprintStackListItemSiteWithDefaults instantiates a new BlueprintStackListItemSite object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUrl

`func (o *BlueprintStackListItemSite) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *BlueprintStackListItemSite) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *BlueprintStackListItemSite) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *BlueprintStackListItemSite) HasUrl() bool`

HasUrl returns a boolean if a field has been set.

### SetUrlNil

`func (o *BlueprintStackListItemSite) SetUrlNil(b bool)`

 SetUrlNil sets the value for Url to be an explicit nil

### UnsetUrl
`func (o *BlueprintStackListItemSite) UnsetUrl()`

UnsetUrl ensures that no value is present for Url, not even an explicit nil
### GetSource

`func (o *BlueprintStackListItemSite) GetSource() BlueprintStackListSiteSource`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *BlueprintStackListItemSite) GetSourceOk() (*BlueprintStackListSiteSource, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *BlueprintStackListItemSite) SetSource(v BlueprintStackListSiteSource)`

SetSource sets Source field to given value.

### HasSource

`func (o *BlueprintStackListItemSite) HasSource() bool`

HasSource returns a boolean if a field has been set.

### SetSourceNil

`func (o *BlueprintStackListItemSite) SetSourceNil(b bool)`

 SetSourceNil sets the value for Source to be an explicit nil

### UnsetSource
`func (o *BlueprintStackListItemSite) UnsetSource()`

UnsetSource ensures that no value is present for Source, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


