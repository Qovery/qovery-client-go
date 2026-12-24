# BlueprintStackListSiteSource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Provider** | [**GitProviderEnum**](GitProviderEnum.md) |  | 
**Name** | **string** | The repository&#39;s name on its Git provider. | 
**Url** | **string** | The repository&#39;s address, without user info, query or fragment. | 
**Branch** | **string** | The branch the Build builds. | 
**CommitId** | Pointer to **NullableString** | The commit the Build last built. Null before its first build. | [optional] 
**CommitMessage** | Pointer to **NullableString** | That commit&#39;s message. Null before the Build&#39;s first build. | [optional] 
**CommitAuthorName** | Pointer to **NullableString** | That commit&#39;s author. Null before the Build&#39;s first build. | [optional] 
**CommitAuthorAvatarUrl** | Pointer to **NullableString** | That commit&#39;s author avatar. Null before the Build&#39;s first build, or when the Git provider gave none. | [optional] 
**CommitPageUrl** | Pointer to **NullableString** | That commit&#39;s page on the Git provider. Null before the Build&#39;s first build, or when the Git provider gave none. | [optional] 

## Methods

### NewBlueprintStackListSiteSource

`func NewBlueprintStackListSiteSource(provider GitProviderEnum, name string, url string, branch string, ) *BlueprintStackListSiteSource`

NewBlueprintStackListSiteSource instantiates a new BlueprintStackListSiteSource object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBlueprintStackListSiteSourceWithDefaults

`func NewBlueprintStackListSiteSourceWithDefaults() *BlueprintStackListSiteSource`

NewBlueprintStackListSiteSourceWithDefaults instantiates a new BlueprintStackListSiteSource object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProvider

`func (o *BlueprintStackListSiteSource) GetProvider() GitProviderEnum`

GetProvider returns the Provider field if non-nil, zero value otherwise.

### GetProviderOk

`func (o *BlueprintStackListSiteSource) GetProviderOk() (*GitProviderEnum, bool)`

GetProviderOk returns a tuple with the Provider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProvider

`func (o *BlueprintStackListSiteSource) SetProvider(v GitProviderEnum)`

SetProvider sets Provider field to given value.


### GetName

`func (o *BlueprintStackListSiteSource) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BlueprintStackListSiteSource) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BlueprintStackListSiteSource) SetName(v string)`

SetName sets Name field to given value.


### GetUrl

