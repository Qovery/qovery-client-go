# ServiceResponse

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

### NewServiceResponse

`func NewServiceResponse(id string, createdAt time.Time, kind ServiceKindEnum, name string, project ReferenceObject, clusterId string, gitRepository ContainerGitRepositorySourceResponse, buildSettings BuildSettings, ) *ServiceResponse`

NewServiceResponse instantiates a new ServiceResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServiceResponseWithDefaults

`func NewServiceResponseWithDefaults() *ServiceResponse`

NewServiceResponseWithDefaults instantiates a new ServiceResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ServiceResponse) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ServiceResponse) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ServiceResponse) SetId(v string)`

SetId sets Id field to given value.


### GetCreatedAt

`func (o *ServiceResponse) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ServiceResponse) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ServiceResponse) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetUpdatedAt

`func (o *ServiceResponse) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ServiceResponse) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ServiceResponse) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *ServiceResponse) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetKind

`func (o *ServiceResponse) GetKind() ServiceKindEnum`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *ServiceResponse) GetKindOk() (*ServiceKindEnum, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *ServiceResponse) SetKind(v ServiceKindEnum)`

SetKind sets Kind field to given value.


### GetName

`func (o *ServiceResponse) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ServiceResponse) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ServiceResponse) SetName(v string)`

SetName sets Name field to given value.


### GetProject

`func (o *ServiceResponse) GetProject() ReferenceObject`

GetProject returns the Project field if non-nil, zero value otherwise.

### GetProjectOk

`func (o *ServiceResponse) GetProjectOk() (*ReferenceObject, bool)`

GetProjectOk returns a tuple with the Project field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProject

`func (o *ServiceResponse) SetProject(v ReferenceObject)`

SetProject sets Project field to given value.


### GetClusterId

`func (o *ServiceResponse) GetClusterId() string`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *ServiceResponse) GetClusterIdOk() (*string, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *ServiceResponse) SetClusterId(v string)`

SetClusterId sets ClusterId field to given value.


### GetGitRepository

`func (o *ServiceResponse) GetGitRepository() ContainerGitRepositorySourceResponse`

GetGitRepository returns the GitRepository field if non-nil, zero value otherwise.

### GetGitRepositoryOk

`func (o *ServiceResponse) GetGitRepositoryOk() (*ContainerGitRepositorySourceResponse, bool)`

GetGitRepositoryOk returns a tuple with the GitRepository field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGitRepository

`func (o *ServiceResponse) SetGitRepository(v ContainerGitRepositorySourceResponse)`

SetGitRepository sets GitRepository field to given value.


### GetBuildSettings

`func (o *ServiceResponse) GetBuildSettings() BuildSettings`

GetBuildSettings returns the BuildSettings field if non-nil, zero value otherwise.

### GetBuildSettingsOk

`func (o *ServiceResponse) GetBuildSettingsOk() (*BuildSettings, bool)`

GetBuildSettingsOk returns a tuple with the BuildSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildSettings

`func (o *ServiceResponse) SetBuildSettings(v BuildSettings)`

SetBuildSettings sets BuildSettings field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


