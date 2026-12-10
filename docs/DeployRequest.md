# DeployRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**GitCommitId** | Pointer to **string** | Commit ID to deploy, for an application with a Git repository source. When not sent, the stored commit is deployed. Sending it for an application with an image source, or for a service with a &#x60;build&#x60; source, returns 400. An empty value counts as not sent.  | [optional] 
**ImageTag** | Pointer to **string** | Image tag to deploy, for an application with an image source. When not sent, the stored tag is deployed. Sending it for an application with a Git repository source returns 400. An empty value counts as not sent. For a service with a &#x60;build&#x60; source, it is a pinned tag and must be in the Build&#39;s history, else 400 (see &#x60;BuildSource&#x60;).  | [optional] 

## Methods

### NewDeployRequest

`func NewDeployRequest() *DeployRequest`

NewDeployRequest instantiates a new DeployRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDeployRequestWithDefaults

`func NewDeployRequestWithDefaults() *DeployRequest`

NewDeployRequestWithDefaults instantiates a new DeployRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetGitCommitId

`func (o *DeployRequest) GetGitCommitId() string`

GetGitCommitId returns the GitCommitId field if non-nil, zero value otherwise.

### GetGitCommitIdOk

`func (o *DeployRequest) GetGitCommitIdOk() (*string, bool)`

GetGitCommitIdOk returns a tuple with the GitCommitId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGitCommitId

`func (o *DeployRequest) SetGitCommitId(v string)`

SetGitCommitId sets GitCommitId field to given value.

### HasGitCommitId

`func (o *DeployRequest) HasGitCommitId() bool`

HasGitCommitId returns a boolean if a field has been set.

### GetImageTag

`func (o *DeployRequest) GetImageTag() string`

GetImageTag returns the ImageTag field if non-nil, zero value otherwise.

### GetImageTagOk

`func (o *DeployRequest) GetImageTagOk() (*string, bool)`

GetImageTagOk returns a tuple with the ImageTag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImageTag

`func (o *DeployRequest) SetImageTag(v string)`

SetImageTag sets ImageTag field to given value.

### HasImageTag

`func (o *DeployRequest) HasImageTag() bool`

HasImageTag returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


