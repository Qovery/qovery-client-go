# GitRepositoryBuildSettingsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Outcome** | [**GitRepositoryBuildSettingsOutcomeEnum**](GitRepositoryBuildSettingsOutcomeEnum.md) |  | 
**BuildPreset** | Pointer to [**GitRepositoryBuildPresetDetection**](GitRepositoryBuildPresetDetection.md) | The build tool or meta-framework that builds the application, such as Vite or Next.js. Present only when &#x60;outcome&#x60; is &#x60;ANALYZED&#x60;. | [optional] 
**Framework** | Pointer to [**GitRepositoryFrameworkDetection**](GitRepositoryFrameworkDetection.md) | The UI framework the application is written with, such as React or Vue. It is read from the same &#x60;package.json&#x60; as &#x60;build_preset&#x60;: both have the same &#x60;source_path&#x60;, and the same &#x60;status&#x60; unless one is &#x60;DETECTED&#x60; and the other &#x60;NOT_RECOGNIZED&#x60;. Present only when &#x60;outcome&#x60; is &#x60;ANALYZED&#x60;. | [optional] 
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


### GetBuildPreset

`func (o *GitRepositoryBuildSettingsResponse) GetBuildPreset() GitRepositoryBuildPresetDetection`

GetBuildPreset returns the BuildPreset field if non-nil, zero value otherwise.

### GetBuildPresetOk

`func (o *GitRepositoryBuildSettingsResponse) GetBuildPresetOk() (*GitRepositoryBuildPresetDetection, bool)`

GetBuildPresetOk returns a tuple with the BuildPreset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildPreset

`func (o *GitRepositoryBuildSettingsResponse) SetBuildPreset(v GitRepositoryBuildPresetDetection)`

SetBuildPreset sets BuildPreset field to given value.

### HasBuildPreset

`func (o *GitRepositoryBuildSettingsResponse) HasBuildPreset() bool`

HasBuildPreset returns a boolean if a field has been set.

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


