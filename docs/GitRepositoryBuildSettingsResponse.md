# GitRepositoryBuildSettingsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Outcome** | [**GitRepositoryBuildSettingsOutcomeEnum**](GitRepositoryBuildSettingsOutcomeEnum.md) |  | 
**Framework** | Pointer to [**GitRepositoryFrameworkDetection**](GitRepositoryFrameworkDetection.md) | The frontend framework. Present only when &#x60;outcome&#x60; is &#x60;ANALYZED&#x60;. | [optional] 
**OutputDirectory** | Pointer to [**GitRepositoryOutputDirectoryDetection**](GitRepositoryOutputDirectoryDetection.md) | The folder of the static files. Present only when &#x60;outcome&#x60; is &#x60;ANALYZED&#x60;. | [optional] 

## Methods

### NewGitRepositoryBuildSettingsResponse

`func NewGitRepositoryBuildSettingsResponse(outcome GitRepositoryBuildSettingsOutcomeEnum, ) *GitRepositoryBuildSettingsResponse`

NewGitRepositoryBuildSettingsResponse instantiates a new GitRepositoryBuildSettingsResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGitRepositoryBuildSettingsResponseWithDefaults

`func NewGitRepositoryBuildSettingsResponseWithDefaults() *GitRepositoryBuildSettingsResponse`

NewGitRepositoryBuildSettingsResponseWithDefaults instantiates a new GitRepositoryBuildSettingsResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOutcome

`func (o *GitRepositoryBuildSettingsResponse) GetOutcome() GitRepositoryBuildSettingsOutcomeEnum`

GetOutcome returns the Outcome field if non-nil, zero value otherwise.

### GetOutcomeOk

`func (o *GitRepositoryBuildSettingsResponse) GetOutcomeOk() (*GitRepositoryBuildSettingsOutcomeEnum, bool)`

GetOutcomeOk returns a tuple with the Outcome field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutcome

`func (o *GitRepositoryBuildSettingsResponse) SetOutcome(v GitRepositoryBuildSettingsOutcomeEnum)`

SetOutcome sets Outcome field to given value.


### GetFramework

`func (o *GitRepositoryBuildSettingsResponse) GetFramework() GitRepositoryFrameworkDetection`

GetFramework returns the Framework field if non-nil, zero value otherwise.

### GetFrameworkOk

`func (o *GitRepositoryBuildSettingsResponse) GetFrameworkOk() (*GitRepositoryFrameworkDetection, bool)`

GetFrameworkOk returns a tuple with the Framework field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFramework

`func (o *GitRepositoryBuildSettingsResponse) SetFramework(v GitRepositoryFrameworkDetection)`

SetFramework sets Framework field to given value.

### HasFramework

`func (o *GitRepositoryBuildSettingsResponse) HasFramework() bool`

HasFramework returns a boolean if a field has been set.

### GetOutputDirectory

`func (o *GitRepositoryBuildSettingsResponse) GetOutputDirectory() GitRepositoryOutputDirectoryDetection`

GetOutputDirectory returns the OutputDirectory field if non-nil, zero value otherwise.

### GetOutputDirectoryOk

`func (o *GitRepositoryBuildSettingsResponse) GetOutputDirectoryOk() (*GitRepositoryOutputDirectoryDetection, bool)`

GetOutputDirectoryOk returns a tuple with the OutputDirectory field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutputDirectory

`func (o *GitRepositoryBuildSettingsResponse) SetOutputDirectory(v GitRepositoryOutputDirectoryDetection)`

SetOutputDirectory sets OutputDirectory field to given value.

### HasOutputDirectory

`func (o *GitRepositoryBuildSettingsResponse) HasOutputDirectory() bool`

HasOutputDirectory returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


