# GitRepositoryBuildSettingsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Provider** | [**GitProviderEnum**](GitProviderEnum.md) |  | 
**Url** | **string** | The repository&#39;s https URL. | 
**GitTokenId** | Pointer to **NullableString** | Id of the organization&#39;s Git token that reads the repository. Null or omitted: the repository is read with the caller&#39;s own Git account, or as a public repository on github.com, gitlab.com or bitbucket.org. | [optional] 
**Branch** | **string** | Name of the branch to read. | 
**RootPath** | Pointer to **string** | The application&#39;s folder in the repository. The default is the root of the repository. | [optional] [default to "/"]
**DockerfilePath** | Pointer to **string** | Path of the Dockerfile, relative to &#x60;root_path&#x60;. | [optional] [default to "Dockerfile"]

## Methods

### NewGitRepositoryBuildSettingsRequest

`func NewGitRepositoryBuildSettingsRequest(provider GitProviderEnum, url string, branch string, ) *GitRepositoryBuildSettingsRequest`

NewGitRepositoryBuildSettingsRequest instantiates a new GitRepositoryBuildSettingsRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGitRepositoryBuildSettingsRequestWithDefaults

`func NewGitRepositoryBuildSettingsRequestWithDefaults() *GitRepositoryBuildSettingsRequest`

NewGitRepositoryBuildSettingsRequestWithDefaults instantiates a new GitRepositoryBuildSettingsRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProvider

`func (o *GitRepositoryBuildSettingsRequest) GetProvider() GitProviderEnum`

GetProvider returns the Provider field if non-nil, zero value otherwise.

### GetProviderOk

`func (o *GitRepositoryBuildSettingsRequest) GetProviderOk() (*GitProviderEnum, bool)`

GetProviderOk returns a tuple with the Provider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProvider

`func (o *GitRepositoryBuildSettingsRequest) SetProvider(v GitProviderEnum)`

SetProvider sets Provider field to given value.


### GetUrl

`func (o *GitRepositoryBuildSettingsRequest) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *GitRepositoryBuildSettingsRequest) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *GitRepositoryBuildSettingsRequest) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetGitTokenId

`func (o *GitRepositoryBuildSettingsRequest) GetGitTokenId() string`

GetGitTokenId returns the GitTokenId field if non-nil, zero value otherwise.

### GetGitTokenIdOk

`func (o *GitRepositoryBuildSettingsRequest) GetGitTokenIdOk() (*string, bool)`

GetGitTokenIdOk returns a tuple with the GitTokenId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGitTokenId

`func (o *GitRepositoryBuildSettingsRequest) SetGitTokenId(v string)`

SetGitTokenId sets GitTokenId field to given value.

### HasGitTokenId

`func (o *GitRepositoryBuildSettingsRequest) HasGitTokenId() bool`

HasGitTokenId returns a boolean if a field has been set.

### SetGitTokenIdNil

`func (o *GitRepositoryBuildSettingsRequest) SetGitTokenIdNil(b bool)`

 SetGitTokenIdNil sets the value for GitTokenId to be an explicit nil

### UnsetGitTokenId
`func (o *GitRepositoryBuildSettingsRequest) UnsetGitTokenId()`

UnsetGitTokenId ensures that no value is present for GitTokenId, not even an explicit nil
### GetBranch

`func (o *GitRepositoryBuildSettingsRequest) GetBranch() string`

GetBranch returns the Branch field if non-nil, zero value otherwise.

### GetBranchOk

`func (o *GitRepositoryBuildSettingsRequest) GetBranchOk() (*string, bool)`

GetBranchOk returns a tuple with the Branch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBranch

`func (o *GitRepositoryBuildSettingsRequest) SetBranch(v string)`

SetBranch sets Branch field to given value.


### GetRootPath

`func (o *GitRepositoryBuildSettingsRequest) GetRootPath() string`

GetRootPath returns the RootPath field if non-nil, zero value otherwise.

### GetRootPathOk

`func (o *GitRepositoryBuildSettingsRequest) GetRootPathOk() (*string, bool)`

GetRootPathOk returns a tuple with the RootPath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRootPath

`func (o *GitRepositoryBuildSettingsRequest) SetRootPath(v string)`

SetRootPath sets RootPath field to given value.

### HasRootPath

`func (o *GitRepositoryBuildSettingsRequest) HasRootPath() bool`

HasRootPath returns a boolean if a field has been set.

### GetDockerfilePath

`func (o *GitRepositoryBuildSettingsRequest) GetDockerfilePath() string`

GetDockerfilePath returns the DockerfilePath field if non-nil, zero value otherwise.

### GetDockerfilePathOk

`func (o *GitRepositoryBuildSettingsRequest) GetDockerfilePathOk() (*string, bool)`

GetDockerfilePathOk returns a tuple with the DockerfilePath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDockerfilePath

`func (o *GitRepositoryBuildSettingsRequest) SetDockerfilePath(v string)`

SetDockerfilePath sets DockerfilePath field to given value.

### HasDockerfilePath

`func (o *GitRepositoryBuildSettingsRequest) HasDockerfilePath() bool`

HasDockerfilePath returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


