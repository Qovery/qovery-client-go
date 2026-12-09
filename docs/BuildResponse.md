# BuildResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | [readonly] 
**CreatedAt** | **time.Time** |  | [readonly] 
**UpdatedAt** | Pointer to **time.Time** |  | [optional] [readonly] 
**Kind** | [**ServiceKindEnum**](ServiceKindEnum.md) | Always &#x60;BUILD&#x60;. | 
**Name** | **string** | Name of the Build, unique within the project. | 
**Project** | [**ReferenceObject**](ReferenceObject.md) | The project the Build belongs to. | 
**ClusterId** | **string** | The Build&#39;s home cluster, set at create and read-only since. | 
**GitRepository** | [**ContainerGitRepositorySourceResponse**](ContainerGitRepositorySourceResponse.md) | The Git repository and the Dockerfile that the Build builds. | 
**BuildSettings** | [**BuildSettings**](BuildSettings.md) | The Build&#39;s build settings. | 

## Methods

### NewBuildResponse

`func NewBuildResponse(id string, createdAt time.Time, kind ServiceKindEnum, name string, project ReferenceObject, clusterId string, gitRepository ContainerGitRepositorySourceResponse, buildSettings BuildSettings, ) *BuildResponse`

NewBuildResponse instantiates a new BuildResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBuildResponseWithDefaults

`func NewBuildResponseWithDefaults() *BuildResponse`

NewBuildResponseWithDefaults instantiates a new BuildResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *BuildResponse) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BuildResponse) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BuildResponse) SetId(v string)`

SetId sets Id field to given value.


### GetCreatedAt

`func (o *BuildResponse) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *BuildResponse) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *BuildResponse) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetUpdatedAt

`func (o *BuildResponse) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *BuildResponse) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *BuildResponse) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *BuildResponse) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetKind

`func (o *BuildResponse) GetKind() ServiceKindEnum`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *BuildResponse) GetKindOk() (*ServiceKindEnum, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *BuildResponse) SetKind(v ServiceKindEnum)`

SetKind sets Kind field to given value.


### GetName

`func (o *BuildResponse) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BuildResponse) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BuildResponse) SetName(v string)`

SetName sets Name field to given value.


### GetProject

`func (o *BuildResponse) GetProject() ReferenceObject`

GetProject returns the Project field if non-nil, zero value otherwise.

### GetProjectOk

`func (o *BuildResponse) GetProjectOk() (*ReferenceObject, bool)`

GetProjectOk returns a tuple with the Project field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProject

`func (o *BuildResponse) SetProject(v ReferenceObject)`

SetProject sets Project field to given value.


### GetClusterId

`func (o *BuildResponse) GetClusterId() string`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *BuildResponse) GetClusterIdOk() (*string, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *BuildResponse) SetClusterId(v string)`

SetClusterId sets ClusterId field to given value.


### GetGitRepository

`func (o *BuildResponse) GetGitRepository() ContainerGitRepositorySourceResponse`

GetGitRepository returns the GitRepository field if non-nil, zero value otherwise.

### GetGitRepositoryOk

`func (o *BuildResponse) GetGitRepositoryOk() (*ContainerGitRepositorySourceResponse, bool)`

GetGitRepositoryOk returns a tuple with the GitRepository field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGitRepository

`func (o *BuildResponse) SetGitRepository(v ContainerGitRepositorySourceResponse)`

SetGitRepository sets GitRepository field to given value.


### GetBuildSettings

`func (o *BuildResponse) GetBuildSettings() BuildSettings`

GetBuildSettings returns the BuildSettings field if non-nil, zero value otherwise.

### GetBuildSettingsOk

`func (o *BuildResponse) GetBuildSettingsOk() (*BuildSettings, bool)`

GetBuildSettingsOk returns a tuple with the BuildSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildSettings

`func (o *BuildResponse) SetBuildSettings(v BuildSettings)`

SetBuildSettings sets BuildSettings field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


