# ContainerRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Storage** | Pointer to [**[]ServiceStorageRequestStorageInner**](ServiceStorageRequestStorageInner.md) |  | [optional] 
**Ports** | Pointer to [**[]ServicePortRequestPortsInner**](ServicePortRequestPortsInner.md) |  | [optional] 
**Name** | **string** | name is case insensitive | 
**Description** | Pointer to **string** | give a description to this container | [optional] 
**RegistryId** | Pointer to **string** | id of the linked registry. Required on create unless &#x60;source&#x60; is sent. See &#x60;source&#x60; for the rules on update.  | [optional] 
**ImageName** | Pointer to **string** | The image name pattern differs according to chosen container registry provider:   * &#x60;ECR&#x60;: &#x60;repository&#x60; * &#x60;SCALEWAY_CR&#x60;: &#x60;namespace/image&#x60; * &#x60;DOCKER_HUB&#x60;: &#x60;image&#x60; or &#x60;repository/image&#x60; * &#x60;PUBLIC_ECR&#x60;: &#x60;registry_alias/repository&#x60;  Required on create unless &#x60;source&#x60; is sent. See &#x60;source&#x60; for the rules on update.  | [optional] 
**Tag** | Pointer to **string** | tag of the image container. Required on create unless &#x60;source&#x60; is sent. See &#x60;source&#x60; for the rules on update.  | [optional] 
**Source** | Pointer to [**ContainerSourceRequest**](ContainerSourceRequest.md) |  | [optional] 
**Arguments** | Pointer to **[]string** |  | [optional] 
**Entrypoint** | Pointer to **string** | optional entrypoint when launching container | [optional] 
**Cpu** | Pointer to **int32** | unit is millicores (m). 1000m &#x3D; 1 cpu | [optional] [default to 500]
**Memory** | Pointer to **int32** | unit is MB. 1024 MB &#x3D; 1GB | [optional] [default to 512]
**Gpu** | Pointer to **int32** |  | [optional] [default to 0]
**EphemeralStorageInGib** | Pointer to **int32** | Ephemeral storage of the service in GiB. When omitted, the platform default is used. | [optional] 
**CpuArchitecture** | Pointer to [**NullableCpuArchitectureEnum**](CpuArchitectureEnum.md) | CPU architecture to run this service on. If null, the cluster default architecture is used. | [optional] 
**NodePool** | Pointer to **NullableString** | Karpenter node pool the service runs on. &#x60;null&#x60; means automatic: Qovery picks the pool. - On create, leaving it out means automatic. On update, leaving it out keeps the current value, and &#x60;null&#x60; sets it back to automatic. - The value must be a pool listed by &#x60;GET /organization/{organizationId}/cluster/{clusterId}/nodePools&#x60; for the service&#39;s cluster, written exactly as listed; another value returns 400. It is checked on create, and on an update that changes &#x60;node_pool&#x60; or &#x60;gpu&#x60;. Only EKS clusters with Karpenter have pools. - The &#x60;gpu&#x60; pool is only for a service that requests a GPU (&#x60;gpu&#x60; above 0), and such a service can only use the &#x60;gpu&#x60; pool or &#x60;null&#x60;. - It is the &#x60;karpenter.sh/nodepool&#x60; entry of the advanced setting &#x60;deployment.affinity.node.required&#x60;: setting one changes the other.  | [optional] 
**MinRunningInstances** | Pointer to **int32** | Minimum number of instances running. This resource auto-scale based on the CPU and Memory consumption. Note: 0 means that there is no container running.  | [optional] [default to 1]
**MaxRunningInstances** | Pointer to **int32** | Maximum number of instances running. This resource auto-scale based on the CPU and Memory consumption. Note: -1 means that there is no limit.  | [optional] [default to 1]
**Healthchecks** | [**Healthcheck**](Healthcheck.md) |  | 
**AutoPreview** | Pointer to **bool** | Indicates if the &#39;environment preview option&#39; is enabled for this container.   If enabled, a preview environment will be automatically cloned when &#x60;/preview&#x60; endpoint is called.   If not specified, it takes the value of the &#x60;auto_preview&#x60; property from the associated environment.  On a container with a Git repository source, &#x60;true&#x60; makes a pull request start a preview environment that builds the pull request&#39;s code, pull requests from forks included, and runs it with the environment&#39;s variables and secrets. When not specified: false on a create from, or a switch to, &#x60;git_repository&#x60;; the stored value on an update that keeps &#x60;git_repository&#x60;; false on a switch from &#x60;git_repository&#x60; to an image.  | [optional] 
**AutoDeploy** | Pointer to **NullableBool** | Specify if the container will be automatically updated after receiving a new image tag.  The new image tag shall be communicated via the \&quot;Auto Deploy container\&quot; endpoint https://api-doc.qovery.com/#tag/Containers/operation/autoDeployContainerEnvironments  On a container with a Git repository source, &#x60;true&#x60; makes a push to the source branch deploy the container: anyone who can push to that branch can deploy it. On a preview&#39;s copy of the container, &#x60;true&#x60; makes later pushes to the pull request redeploy it, as for applications. When not specified: false on a create from, or a switch to, &#x60;git_repository&#x60;; the stored value on an update that keeps &#x60;git_repository&#x60;.  | [optional] 
**AnnotationsGroups** | Pointer to [**[]ServiceAnnotationRequest**](ServiceAnnotationRequest.md) |  | [optional] 
**LabelsGroups** | Pointer to [**[]ServiceLabelRequest**](ServiceLabelRequest.md) |  | [optional] 
**IconUri** | Pointer to **string** | Icon URI representing the container. | [optional] 
**Autoscaling** | Pointer to [**AutoscalingPolicyRequest**](AutoscalingPolicyRequest.md) |  | [optional] 
**BuildSettings** | Pointer to [**BuildSettings**](BuildSettings.md) | Build settings of a container with a Git repository source (&#x60;source.git_repository&#x60;). They apply only to the build of its image. - When sent, it replaces all stored values: omitted properties take their defaults, they are not merged. - On update, when not sent, the stored values are kept. - On a create from, or a switch to, &#x60;git_repository&#x60; without it, the defaults of a new application are used. - Sending it when the container is created with, keeps, or switches to, an image or a &#x60;build&#x60; source returns 400.  | [optional] 

## Methods

### NewContainerRequest

`func NewContainerRequest(name string, healthchecks Healthcheck, ) *ContainerRequest`

NewContainerRequest instantiates a new ContainerRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewContainerRequestWithDefaults

`func NewContainerRequestWithDefaults() *ContainerRequest`

NewContainerRequestWithDefaults instantiates a new ContainerRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStorage

`func (o *ContainerRequest) GetStorage() []ServiceStorageRequestStorageInner`

GetStorage returns the Storage field if non-nil, zero value otherwise.

### GetStorageOk

`func (o *ContainerRequest) GetStorageOk() (*[]ServiceStorageRequestStorageInner, bool)`

GetStorageOk returns a tuple with the Storage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStorage

`func (o *ContainerRequest) SetStorage(v []ServiceStorageRequestStorageInner)`

SetStorage sets Storage field to given value.

### HasStorage

`func (o *ContainerRequest) HasStorage() bool`

HasStorage returns a boolean if a field has been set.

### GetPorts

`func (o *ContainerRequest) GetPorts() []ServicePortRequestPortsInner`

GetPorts returns the Ports field if non-nil, zero value otherwise.

### GetPortsOk

`func (o *ContainerRequest) GetPortsOk() (*[]ServicePortRequestPortsInner, bool)`

GetPortsOk returns a tuple with the Ports field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPorts

`func (o *ContainerRequest) SetPorts(v []ServicePortRequestPortsInner)`

SetPorts sets Ports field to given value.

### HasPorts

`func (o *ContainerRequest) HasPorts() bool`

HasPorts returns a boolean if a field has been set.

### GetName

`func (o *ContainerRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ContainerRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ContainerRequest) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *ContainerRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ContainerRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ContainerRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *ContainerRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetRegistryId

`func (o *ContainerRequest) GetRegistryId() string`

GetRegistryId returns the RegistryId field if non-nil, zero value otherwise.

### GetRegistryIdOk

`func (o *ContainerRequest) GetRegistryIdOk() (*string, bool)`

GetRegistryIdOk returns a tuple with the RegistryId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegistryId

`func (o *ContainerRequest) SetRegistryId(v string)`

SetRegistryId sets RegistryId field to given value.

### HasRegistryId

`func (o *ContainerRequest) HasRegistryId() bool`

HasRegistryId returns a boolean if a field has been set.

### GetImageName

`func (o *ContainerRequest) GetImageName() string`

GetImageName returns the ImageName field if non-nil, zero value otherwise.

### GetImageNameOk

`func (o *ContainerRequest) GetImageNameOk() (*string, bool)`

GetImageNameOk returns a tuple with the ImageName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImageName

`func (o *ContainerRequest) SetImageName(v string)`

SetImageName sets ImageName field to given value.

### HasImageName

`func (o *ContainerRequest) HasImageName() bool`

HasImageName returns a boolean if a field has been set.

### GetTag

`func (o *ContainerRequest) GetTag() string`

GetTag returns the Tag field if non-nil, zero value otherwise.

### GetTagOk

`func (o *ContainerRequest) GetTagOk() (*string, bool)`

GetTagOk returns a tuple with the Tag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTag

`func (o *ContainerRequest) SetTag(v string)`

SetTag sets Tag field to given value.

### HasTag

`func (o *ContainerRequest) HasTag() bool`

HasTag returns a boolean if a field has been set.

### GetSource

`func (o *ContainerRequest) GetSource() ContainerSourceRequest`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *ContainerRequest) GetSourceOk() (*ContainerSourceRequest, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *ContainerRequest) SetSource(v ContainerSourceRequest)`

SetSource sets Source field to given value.

### HasSource

`func (o *ContainerRequest) HasSource() bool`

HasSource returns a boolean if a field has been set.

### GetArguments

`func (o *ContainerRequest) GetArguments() []string`

GetArguments returns the Arguments field if non-nil, zero value otherwise.

### GetArgumentsOk

`func (o *ContainerRequest) GetArgumentsOk() (*[]string, bool)`

GetArgumentsOk returns a tuple with the Arguments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArguments

`func (o *ContainerRequest) SetArguments(v []string)`

SetArguments sets Arguments field to given value.

### HasArguments

`func (o *ContainerRequest) HasArguments() bool`

HasArguments returns a boolean if a field has been set.

### GetEntrypoint

`func (o *ContainerRequest) GetEntrypoint() string`

GetEntrypoint returns the Entrypoint field if non-nil, zero value otherwise.

### GetEntrypointOk

`func (o *ContainerRequest) GetEntrypointOk() (*string, bool)`

GetEntrypointOk returns a tuple with the Entrypoint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntrypoint

`func (o *ContainerRequest) SetEntrypoint(v string)`

SetEntrypoint sets Entrypoint field to given value.

### HasEntrypoint

`func (o *ContainerRequest) HasEntrypoint() bool`

HasEntrypoint returns a boolean if a field has been set.

### GetCpu

`func (o *ContainerRequest) GetCpu() int32`

GetCpu returns the Cpu field if non-nil, zero value otherwise.

### GetCpuOk

`func (o *ContainerRequest) GetCpuOk() (*int32, bool)`

GetCpuOk returns a tuple with the Cpu field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCpu

`func (o *ContainerRequest) SetCpu(v int32)`

SetCpu sets Cpu field to given value.

### HasCpu

`func (o *ContainerRequest) HasCpu() bool`

HasCpu returns a boolean if a field has been set.

### GetMemory

`func (o *ContainerRequest) GetMemory() int32`

GetMemory returns the Memory field if non-nil, zero value otherwise.

### GetMemoryOk

`func (o *ContainerRequest) GetMemoryOk() (*int32, bool)`

GetMemoryOk returns a tuple with the Memory field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemory

`func (o *ContainerRequest) SetMemory(v int32)`

SetMemory sets Memory field to given value.

### HasMemory

`func (o *ContainerRequest) HasMemory() bool`

HasMemory returns a boolean if a field has been set.

### GetGpu

`func (o *ContainerRequest) GetGpu() int32`

GetGpu returns the Gpu field if non-nil, zero value otherwise.

### GetGpuOk

`func (o *ContainerRequest) GetGpuOk() (*int32, bool)`

GetGpuOk returns a tuple with the Gpu field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGpu

`func (o *ContainerRequest) SetGpu(v int32)`

SetGpu sets Gpu field to given value.

### HasGpu

`func (o *ContainerRequest) HasGpu() bool`

HasGpu returns a boolean if a field has been set.

### GetEphemeralStorageInGib

`func (o *ContainerRequest) GetEphemeralStorageInGib() int32`

GetEphemeralStorageInGib returns the EphemeralStorageInGib field if non-nil, zero value otherwise.

### GetEphemeralStorageInGibOk

`func (o *ContainerRequest) GetEphemeralStorageInGibOk() (*int32, bool)`

GetEphemeralStorageInGibOk returns a tuple with the EphemeralStorageInGib field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEphemeralStorageInGib

`func (o *ContainerRequest) SetEphemeralStorageInGib(v int32)`

SetEphemeralStorageInGib sets EphemeralStorageInGib field to given value.

### HasEphemeralStorageInGib

`func (o *ContainerRequest) HasEphemeralStorageInGib() bool`

HasEphemeralStorageInGib returns a boolean if a field has been set.

### GetCpuArchitecture

`func (o *ContainerRequest) GetCpuArchitecture() CpuArchitectureEnum`

GetCpuArchitecture returns the CpuArchitecture field if non-nil, zero value otherwise.

### GetCpuArchitectureOk

`func (o *ContainerRequest) GetCpuArchitectureOk() (*CpuArchitectureEnum, bool)`

GetCpuArchitectureOk returns a tuple with the CpuArchitecture field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCpuArchitecture

`func (o *ContainerRequest) SetCpuArchitecture(v CpuArchitectureEnum)`

SetCpuArchitecture sets CpuArchitecture field to given value.

### HasCpuArchitecture

`func (o *ContainerRequest) HasCpuArchitecture() bool`

HasCpuArchitecture returns a boolean if a field has been set.

### SetCpuArchitectureNil

`func (o *ContainerRequest) SetCpuArchitectureNil(b bool)`

 SetCpuArchitectureNil sets the value for CpuArchitecture to be an explicit nil

### UnsetCpuArchitecture
`func (o *ContainerRequest) UnsetCpuArchitecture()`

UnsetCpuArchitecture ensures that no value is present for CpuArchitecture, not even an explicit nil
### GetNodePool

`func (o *ContainerRequest) GetNodePool() string`

GetNodePool returns the NodePool field if non-nil, zero value otherwise.

### GetNodePoolOk

`func (o *ContainerRequest) GetNodePoolOk() (*string, bool)`

GetNodePoolOk returns a tuple with the NodePool field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNodePool

`func (o *ContainerRequest) SetNodePool(v string)`

SetNodePool sets NodePool field to given value.

### HasNodePool

`func (o *ContainerRequest) HasNodePool() bool`

HasNodePool returns a boolean if a field has been set.

### SetNodePoolNil

`func (o *ContainerRequest) SetNodePoolNil(b bool)`

 SetNodePoolNil sets the value for NodePool to be an explicit nil

### UnsetNodePool
`func (o *ContainerRequest) UnsetNodePool()`

UnsetNodePool ensures that no value is present for NodePool, not even an explicit nil
### GetMinRunningInstances

`func (o *ContainerRequest) GetMinRunningInstances() int32`

GetMinRunningInstances returns the MinRunningInstances field if non-nil, zero value otherwise.

### GetMinRunningInstancesOk

`func (o *ContainerRequest) GetMinRunningInstancesOk() (*int32, bool)`

GetMinRunningInstancesOk returns a tuple with the MinRunningInstances field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinRunningInstances

`func (o *ContainerRequest) SetMinRunningInstances(v int32)`

SetMinRunningInstances sets MinRunningInstances field to given value.

### HasMinRunningInstances

`func (o *ContainerRequest) HasMinRunningInstances() bool`

HasMinRunningInstances returns a boolean if a field has been set.

### GetMaxRunningInstances

`func (o *ContainerRequest) GetMaxRunningInstances() int32`

GetMaxRunningInstances returns the MaxRunningInstances field if non-nil, zero value otherwise.

### GetMaxRunningInstancesOk

`func (o *ContainerRequest) GetMaxRunningInstancesOk() (*int32, bool)`

GetMaxRunningInstancesOk returns a tuple with the MaxRunningInstances field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxRunningInstances

`func (o *ContainerRequest) SetMaxRunningInstances(v int32)`

SetMaxRunningInstances sets MaxRunningInstances field to given value.

### HasMaxRunningInstances

`func (o *ContainerRequest) HasMaxRunningInstances() bool`

HasMaxRunningInstances returns a boolean if a field has been set.

### GetHealthchecks

`func (o *ContainerRequest) GetHealthchecks() Healthcheck`

GetHealthchecks returns the Healthchecks field if non-nil, zero value otherwise.

### GetHealthchecksOk

`func (o *ContainerRequest) GetHealthchecksOk() (*Healthcheck, bool)`

GetHealthchecksOk returns a tuple with the Healthchecks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHealthchecks

`func (o *ContainerRequest) SetHealthchecks(v Healthcheck)`

SetHealthchecks sets Healthchecks field to given value.


### GetAutoPreview

`func (o *ContainerRequest) GetAutoPreview() bool`

GetAutoPreview returns the AutoPreview field if non-nil, zero value otherwise.

### GetAutoPreviewOk

`func (o *ContainerRequest) GetAutoPreviewOk() (*bool, bool)`

GetAutoPreviewOk returns a tuple with the AutoPreview field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoPreview

`func (o *ContainerRequest) SetAutoPreview(v bool)`

SetAutoPreview sets AutoPreview field to given value.

### HasAutoPreview

`func (o *ContainerRequest) HasAutoPreview() bool`

HasAutoPreview returns a boolean if a field has been set.

### GetAutoDeploy

`func (o *ContainerRequest) GetAutoDeploy() bool`

GetAutoDeploy returns the AutoDeploy field if non-nil, zero value otherwise.

### GetAutoDeployOk

`func (o *ContainerRequest) GetAutoDeployOk() (*bool, bool)`

GetAutoDeployOk returns a tuple with the AutoDeploy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoDeploy

`func (o *ContainerRequest) SetAutoDeploy(v bool)`

SetAutoDeploy sets AutoDeploy field to given value.

### HasAutoDeploy

`func (o *ContainerRequest) HasAutoDeploy() bool`

HasAutoDeploy returns a boolean if a field has been set.

### SetAutoDeployNil

`func (o *ContainerRequest) SetAutoDeployNil(b bool)`

 SetAutoDeployNil sets the value for AutoDeploy to be an explicit nil

### UnsetAutoDeploy
`func (o *ContainerRequest) UnsetAutoDeploy()`

UnsetAutoDeploy ensures that no value is present for AutoDeploy, not even an explicit nil
### GetAnnotationsGroups

`func (o *ContainerRequest) GetAnnotationsGroups() []ServiceAnnotationRequest`

GetAnnotationsGroups returns the AnnotationsGroups field if non-nil, zero value otherwise.

### GetAnnotationsGroupsOk

`func (o *ContainerRequest) GetAnnotationsGroupsOk() (*[]ServiceAnnotationRequest, bool)`

GetAnnotationsGroupsOk returns a tuple with the AnnotationsGroups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnnotationsGroups

`func (o *ContainerRequest) SetAnnotationsGroups(v []ServiceAnnotationRequest)`

SetAnnotationsGroups sets AnnotationsGroups field to given value.

### HasAnnotationsGroups

`func (o *ContainerRequest) HasAnnotationsGroups() bool`

HasAnnotationsGroups returns a boolean if a field has been set.

### GetLabelsGroups

`func (o *ContainerRequest) GetLabelsGroups() []ServiceLabelRequest`

GetLabelsGroups returns the LabelsGroups field if non-nil, zero value otherwise.

### GetLabelsGroupsOk

`func (o *ContainerRequest) GetLabelsGroupsOk() (*[]ServiceLabelRequest, bool)`

GetLabelsGroupsOk returns a tuple with the LabelsGroups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabelsGroups

`func (o *ContainerRequest) SetLabelsGroups(v []ServiceLabelRequest)`

SetLabelsGroups sets LabelsGroups field to given value.

### HasLabelsGroups

`func (o *ContainerRequest) HasLabelsGroups() bool`

HasLabelsGroups returns a boolean if a field has been set.

### GetIconUri

`func (o *ContainerRequest) GetIconUri() string`

GetIconUri returns the IconUri field if non-nil, zero value otherwise.

### GetIconUriOk

`func (o *ContainerRequest) GetIconUriOk() (*string, bool)`

GetIconUriOk returns a tuple with the IconUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIconUri

`func (o *ContainerRequest) SetIconUri(v string)`

SetIconUri sets IconUri field to given value.

### HasIconUri

`func (o *ContainerRequest) HasIconUri() bool`

HasIconUri returns a boolean if a field has been set.

### GetAutoscaling

`func (o *ContainerRequest) GetAutoscaling() AutoscalingPolicyRequest`

GetAutoscaling returns the Autoscaling field if non-nil, zero value otherwise.

### GetAutoscalingOk

`func (o *ContainerRequest) GetAutoscalingOk() (*AutoscalingPolicyRequest, bool)`

GetAutoscalingOk returns a tuple with the Autoscaling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoscaling

`func (o *ContainerRequest) SetAutoscaling(v AutoscalingPolicyRequest)`

SetAutoscaling sets Autoscaling field to given value.

### HasAutoscaling

`func (o *ContainerRequest) HasAutoscaling() bool`

HasAutoscaling returns a boolean if a field has been set.

### GetBuildSettings

`func (o *ContainerRequest) GetBuildSettings() BuildSettings`

GetBuildSettings returns the BuildSettings field if non-nil, zero value otherwise.

### GetBuildSettingsOk

`func (o *ContainerRequest) GetBuildSettingsOk() (*BuildSettings, bool)`

GetBuildSettingsOk returns a tuple with the BuildSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildSettings

`func (o *ContainerRequest) SetBuildSettings(v BuildSettings)`

SetBuildSettings sets BuildSettings field to given value.

### HasBuildSettings

`func (o *ContainerRequest) HasBuildSettings() bool`

HasBuildSettings returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


