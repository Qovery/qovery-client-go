# GitRepositoryFrameworkDetection

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | [**BuildSettingDetectionStatusEnum**](BuildSettingDetectionStatusEnum.md) |  | 
**Value** | Pointer to [**FrontendFrameworkEnum**](FrontendFrameworkEnum.md) | The UI framework detected. Set only when &#x60;status&#x60; is &#x60;DETECTED&#x60;. | [optional] 
**SourcePath** | Pointer to **string** | Path of the file that &#x60;status&#x60; is about, relative to the root of the repository, with no leading slash. Absent when no file was read, except for &#x60;FILE_NOT_FOUND&#x60;: it is then the last path looked up, the &#x60;package.json&#x60; in &#x60;root_path&#x60; after the fallback. | [optional] 

## Methods

### NewGitRepositoryFrameworkDetection

`func NewGitRepositoryFrameworkDetection(status BuildSettingDetectionStatusEnum, ) *GitRepositoryFrameworkDetection`

NewGitRepositoryFrameworkDetection instantiates a new GitRepositoryFrameworkDetection object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGitRepositoryFrameworkDetectionWithDefaults

`func NewGitRepositoryFrameworkDetectionWithDefaults() *GitRepositoryFrameworkDetection`

NewGitRepositoryFrameworkDetectionWithDefaults instantiates a new GitRepositoryFrameworkDetection object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStatus

`func (o *GitRepositoryFrameworkDetection) GetStatus() BuildSettingDetectionStatusEnum`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *GitRepositoryFrameworkDetection) GetStatusOk() (*BuildSettingDetectionStatusEnum, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *GitRepositoryFrameworkDetection) SetStatus(v BuildSettingDetectionStatusEnum)`

SetStatus sets Status field to given value.


### GetValue

`func (o *GitRepositoryFrameworkDetection) GetValue() FrontendFrameworkEnum`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *GitRepositoryFrameworkDetection) GetValueOk() (*FrontendFrameworkEnum, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *GitRepositoryFrameworkDetection) SetValue(v FrontendFrameworkEnum)`

SetValue sets Value field to given value.

### HasValue

`func (o *GitRepositoryFrameworkDetection) HasValue() bool`

HasValue returns a boolean if a field has been set.

### GetSourcePath

`func (o *GitRepositoryFrameworkDetection) GetSourcePath() string`

GetSourcePath returns the SourcePath field if non-nil, zero value otherwise.

### GetSourcePathOk

`func (o *GitRepositoryFrameworkDetection) GetSourcePathOk() (*string, bool)`

GetSourcePathOk returns a tuple with the SourcePath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePath

`func (o *GitRepositoryFrameworkDetection) SetSourcePath(v string)`

SetSourcePath sets SourcePath field to given value.

### HasSourcePath

`func (o *GitRepositoryFrameworkDetection) HasSourcePath() bool`

HasSourcePath returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


