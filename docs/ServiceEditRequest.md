# ServiceEditRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Kind** | [**ServiceKindEnum**](ServiceKindEnum.md) | Always &#x60;BUILD&#x60;. | 
**Name** | **string** | Name of the Build, unique within the project. | 
**GitRepository** | [**ContainerGitRepositorySourceRequest**](ContainerGitRepositorySourceRequest.md) | The Git repository and the Dockerfile that the Build builds. It replaces the stored ones. | 
**BuildSettings** | Pointer to [**BuildSettings**](BuildSettings.md) | When sent, it replaces all stored values: omitted properties take their defaults, they are not merged. When not sent, the stored values are kept.  | [optional] 

## Methods

### NewServiceEditRequest

`func NewServiceEditRequest(kind ServiceKindEnum, name string, gitRepository ContainerGitRepositorySourceRequest, ) *ServiceEditRequest`

NewServiceEditRequest instantiates a new ServiceEditRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServiceEditRequestWithDefaults

`func NewServiceEditRequestWithDefaults() *ServiceEditRequest`

NewServiceEditRequestWithDefaults instantiates a new ServiceEditRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKind

`func (o *ServiceEditRequest) GetKind() ServiceKindEnum`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *ServiceEditRequest) GetKindOk() (*ServiceKindEnum, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *ServiceEditRequest) SetKind(v ServiceKindEnum)`

SetKind sets Kind field to given value.


### GetName

`func (o *ServiceEditRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ServiceEditRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ServiceEditRequest) SetName(v string)`

SetName sets Name field to given value.


### GetGitRepository

`func (o *ServiceEditRequest) GetGitRepository() ContainerGitRepositorySourceRequest`

GetGitRepository returns the GitRepository field if non-nil, zero value otherwise.

### GetGitRepositoryOk

`func (o *ServiceEditRequest) GetGitRepositoryOk() (*ContainerGitRepositorySourceRequest, bool)`

GetGitRepositoryOk returns a tuple with the GitRepository field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGitRepository

`func (o *ServiceEditRequest) SetGitRepository(v ContainerGitRepositorySourceRequest)`

SetGitRepository sets GitRepository field to given value.


### GetBuildSettings

`func (o *ServiceEditRequest) GetBuildSettings() BuildSettings`

GetBuildSettings returns the BuildSettings field if non-nil, zero value otherwise.

### GetBuildSettingsOk

`func (o *ServiceEditRequest) GetBuildSettingsOk() (*BuildSettings, bool)`

GetBuildSettingsOk returns a tuple with the BuildSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildSettings

`func (o *ServiceEditRequest) SetBuildSettings(v BuildSettings)`

SetBuildSettings sets BuildSettings field to given value.

### HasBuildSettings

`func (o *ServiceEditRequest) HasBuildSettings() bool`

HasBuildSettings returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


