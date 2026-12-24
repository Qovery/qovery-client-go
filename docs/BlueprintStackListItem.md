# BlueprintStackListItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The stack&#39;s id: the &#x60;blueprintId&#x60; that GET and DELETE /blueprint/{blueprintId} and POST /blueprint/{blueprintId}/deploy take. | 
**Name** | **string** |  | 
**IconUri** | **string** | The icon the stack was created with. | 
**Tag** | **string** | The stack&#39;s catalog tag. | 
**Members** | [**[]BlueprintStackListMember**](BlueprintStackListMember.md) | The stack&#39;s members in stage order, the order they deploy in. | 
**LatestDeployment** | Pointer to [**NullableBlueprintStackListItemLatestDeployment**](BlueprintStackListItemLatestDeployment.md) |  | [optional] 
**Site** | Pointer to [**NullableBlueprintStackListItemSite**](BlueprintStackListItemSite.md) |  | [optional] 

## Methods

### NewBlueprintStackListItem

`func NewBlueprintStackListItem(id string, name string, iconUri string, tag string, members []BlueprintStackListMember, ) *BlueprintStackListItem`

NewBlueprintStackListItem instantiates a new BlueprintStackListItem object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBlueprintStackListItemWithDefaults

`func NewBlueprintStackListItemWithDefaults() *BlueprintStackListItem`

NewBlueprintStackListItemWithDefaults instantiates a new BlueprintStackListItem object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *BlueprintStackListItem) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BlueprintStackListItem) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BlueprintStackListItem) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *BlueprintStackListItem) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BlueprintStackListItem) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BlueprintStackListItem) SetName(v string)`

SetName sets Name field to given value.


### GetIconUri

`func (o *BlueprintStackListItem) GetIconUri() string`

GetIconUri returns the IconUri field if non-nil, zero value otherwise.

### GetIconUriOk

`func (o *BlueprintStackListItem) GetIconUriOk() (*string, bool)`

GetIconUriOk returns a tuple with the IconUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIconUri

`func (o *BlueprintStackListItem) SetIconUri(v string)`

SetIconUri sets IconUri field to given value.


### GetTag

`func (o *BlueprintStackListItem) GetTag() string`

GetTag returns the Tag field if non-nil, zero value otherwise.

### GetTagOk

`func (o *BlueprintStackListItem) GetTagOk() (*string, bool)`

GetTagOk returns a tuple with the Tag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTag

`func (o *BlueprintStackListItem) SetTag(v string)`

SetTag sets Tag field to given value.


### GetMembers

`func (o *BlueprintStackListItem) GetMembers() []BlueprintStackListMember`

GetMembers returns the Members field if non-nil, zero value otherwise.

### GetMembersOk

`func (o *BlueprintStackListItem) GetMembersOk() (*[]BlueprintStackListMember, bool)`

GetMembersOk returns a tuple with the Members field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMembers

`func (o *BlueprintStackListItem) SetMembers(v []BlueprintStackListMember)`

SetMembers sets Members field to given value.


### GetLatestDeployment

`func (o *BlueprintStackListItem) GetLatestDeployment() BlueprintStackListItemLatestDeployment`

GetLatestDeployment returns the LatestDeployment field if non-nil, zero value otherwise.

### GetLatestDeploymentOk

`func (o *BlueprintStackListItem) GetLatestDeploymentOk() (*BlueprintStackListItemLatestDeployment, bool)`

GetLatestDeploymentOk returns a tuple with the LatestDeployment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLatestDeployment

`func (o *BlueprintStackListItem) SetLatestDeployment(v BlueprintStackListItemLatestDeployment)`

SetLatestDeployment sets LatestDeployment field to given value.

### HasLatestDeployment

`func (o *BlueprintStackListItem) HasLatestDeployment() bool`

HasLatestDeployment returns a boolean if a field has been set.

### SetLatestDeploymentNil

`func (o *BlueprintStackListItem) SetLatestDeploymentNil(b bool)`

 SetLatestDeploymentNil sets the value for LatestDeployment to be an explicit nil

### UnsetLatestDeployment
`func (o *BlueprintStackListItem) UnsetLatestDeployment()`

UnsetLatestDeployment ensures that no value is present for LatestDeployment, not even an explicit nil
### GetSite

`func (o *BlueprintStackListItem) GetSite() BlueprintStackListItemSite`

GetSite returns the Site field if non-nil, zero value otherwise.

### GetSiteOk

`func (o *BlueprintStackListItem) GetSiteOk() (*BlueprintStackListItemSite, bool)`

GetSiteOk returns a tuple with the Site field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSite

`func (o *BlueprintStackListItem) SetSite(v BlueprintStackListItemSite)`

SetSite sets Site field to given value.

### HasSite

`func (o *BlueprintStackListItem) HasSite() bool`

HasSite returns a boolean if a field has been set.

### SetSiteNil

`func (o *BlueprintStackListItem) SetSiteNil(b bool)`

 SetSiteNil sets the value for Site to be an explicit nil

### UnsetSite
`func (o *BlueprintStackListItem) UnsetSite()`

UnsetSite ensures that no value is present for Site, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


