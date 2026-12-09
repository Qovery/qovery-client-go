# BuildEditRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Kind** | [**ServiceKindEnum**](ServiceKindEnum.md) | Always &#x60;BUILD&#x60;. | 
**Name** | **string** | Name of the Build, unique within the project. | 
**GitRepository** | [**ContainerGitRepositorySourceRequest**](ContainerGitRepositorySourceRequest.md) | The Git repository and the Dockerfile that the Build builds. It replaces the stored ones. | 
**BuildSettings** | Pointer to [**BuildSettings**](BuildSettings.md) | When sent, it replaces all stored values: omitted properties take their defaults, they are not merged. When not sent, the stored values are kept.  | [optional] 

## Methods

### NewBuildEditRequest

`func NewBuildEditRequest(kind ServiceKindEnum, name string, gitRepository ContainerGitRepositorySourceRequest, ) *BuildEditRequest`

NewBuildEditRequest instantiates a new BuildEditRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBuildEditRequestWithDefaults

`func NewBuildEditRequestWithDefaults() *BuildEditRequest`

NewBuildEditRequestWithDefaults instantiates a new BuildEditRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKind

`func (o *BuildEditRequest) GetKind() ServiceKindEnum`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *BuildEditRequest) GetKindOk() (*ServiceKindEnum, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *BuildEditRequest) SetKind(v ServiceKindEnum)`

SetKind sets Kind field to given value.


### GetName

`func (o *BuildEditRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BuildEditRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BuildEditRequest) SetName(v string)`

SetName sets Name field to given value.


### GetGitRepository

`func (o *BuildEditRequest) GetGitRepository() ContainerGitRepositorySourceRequest`

GetGitRepository returns the GitRepository field if non-nil, zero value otherwise.

### GetGitRepositoryOk

`func (o *BuildEditRequest) GetGitRepositoryOk() (*ContainerGitRepositorySourceRequest, bool)`

GetGitRepositoryOk returns a tuple with the GitRepository field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGitRepository

`func (o *BuildEditRequest) SetGitRepository(v ContainerGitRepositorySourceRequest)`

SetGitRepository sets GitRepository field to given value.


### GetBuildSettings

`func (o *BuildEditRequest) GetBuildSettings() BuildSettings`

GetBuildSettings returns the BuildSettings field if non-nil, zero value otherwise.

### GetBuildSettingsOk

`func (o *BuildEditRequest) GetBuildSettingsOk() (*BuildSettings, bool)`

GetBuildSettingsOk returns a tuple with the BuildSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildSettings

`func (o *BuildEditRequest) SetBuildSettings(v BuildSettings)`

SetBuildSettings sets BuildSettings field to given value.

### HasBuildSettings

`func (o *BuildEditRequest) HasBuildSettings() bool`

HasBuildSettings returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