`func (o *BlueprintStackListSiteSource) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *BlueprintStackListSiteSource) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *BlueprintStackListSiteSource) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetBranch

`func (o *BlueprintStackListSiteSource) GetBranch() string`

GetBranch returns the Branch field if non-nil, zero value otherwise.

### GetBranchOk

`func (o *BlueprintStackListSiteSource) GetBranchOk() (*string, bool)`

GetBranchOk returns a tuple with the Branch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBranch

`func (o *BlueprintStackListSiteSource) SetBranch(v string)`

SetBranch sets Branch field to given value.


### GetCommitId

`func (o *BlueprintStackListSiteSource) GetCommitId() string`

GetCommitId returns the CommitId field if non-nil, zero value otherwise.

### GetCommitIdOk

`func (o *BlueprintStackListSiteSource) GetCommitIdOk() (*string, bool)`

GetCommitIdOk returns a tuple with the CommitId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommitId

`func (o *BlueprintStackListSiteSource) SetCommitId(v string)`

SetCommitId sets CommitId field to given value.

### HasCommitId

`func (o *BlueprintStackListSiteSource) HasCommitId() bool`

HasCommitId returns a boolean if a field has been set.

### SetCommitIdNil

`func (o *BlueprintStackListSiteSource) SetCommitIdNil(b bool)`

 SetCommitIdNil sets the value for CommitId to be an explicit nil

### UnsetCommitId
`func (o *BlueprintStackListSiteSource) UnsetCommitId()`

UnsetCommitId ensures that no value is present for CommitId, not even an explicit nil
### GetCommitMessage

`func (o *BlueprintStackListSiteSource) GetCommitMessage() string`

GetCommitMessage returns the CommitMessage field if non-nil, zero value otherwise.

### GetCommitMessageOk

`func (o *BlueprintStackListSiteSource) GetCommitMessageOk() (*string, bool)`

GetCommitMessageOk returns a tuple with the CommitMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommitMessage

`func (o *BlueprintStackListSiteSource) SetCommitMessage(v string)`

SetCommitMessage sets CommitMessage field to given value.

### HasCommitMessage

`func (o *BlueprintStackListSiteSource) HasCommitMessage() bool`

HasCommitMessage returns a boolean if a field has been set.

### SetCommitMessageNil

`func (o *BlueprintStackListSiteSource) SetCommitMessageNil(b bool)`

 SetCommitMessageNil sets the value for CommitMessage to be an explicit nil

### UnsetCommitMessage
`func (o *BlueprintStackListSiteSource) UnsetCommitMessage()`

UnsetCommitMessage ensures that no value is present for CommitMessage, not even an explicit nil
### GetCommitAuthorName

`func (o *BlueprintStackListSiteSource) GetCommitAuthorName() string`

GetCommitAuthorName returns the CommitAuthorName field if non-nil, zero value otherwise.

### GetCommitAuthorNameOk

`func (o *BlueprintStackListSiteSource) GetCommitAuthorNameOk() (*string, bool)`

GetCommitAuthorNameOk returns a tuple with the CommitAuthorName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommitAuthorName

`func (o *BlueprintStackListSiteSource) SetCommitAuthorName(v string)`

SetCommitAuthorName sets CommitAuthorName field to given value.

### HasCommitAuthorName

`func (o *BlueprintStackListSiteSource) HasCommitAuthorName() bool`

HasCommitAuthorName returns a boolean if a field has been set.

### SetCommitAuthorNameNil

`func (o *BlueprintStackListSiteSource) SetCommitAuthorNameNil(b bool)`

 SetCommitAuthorNameNil sets the value for CommitAuthorName to be an explicit nil

### UnsetCommitAuthorName
`func (o *BlueprintStackListSiteSource) UnsetCommitAuthorName()`

UnsetCommitAuthorName ensures that no value is present for CommitAuthorName, not even an explicit nil
### GetCommitAuthorAvatarUrl

`func (o *BlueprintStackListSiteSource) GetCommitAuthorAvatarUrl() string`

GetCommitAuthorAvatarUrl returns the CommitAuthorAvatarUrl field if non-nil, zero value otherwise.

### GetCommitAuthorAvatarUrlOk

`func (o *BlueprintStackListSiteSource) GetCommitAuthorAvatarUrlOk() (*string, bool)`

GetCommitAuthorAvatarUrlOk returns a tuple with the CommitAuthorAvatarUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommitAuthorAvatarUrl

`func (o *BlueprintStackListSiteSource) SetCommitAuthorAvatarUrl(v string)`

SetCommitAuthorAvatarUrl sets CommitAuthorAvatarUrl field to given value.

### HasCommitAuthorAvatarUrl

`func (o *BlueprintStackListSiteSource) HasCommitAuthorAvatarUrl() bool`

HasCommitAuthorAvatarUrl returns a boolean if a field has been set.

### SetCommitAuthorAvatarUrlNil

`func (o *BlueprintStackListSiteSource) SetCommitAuthorAvatarUrlNil(b bool)`

 SetCommitAuthorAvatarUrlNil sets the value for CommitAuthorAvatarUrl to be an explicit nil

### UnsetCommitAuthorAvatarUrl
`func (o *BlueprintStackListSiteSource) UnsetCommitAuthorAvatarUrl()`

UnsetCommitAuthorAvatarUrl ensures that no value is present for CommitAuthorAvatarUrl, not even an explicit nil
### GetCommitPageUrl

`func (o *BlueprintStackListSiteSource) GetCommitPageUrl() string`

GetCommitPageUrl returns the CommitPageUrl field if non-nil, zero value otherwise.

### GetCommitPageUrlOk

`func (o *BlueprintStackListSiteSource) GetCommitPageUrlOk() (*string, bool)`

GetCommitPageUrlOk returns a tuple with the CommitPageUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommitPageUrl

`func (o *BlueprintStackListSiteSource) SetCommitPageUrl(v string)`

SetCommitPageUrl sets CommitPageUrl field to given value.

### HasCommitPageUrl

`func (o *BlueprintStackListSiteSource) HasCommitPageUrl() bool`

HasCommitPageUrl returns a boolean if a field has been set.

### SetCommitPageUrlNil

`func (o *BlueprintStackListSiteSource) SetCommitPageUrlNil(b bool)`

 SetCommitPageUrlNil sets the value for CommitPageUrl to be an explicit nil

### UnsetCommitPageUrl
`func (o *BlueprintStackListSiteSource) UnsetCommitPageUrl()`

UnsetCommitPageUrl ensures that no value is present for CommitPageUrl, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


