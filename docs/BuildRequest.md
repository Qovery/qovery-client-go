# BuildRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Kind** | [**ServiceKindEnum**](ServiceKindEnum.md) | Always &#x60;BUILD&#x60;. | 
**Name** | **string** | Name of the Build, unique within the project. | 
**ClusterId** | **string** | The Build&#39;s home cluster: Qovery pushes the Build&#39;s images to this cluster&#39;s registry. It must be a cluster of the project&#39;s organization. Set at create only: it is read-only on edit.  | 
**GitRepository** | [**ContainerGitRepositorySourceRequest**](ContainerGitRepositorySourceRequest.md) | The Git repository and the Dockerfile that the Build builds. | 
**BuildSettings** | Pointer to [**BuildSettings**](BuildSettings.md) | When sent, it replaces all values: omitted properties take their defaults, they are not merged. When not sent, the defaults of a new application are used.  | [optional] 

## Methods

### NewBuildRequest

`func NewBuildRequest(kind ServiceKindEnum, name string, clusterId string, gitRepository ContainerGitRepositorySourceRequest, ) *BuildRequest`

NewBuildRequest instantiates a new BuildRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBuildRequestWithDefaults

`func NewBuildRequestWithDefaults() *BuildRequest`

NewBuildRequestWithDefaults instantiates a new BuildRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKind

`func (o *BuildRequest) GetKind() ServiceKindEnum`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *BuildRequest) GetKindOk() (*ServiceKindEnum, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *BuildRequest) SetKind(v ServiceKindEnum)`

SetKind sets Kind field to given value.


### GetName

`func (o *BuildRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BuildRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BuildRequest) SetName(v string)`

SetName sets Name field to given value.


### GetClusterId

`func (o *BuildRequest) GetClusterId() string`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *BuildRequest) GetClusterIdOk() (*string, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *BuildRequest) SetClusterId(v string)`

SetClusterId sets ClusterId field to given value.


### GetGitRepository

`func (o *BuildRequest) GetGitRepository() ContainerGitRepositorySourceRequest`

GetGitRepository returns the GitRepository field if non-nil, zero value otherwise.

### GetGitRepositoryOk

`func (o *BuildRequest) GetGitRepositoryOk() (*ContainerGitRepositorySourceRequest, bool)`

GetGitRepositoryOk returns a tuple with the GitRepository field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGitRepository

`func (o *BuildRequest) SetGitRepository(v ContainerGitRepositorySourceRequest)`

SetGitRepository sets GitRepository field to given value.


### GetBuildSettings

`func (o *BuildRequest) GetBuildSettings() BuildSettings`

GetBuildSettings returns the BuildSettings field if non-nil, zero value otherwise.

### GetBuildSettingsOk

`func (o *BuildRequest) GetBuildSettingsOk() (*BuildSettings, bool)`

GetBuildSettingsOk returns a tuple with the BuildSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildSettings

`func (o *BuildRequest) SetBuildSettings(v BuildSettings)`

SetBuildSettings sets BuildSettings field to given value.

### HasBuildSettings

`func (o *BuildRequest) HasBuildSettings() bool`

HasBuildSettings returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


