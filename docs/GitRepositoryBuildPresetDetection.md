# GitRepositoryBuildPresetDetection

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | [**BuildSettingDetectionStatusEnum**](BuildSettingDetectionStatusEnum.md) |  | 
**Value** | Pointer to [**FrontendBuildPresetEnum**](FrontendBuildPresetEnum.md) | The build preset detected. Set only when &#x60;status&#x60; is &#x60;DETECTED&#x60;. | [optional] 
**SourcePath** | Pointer to **string** | Path of the file that &#x60;status&#x60; is about, relative to the root of the repository, with no leading slash. Absent when no file was read, except for &#x60;FILE_NOT_FOUND&#x60;: it is then the last path looked up, the &#x60;package.json&#x60; in &#x60;root_path&#x60; after the fallback. | [optional] 

## Methods

### NewGitRepositoryBuildPresetDetection

`func NewGitRepositoryBuildPresetDetection(status BuildSettingDetectionStatusEnum, ) *GitRepositoryBuildPresetDetection`

NewGitRepositoryBuildPresetDetection instantiates a new GitRepositoryBuildPresetDetection object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGitRepositoryBuildPresetDetectionWithDefaults

`func NewGitRepositoryBuildPresetDetectionWithDefaults() *GitRepositoryBuildPresetDetection`

NewGitRepositoryBuildPresetDetectionWithDefaults instantiates a new GitRepositoryBuildPresetDetection object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStatus

`func (o *GitRepositoryBuildPresetDetection) GetStatus() BuildSettingDetectionStatusEnum`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *GitRepositoryBuildPresetDetection) GetStatusOk() (*BuildSettingDetectionStatusEnum, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *GitRepositoryBuildPresetDetection) SetStatus(v BuildSettingDetectionStatusEnum)`

SetStatus sets Status field to given value.


### GetValue

`func (o *GitRepositoryBuildPresetDetection) GetValue() FrontendBuildPresetEnum`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *GitRepositoryBuildPresetDetection) GetValueOk() (*FrontendBuildPresetEnum, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *GitRepositoryBuildPresetDetection) SetValue(v FrontendBuildPresetEnum)`

SetValue sets Value field to given value.

### HasValue

`func (o *GitRepositoryBuildPresetDetection) HasValue() bool`

HasValue returns a boolean if a field has been set.

### GetSourcePath

`func (o *GitRepositoryBuildPresetDetection) GetSourcePath() string`

GetSourcePath returns the SourcePath field if non-nil, zero value otherwise.

### GetSourcePathOk

`func (o *GitRepositoryBuildPresetDetection) GetSourcePathOk() (*string, bool)`

GetSourcePathOk returns a tuple with the SourcePath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePath

`func (o *GitRepositoryBuildPresetDetection) SetSourcePath(v string)`

SetSourcePath sets SourcePath field to given value.

### HasSourcePath

`func (o *GitRepositoryBuildPresetDetection) HasSourcePath() bool`

HasSourcePath returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


