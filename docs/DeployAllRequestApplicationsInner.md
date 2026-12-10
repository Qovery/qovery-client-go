# DeployAllRequestApplicationsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApplicationId** | **string** | id of the application to be deployed. | 
**GitCommitId** | Pointer to **string** | Commit ID to deploy. Can be empty only if the service has been already deployed (in this case the service version won&#39;t be changed). Ignored for an application with an image source. Returns 400 for an application with a &#x60;build&#x60; source. An empty value counts as not sent.  | [optional] 
**ImageTag** | Pointer to **string** | Image tag to deploy, for an application with an image source. When not sent, the stored tag is deployed. Sending it for an application with a Git repository source returns 400. An empty value counts as not sent. For an application with a &#x60;build&#x60; source, it is a pinned tag and must be in the Build&#39;s history, else 400 (see &#x60;BuildSource&#x60;).  | [optional] 

## Methods

### NewDeployAllRequestApplicationsInner

`func NewDeployAllRequestApplicationsInner(applicationId string, ) *DeployAllRequestApplicationsInner`

NewDeployAllRequestApplicationsInner instantiates a new DeployAllRequestApplicationsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDeployAllRequestApplicationsInnerWithDefaults

`func NewDeployAllRequestApplicationsInnerWithDefaults() *DeployAllRequestApplicationsInner`

NewDeployAllRequestApplicationsInnerWithDefaults instantiates a new DeployAllRequestApplicationsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApplicationId

`func (o *DeployAllRequestApplicationsInner) GetApplicationId() string`

GetApplicationId returns the ApplicationId field if non-nil, zero value otherwise.

### GetApplicationIdOk

`func (o *DeployAllRequestApplicationsInner) GetApplicationIdOk() (*string, bool)`

GetApplicationIdOk returns a tuple with the ApplicationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationId

`func (o *DeployAllRequestApplicationsInner) SetApplicationId(v string)`

SetApplicationId sets ApplicationId field to given value.


### GetGitCommitId

`func (o *DeployAllRequestApplicationsInner) GetGitCommitId() string`

GetGitCommitId returns the GitCommitId field if non-nil, zero value otherwise.

### GetGitCommitIdOk

`func (o *DeployAllRequestApplicationsInner) GetGitCommitIdOk() (*string, bool)`

GetGitCommitIdOk returns a tuple with the GitCommitId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGitCommitId

`func (o *DeployAllRequestApplicationsInner) SetGitCommitId(v string)`

SetGitCommitId sets GitCommitId field to given value.

### HasGitCommitId

`func (o *DeployAllRequestApplicationsInner) HasGitCommitId() bool`

HasGitCommitId returns a boolean if a field has been set.

### GetImageTag

`func (o *DeployAllRequestApplicationsInner) GetImageTag() string`

GetImageTag returns the ImageTag field if non-nil, zero value otherwise.

### GetImageTagOk

`func (o *DeployAllRequestApplicationsInner) GetImageTagOk() (*string, bool)`

GetImageTagOk returns a tuple with the ImageTag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImageTag

`func (o *DeployAllRequestApplicationsInner) SetImageTag(v string)`

SetImageTag sets ImageTag field to given value.

### HasImageTag

`func (o *DeployAllRequestApplicationsInner) HasImageTag() bool`

HasImageTag returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


