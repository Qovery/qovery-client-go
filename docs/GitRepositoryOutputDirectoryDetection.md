# GitRepositoryOutputDirectoryDetection

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | [**BuildSettingDetectionStatusEnum**](BuildSettingDetectionStatusEnum.md) |  | 
**Value** | Pointer to **string** | Absolute path in the final image that holds the static files, taken from the Dockerfile. Set only when &#x60;status&#x60; is &#x60;DETECTED&#x60;. | [optional] 
**SourcePath** | Pointer to **string** | Path of the file that &#x60;status&#x60; is about, relative to the root of the repository, with no leading slash. Absent when no file was read, except for &#x60;FILE_NOT_FOUND&#x60;: it is then the last path looked up for the Dockerfile. | [optional] 

## Methods

### NewGitRepositoryOutputDirectoryDetection

`func NewGitRepositoryOutputDirectoryDetection(status BuildSettingDetectionStatusEnum, ) *GitRepositoryOutputDirectoryDetection`

NewGitRepositoryOutputDirectoryDetection instantiates a new GitRepositoryOutputDirectoryDetection object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGitRepositoryOutputDirectoryDetectionWithDefaults

`func NewGitRepositoryOutputDirectoryDetectionWithDefaults() *GitRepositoryOutputDirectoryDetection`

NewGitRepositoryOutputDirectoryDetectionWithDefaults instantiates a new GitRepositoryOutputDirectoryDetection object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStatus

`func (o *GitRepositoryOutputDirectoryDetection) GetStatus() BuildSettingDetectionStatusEnum`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *GitRepositoryOutputDirectoryDetection) GetStatusOk() (*BuildSettingDetectionStatusEnum, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *GitRepositoryOutputDirectoryDetection) SetStatus(v BuildSettingDetectionStatusEnum)`

SetStatus sets Status field to given value.


### GetValue

`func (o *GitRepositoryOutputDirectoryDetection) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *GitRepositoryOutputDirectoryDetection) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *GitRepositoryOutputDirectoryDetection) SetValue(v string)`

SetValue sets Value field to given value.

### HasValue

`func (o *GitRepositoryOutputDirectoryDetection) HasValue() bool`

HasValue returns a boolean if a field has been set.

### GetSourcePath

`func (o *GitRepositoryOutputDirectoryDetection) GetSourcePath() string`

GetSourcePath returns the SourcePath field if non-nil, zero value otherwise.

### GetSourcePathOk

`func (o *GitRepositoryOutputDirectoryDetection) GetSourcePathOk() (*string, bool)`

GetSourcePathOk returns a tuple with the SourcePath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePath

`func (o *GitRepositoryOutputDirectoryDetection) SetSourcePath(v string)`

SetSourcePath sets SourcePath field to given value.

### HasSourcePath

`func (o *GitRepositoryOutputDirectoryDetection) HasSourcePath() bool`

HasSourcePath returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


