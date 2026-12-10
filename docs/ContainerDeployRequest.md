# ContainerDeployRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **NullableString** |  | [optional] 
**ImageTag** | Pointer to **NullableString** | Image tag to deploy, for a container with an image source. Sending it for a container with a Git repository source returns 400. A &#x60;null&#x60; value counts as not sent. For a container with a &#x60;build&#x60; source, it is a pinned tag and must be in the Build&#39;s history, else 400 (see &#x60;BuildSource&#x60;).  | [optional] 
**GitCommitId** | Pointer to **NullableString** | Commit to deploy, for a container with a Git repository source. When not specified, the container&#39;s stored commit is deployed. Sending it for a container with an image or a &#x60;build&#x60; source returns 400. A &#x60;null&#x60; value counts as not sent.  | [optional] 

## Methods

### NewContainerDeployRequest

`func NewContainerDeployRequest() *ContainerDeployRequest`

NewContainerDeployRequest instantiates a new ContainerDeployRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewContainerDeployRequestWithDefaults

`func NewContainerDeployRequestWithDefaults() *ContainerDeployRequest`

NewContainerDeployRequestWithDefaults instantiates a new ContainerDeployRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ContainerDeployRequest) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ContainerDeployRequest) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ContainerDeployRequest) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *ContainerDeployRequest) HasId() bool`

HasId returns a boolean if a field has been set.

### SetIdNil

`func (o *ContainerDeployRequest) SetIdNil(b bool)`

 SetIdNil sets the value for Id to be an explicit nil

### UnsetId
`func (o *ContainerDeployRequest) UnsetId()`

UnsetId ensures that no value is present for Id, not even an explicit nil
### GetImageTag

`func (o *ContainerDeployRequest) GetImageTag() string`

GetImageTag returns the ImageTag field if non-nil, zero value otherwise.

### GetImageTagOk

`func (o *ContainerDeployRequest) GetImageTagOk() (*string, bool)`

GetImageTagOk returns a tuple with the ImageTag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImageTag

`func (o *ContainerDeployRequest) SetImageTag(v string)`

SetImageTag sets ImageTag field to given value.

### HasImageTag

`func (o *ContainerDeployRequest) HasImageTag() bool`

HasImageTag returns a boolean if a field has been set.

### SetImageTagNil

`func (o *ContainerDeployRequest) SetImageTagNil(b bool)`

 SetImageTagNil sets the value for ImageTag to be an explicit nil

### UnsetImageTag
`func (o *ContainerDeployRequest) UnsetImageTag()`

UnsetImageTag ensures that no value is present for ImageTag, not even an explicit nil
### GetGitCommitId

`func (o *ContainerDeployRequest) GetGitCommitId() string`

GetGitCommitId returns the GitCommitId field if non-nil, zero value otherwise.

### GetGitCommitIdOk

`func (o *ContainerDeployRequest) GetGitCommitIdOk() (*string, bool)`

GetGitCommitIdOk returns a tuple with the GitCommitId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGitCommitId

`func (o *ContainerDeployRequest) SetGitCommitId(v string)`

SetGitCommitId sets GitCommitId field to given value.

### HasGitCommitId

`func (o *ContainerDeployRequest) HasGitCommitId() bool`

HasGitCommitId returns a boolean if a field has been set.

### SetGitCommitIdNil

`func (o *ContainerDeployRequest) SetGitCommitIdNil(b bool)`

 SetGitCommitIdNil sets the value for GitCommitId to be an explicit nil

### UnsetGitCommitId
`func (o *ContainerDeployRequest) UnsetGitCommitId()`

UnsetGitCommitId ensures that no value is present for GitCommitId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


