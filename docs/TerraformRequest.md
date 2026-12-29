# TerraformRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] [default to ""]
**AutoDeployConfig** | Pointer to [**TerraformAutoDeployConfig**](TerraformAutoDeployConfig.md) |  | [optional] 
**AutoDeploy** | Pointer to **bool** | Legacy alternative to auto_deploy_config. | [optional] 
**AutoPreview** | Pointer to **NullableBool** |  | [optional] 
**TerraformFilesSource** | [**TerraformRequestTerraformFilesSource**](TerraformRequestTerraformFilesSource.md) |  | 
**TerraformVariablesSource** | [**TerraformVariablesSourceRequest**](TerraformVariablesSourceRequest.md) |  | 
**Backend** | Pointer to [**TerraformBackend**](TerraformBackend.md) |  | [optional] 
**Engine** | Pointer to [**TerraformEngineEnum**](TerraformEngineEnum.md) |  | [optional] 
**ProviderVersion** | [**TerraformProviderVersion**](TerraformProviderVersion.md) |  | 
**TimeoutSec** | Pointer to **int32** |  | [optional] 
**IconUri** | Pointer to **string** |  | [optional] 
**JobResources** | [**TerraformRequestJobResources**](TerraformRequestJobResources.md) |  | 
**NodePool** | Pointer to **NullableString** | Karpenter node pool the service runs on. &#x60;null&#x60; means automatic: Qovery picks the pool. - On create, leaving it out means automatic. On update, leaving it out keeps the current value, and &#x60;null&#x60; sets it back to automatic. - The value must be a pool listed by &#x60;GET /organization/{organizationId}/cluster/{clusterId}/nodePools&#x60; for the service&#39;s cluster, written exactly as listed; another value returns 400. It is checked on create, and on an update that changes &#x60;node_pool&#x60; or &#x60;job_resources.gpu&#x60;. Only EKS clusters with Karpenter have pools. - The &#x60;gpu&#x60; pool is only for a service that requests a GPU (&#x60;job_resources.gpu&#x60; above 0), and such a service can only use the &#x60;gpu&#x60; pool or &#x60;null&#x60;. - It is the &#x60;karpenter.sh/nodepool&#x60; entry of the advanced setting &#x60;deployment.affinity.node.required&#x60;: setting one changes the other.  | [optional] 
**UseClusterCredentials** | Pointer to **bool** |  | [optional] 
**ActionExtraArguments** | Pointer to **map[string][]string** | The key represent the action command name i.e: \&quot;plan\&quot; The value represent the extra arguments to pass to this command  i.e: {\&quot;apply\&quot;, [\&quot;-lock&#x3D;false\&quot;]} is going to prepend &#x60;-lock&#x3D;false&#x60; to terraform apply commands | [optional] 
**DockerfileFragment** | Pointer to [**NullableTerraformRequestDockerfileFragment**](TerraformRequestDockerfileFragment.md) |  | [optional] 
**BlueprintId** | Pointer to **NullableString** | The blueprint ID the service has been created from  | [optional] 
**BuildSettings** | Pointer to [**BuildSettings**](BuildSettings.md) |  | [optional] 

## Methods

### NewTerraformRequest

`func NewTerraformRequest(name string, terraformFilesSource TerraformRequestTerraformFilesSource, terraformVariablesSource TerraformVariablesSourceRequest, providerVersion TerraformProviderVersion, jobResources TerraformRequestJobResources, ) *TerraformRequest`

NewTerraformRequest instantiates a new TerraformRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTerraformRequestWithDefaults

`func NewTerraformRequestWithDefaults() *TerraformRequest`

NewTerraformRequestWithDefaults instantiates a new TerraformRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *TerraformRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *TerraformRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *TerraformRequest) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *TerraformRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *TerraformRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *TerraformRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *TerraformRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetAutoDeployConfig

`func (o *TerraformRequest) GetAutoDeployConfig() TerraformAutoDeployConfig`

GetAutoDeployConfig returns the AutoDeployConfig field if non-nil, zero value otherwise.

### GetAutoDeployConfigOk

`func (o *TerraformRequest) GetAutoDeployConfigOk() (*TerraformAutoDeployConfig, bool)`

GetAutoDeployConfigOk returns a tuple with the AutoDeployConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoDeployConfig

`func (o *TerraformRequest) SetAutoDeployConfig(v TerraformAutoDeployConfig)`

SetAutoDeployConfig sets AutoDeployConfig field to given value.

### HasAutoDeployConfig

`func (o *TerraformRequest) HasAutoDeployConfig() bool`

HasAutoDeployConfig returns a boolean if a field has been set.

### GetAutoDeploy

`func (o *TerraformRequest) GetAutoDeploy() bool`

GetAutoDeploy returns the AutoDeploy field if non-nil, zero value otherwise.

### GetAutoDeployOk

`func (o *TerraformRequest) GetAutoDeployOk() (*bool, bool)`

GetAutoDeployOk returns a tuple with the AutoDeploy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoDeploy

`func (o *TerraformRequest) SetAutoDeploy(v bool)`

SetAutoDeploy sets AutoDeploy field to given value.

### HasAutoDeploy

`func (o *TerraformRequest) HasAutoDeploy() bool`

HasAutoDeploy returns a boolean if a field has been set.

### GetAutoPreview

`func (o *TerraformRequest) GetAutoPreview() bool`

GetAutoPreview returns the AutoPreview field if non-nil, zero value otherwise.

### GetAutoPreviewOk

`func (o *TerraformRequest) GetAutoPreviewOk() (*bool, bool)`

GetAutoPreviewOk returns a tuple with the AutoPreview field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoPreview

`func (o *TerraformRequest) SetAutoPreview(v bool)`

SetAutoPreview sets AutoPreview field to given value.

### HasAutoPreview

`func (o *TerraformRequest) HasAutoPreview() bool`

HasAutoPreview returns a boolean if a field has been set.

### SetAutoPreviewNil

`func (o *TerraformRequest) SetAutoPreviewNil(b bool)`

 SetAutoPreviewNil sets the value for AutoPreview to be an explicit nil

### UnsetAutoPreview
`func (o *TerraformRequest) UnsetAutoPreview()`

UnsetAutoPreview ensures that no value is present for AutoPreview, not even an explicit nil
### GetTerraformFilesSource

`func (o *TerraformRequest) GetTerraformFilesSource() TerraformRequestTerraformFilesSource`

GetTerraformFilesSource returns the TerraformFilesSource field if non-nil, zero value otherwise.

### GetTerraformFilesSourceOk

`func (o *TerraformRequest) GetTerraformFilesSourceOk() (*TerraformRequestTerraformFilesSource, bool)`

GetTerraformFilesSourceOk returns a tuple with the TerraformFilesSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTerraformFilesSource

`func (o *TerraformRequest) SetTerraformFilesSource(v TerraformRequestTerraformFilesSource)`

SetTerraformFilesSource sets TerraformFilesSource field to given value.


### GetTerraformVariablesSource

`func (o *TerraformRequest) GetTerraformVariablesSource() TerraformVariablesSourceRequest`

GetTerraformVariablesSource returns the TerraformVariablesSource field if non-nil, zero value otherwise.

### GetTerraformVariablesSourceOk

`func (o *TerraformRequest) GetTerraformVariablesSourceOk() (*TerraformVariablesSourceRequest, bool)`

GetTerraformVariablesSourceOk returns a tuple with the TerraformVariablesSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTerraformVariablesSource

`func (o *TerraformRequest) SetTerraformVariablesSource(v TerraformVariablesSourceRequest)`

SetTerraformVariablesSource sets TerraformVariablesSource field to given value.


### GetBackend

`func (o *TerraformRequest) GetBackend() TerraformBackend`

GetBackend returns the Backend field if non-nil, zero value otherwise.

### GetBackendOk

`func (o *TerraformRequest) GetBackendOk() (*TerraformBackend, bool)`

GetBackendOk returns a tuple with the Backend field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackend

`func (o *TerraformRequest) SetBackend(v TerraformBackend)`

SetBackend sets Backend field to given value.

### HasBackend

`func (o *TerraformRequest) HasBackend() bool`

HasBackend returns a boolean if a field has been set.

### GetEngine

`func (o *TerraformRequest) GetEngine() TerraformEngineEnum`

GetEngine returns the Engine field if non-nil, zero value otherwise.

### GetEngineOk

`func (o *TerraformRequest) GetEngineOk() (*TerraformEngineEnum, bool)`

GetEngineOk returns a tuple with the Engine field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEngine

`func (o *TerraformRequest) SetEngine(v TerraformEngineEnum)`

SetEngine sets Engine field to given value.

### HasEngine

`func (o *TerraformRequest) HasEngine() bool`

HasEngine returns a boolean if a field has been set.

### GetProviderVersion

`func (o *TerraformRequest) GetProviderVersion() TerraformProviderVersion`

GetProviderVersion returns the ProviderVersion field if non-nil, zero value otherwise.

### GetProviderVersionOk

`func (o *TerraformRequest) GetProviderVersionOk() (*TerraformProviderVersion, bool)`

GetProviderVersionOk returns a tuple with the ProviderVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProviderVersion

`func (o *TerraformRequest) SetProviderVersion(v TerraformProviderVersion)`

SetProviderVersion sets ProviderVersion field to given value.


### GetTimeoutSec

`func (o *TerraformRequest) GetTimeoutSec() int32`

GetTimeoutSec returns the TimeoutSec field if non-nil, zero value otherwise.

### GetTimeoutSecOk

`func (o *TerraformRequest) GetTimeoutSecOk() (*int32, bool)`

GetTimeoutSecOk returns a tuple with the TimeoutSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeoutSec

`func (o *TerraformRequest) SetTimeoutSec(v int32)`

SetTimeoutSec sets TimeoutSec field to given value.

### HasTimeoutSec

`func (o *TerraformRequest) HasTimeoutSec() bool`

HasTimeoutSec returns a boolean if a field has been set.

### GetIconUri

`func (o *TerraformRequest) GetIconUri() string`

GetIconUri returns the IconUri field if non-nil, zero value otherwise.

### GetIconUriOk

`func (o *TerraformRequest) GetIconUriOk() (*string, bool)`

GetIconUriOk returns a tuple with the IconUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIconUri

`func (o *TerraformRequest) SetIconUri(v string)`

SetIconUri sets IconUri field to given value.

### HasIconUri

`func (o *TerraformRequest) HasIconUri() bool`

HasIconUri returns a boolean if a field has been set.

### GetJobResources

`func (o *TerraformRequest) GetJobResources() TerraformRequestJobResources`

GetJobResources returns the JobResources field if non-nil, zero value otherwise.

### GetJobResourcesOk

`func (o *TerraformRequest) GetJobResourcesOk() (*TerraformRequestJobResources, bool)`

GetJobResourcesOk returns a tuple with the JobResources field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJobResources

`func (o *TerraformRequest) SetJobResources(v TerraformRequestJobResources)`

SetJobResources sets JobResources field to given value.


### GetNodePool

`func (o *TerraformRequest) GetNodePool() string`

GetNodePool returns the NodePool field if non-nil, zero value otherwise.

### GetNodePoolOk

`func (o *TerraformRequest) GetNodePoolOk() (*string, bool)`

GetNodePoolOk returns a tuple with the NodePool field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNodePool

`func (o *TerraformRequest) SetNodePool(v string)`

SetNodePool sets NodePool field to given value.

### HasNodePool

`func (o *TerraformRequest) HasNodePool() bool`

HasNodePool returns a boolean if a field has been set.

### SetNodePoolNil

`func (o *TerraformRequest) SetNodePoolNil(b bool)`

 SetNodePoolNil sets the value for NodePool to be an explicit nil

### UnsetNodePool
`func (o *TerraformRequest) UnsetNodePool()`

UnsetNodePool ensures that no value is present for NodePool, not even an explicit nil
### GetUseClusterCredentials

`func (o *TerraformRequest) GetUseClusterCredentials() bool`

GetUseClusterCredentials returns the UseClusterCredentials field if non-nil, zero value otherwise.

### GetUseClusterCredentialsOk

`func (o *TerraformRequest) GetUseClusterCredentialsOk() (*bool, bool)`

GetUseClusterCredentialsOk returns a tuple with the UseClusterCredentials field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseClusterCredentials

`func (o *TerraformRequest) SetUseClusterCredentials(v bool)`

SetUseClusterCredentials sets UseClusterCredentials field to given value.

### HasUseClusterCredentials

`func (o *TerraformRequest) HasUseClusterCredentials() bool`

HasUseClusterCredentials returns a boolean if a field has been set.

### GetActionExtraArguments

`func (o *TerraformRequest) GetActionExtraArguments() map[string][]string`

GetActionExtraArguments returns the ActionExtraArguments field if non-nil, zero value otherwise.

### GetActionExtraArgumentsOk

`func (o *TerraformRequest) GetActionExtraArgumentsOk() (*map[string][]string, bool)`

GetActionExtraArgumentsOk returns a tuple with the ActionExtraArguments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActionExtraArguments

`func (o *TerraformRequest) SetActionExtraArguments(v map[string][]string)`

SetActionExtraArguments sets ActionExtraArguments field to given value.

### HasActionExtraArguments

`func (o *TerraformRequest) HasActionExtraArguments() bool`

HasActionExtraArguments returns a boolean if a field has been set.

### GetDockerfileFragment

`func (o *TerraformRequest) GetDockerfileFragment() TerraformRequestDockerfileFragment`

GetDockerfileFragment returns the DockerfileFragment field if non-nil, zero value otherwise.

### GetDockerfileFragmentOk

`func (o *TerraformRequest) GetDockerfileFragmentOk() (*TerraformRequestDockerfileFragment, bool)`

GetDockerfileFragmentOk returns a tuple with the DockerfileFragment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDockerfileFragment

`func (o *TerraformRequest) SetDockerfileFragment(v TerraformRequestDockerfileFragment)`

SetDockerfileFragment sets DockerfileFragment field to given value.

### HasDockerfileFragment

`func (o *TerraformRequest) HasDockerfileFragment() bool`

HasDockerfileFragment returns a boolean if a field has been set.

### SetDockerfileFragmentNil

`func (o *TerraformRequest) SetDockerfileFragmentNil(b bool)`

 SetDockerfileFragmentNil sets the value for DockerfileFragment to be an explicit nil

### UnsetDockerfileFragment
`func (o *TerraformRequest) UnsetDockerfileFragment()`

UnsetDockerfileFragment ensures that no value is present for DockerfileFragment, not even an explicit nil
### GetBlueprintId

`func (o *TerraformRequest) GetBlueprintId() string`

GetBlueprintId returns the BlueprintId field if non-nil, zero value otherwise.

### GetBlueprintIdOk

`func (o *TerraformRequest) GetBlueprintIdOk() (*string, bool)`

GetBlueprintIdOk returns a tuple with the BlueprintId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBlueprintId

`func (o *TerraformRequest) SetBlueprintId(v string)`

SetBlueprintId sets BlueprintId field to given value.

### HasBlueprintId

`func (o *TerraformRequest) HasBlueprintId() bool`

HasBlueprintId returns a boolean if a field has been set.

### SetBlueprintIdNil

`func (o *TerraformRequest) SetBlueprintIdNil(b bool)`

 SetBlueprintIdNil sets the value for BlueprintId to be an explicit nil

### UnsetBlueprintId
`func (o *TerraformRequest) UnsetBlueprintId()`

UnsetBlueprintId ensures that no value is present for BlueprintId, not even an explicit nil
### GetBuildSettings

`func (o *TerraformRequest) GetBuildSettings() BuildSettings`

GetBuildSettings returns the BuildSettings field if non-nil, zero value otherwise.

### GetBuildSettingsOk

`func (o *TerraformRequest) GetBuildSettingsOk() (*BuildSettings, bool)`

GetBuildSettingsOk returns a tuple with the BuildSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildSettings

`func (o *TerraformRequest) SetBuildSettings(v BuildSettings)`

SetBuildSettings sets BuildSettings field to given value.

### HasBuildSettings

`func (o *TerraformRequest) HasBuildSettings() bool`

HasBuildSettings returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


