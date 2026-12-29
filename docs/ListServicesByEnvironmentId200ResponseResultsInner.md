# ListServicesByEnvironmentId200ResponseResultsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**CreatedAt** | **time.Time** |  | [readonly] 
**UpdatedAt** | Pointer to **time.Time** |  | [optional] [readonly] 
**Storage** | Pointer to **int32** | unit is GB | [optional] [default to 10]
**Warnings** | Pointer to [**[]ServiceEditWarning**](ServiceEditWarning.md) | Non-blocking problems found while applying a service edit. Only present on the response of an edit, and only when there is at least one warning. The edit itself is saved.  | [optional] 
**Environment** | [**ReferenceObject**](ReferenceObject.md) |  | 
**GitRepository** | Pointer to [**NullableApplicationGitRepository**](ApplicationGitRepository.md) |  | [optional] 
**Source** | [**HelmResponseAllOfSource**](HelmResponseAllOfSource.md) |  | 
**BuildSettings** | Pointer to [**BuildSettings**](BuildSettings.md) |  | [optional] 
**MaximumCpu** | **int32** | Maximum cpu that can be allocated to the database based on organization cluster configuration. unit is millicores (m). 1000m &#x3D; 1 cpu | 
**MaximumMemory** | **int32** | Maximum memory that can be allocated to the database based on organization cluster configuration. unit is MB. 1024 MB &#x3D; 1GB | 
**MaximunGpu** | Pointer to **int32** |  | [optional] [default to 0]
**Name** | **string** | name is case insensitive | 
**Description** | **string** |  | 
**BuildMode** | Pointer to [**BuildModeEnum**](BuildModeEnum.md) |  | [optional] [default to BUILDMODEENUM_DOCKER]
**DockerfilePath** | Pointer to **NullableString** | The path of the associated Dockerfile. Only if you are using build_mode &#x3D; DOCKER | [optional] 
**Cpu** | **int32** | unit is millicores (m). 1000m &#x3D; 1 cpu This field will be ignored for managed DB (instance type will be used instead).  | [default to 250]
**Memory** | **int32** | unit is MB. 1024 MB &#x3D; 1GB This field will be ignored for managed DB (instance type will be used instead). Default value is linked to the database type: - MANAGED: &#x60;100&#x60; - CONTAINER   - POSTGRES: &#x60;100&#x60;   - REDIS: &#x60;100&#x60;   - MYSQL: &#x60;512&#x60;   - MONGODB: &#x60;256&#x60;  | 
**Gpu** | **int32** |  | [default to 0]
**EphemeralStorageInGib** | Pointer to **int32** | Ephemeral storage of the service in GiB. When omitted, the platform default is used. | [optional] 
**CpuArchitecture** | Pointer to [**NullableCpuArchitectureEnum**](CpuArchitectureEnum.md) | CPU architecture this service runs on. If null, the cluster default architecture is used. | [optional] 
**NodePool** | Pointer to **NullableString** | Karpenter node pool the service runs on, in lowercase. &#x60;null&#x60; means automatic: Qovery picks the pool. It is the &#x60;karpenter.sh/nodepool&#x60; entry of the advanced setting &#x60;deployment.affinity.node.required&#x60;. A value set through that setting can be a name that &#x60;GET /organization/{organizationId}/cluster/{clusterId}/nodePools&#x60; doesn&#39;t list.  | [optional] 
**MinRunningInstances** | **int32** | Minimum number of instances running. This resource auto-scale based on the CPU and Memory consumption. Note: 0 means that there is no container running.  | [default to 1]
**MaxRunningInstances** | **int32** | Maximum number of instances running. This resource auto-scale based on the CPU and Memory consumption. Note: -1 means that there is no limit.  | [default to 1]
**Healthchecks** | [**Healthcheck**](Healthcheck.md) |  | 
**AutoPreview** | **bool** |  | 
**Ports** | Pointer to [**[]HelmResponseAllOfPorts**](HelmResponseAllOfPorts.md) |  | [optional] 
**Arguments** | **[]string** | The extra arguments to pass to helm | 
**Entrypoint** | Pointer to **string** | optional entrypoint when launching container | [optional] 
**AutoDeploy** | **bool** |  | 
**AnnotationsGroups** | Pointer to [**[]OrganizationAnnotationsGroupResponse**](OrganizationAnnotationsGroupResponse.md) |  | [optional] 
**LabelsGroups** | Pointer to [**[]OrganizationLabelsGroupResponse**](OrganizationLabelsGroupResponse.md) |  | [optional] 
**IconUri** | **string** | Icon URI representing the agentic workflow. | 
**ServiceType** | [**ServiceTypeEnum**](ServiceTypeEnum.md) |  | 
**DockerTargetBuildStage** | Pointer to **NullableString** | The target build stage in the Dockerfile to build | [optional] 
**Autoscaling** | Pointer to [**AutoscalingPolicyResponse**](AutoscalingPolicyResponse.md) |  | [optional] 
**ImageName** | **string** | The image name pattern differs according to chosen container registry provider: * &#x60;ECR&#x60;: &#x60;repository&#x60; * &#x60;SCALEWAY_CR&#x60;: &#x60;namespace/image&#x60; * &#x60;DOCKER_HUB&#x60;: &#x60;image&#x60; or &#x60;repository/image&#x60; * &#x60;PUBLIC_ECR&#x60;: &#x60;registry_alias/repository&#x60;  | 
**Tag** | **string** | tag of the image container | 
**Registry** | [**ContainerRegistryProviderDetailsResponse**](ContainerRegistryProviderDetailsResponse.md) |  | 
**MaximumGpu** | **int32** | Maximum memory that can be allocated to the container based on organization cluster configuration. unit is MB. 1024 MB &#x3D; 1GB | [default to 0]
**Type** | [**DatabaseTypeEnum**](DatabaseTypeEnum.md) |  | 
**Version** | **string** |  | 
**Mode** | [**DatabaseModeEnum**](DatabaseModeEnum.md) |  | 
**Accessibility** | Pointer to [**DatabaseAccessibilityEnum**](DatabaseAccessibilityEnum.md) |  | [optional] [default to DATABASEACCESSIBILITYENUM_PRIVATE]
**InstanceType** | Pointer to **string** | Database instance type to be used for this database. The list of values can be retrieved via the endpoint /{CloudProvider}/managedDatabase/instanceType/{region}/{dbType}. This field is null for container DB. | [optional] 
**Host** | Pointer to **string** |  | [optional] 
**Port** | Pointer to **int32** |  | [optional] 
**DiskEncrypted** | Pointer to **bool** | indicates if the database disk is encrypted or not | [optional] 
**DiskType** | Pointer to **NullableString** | EBS disk type for the database. Only applicable for MANAGED mode (gp2 or gp3). Null for CONTAINER mode. | [optional] 
**TimeoutSec** | **int32** |  | [default to 600]
**AllowClusterWideResources** | **bool** | If we should allow the chart to deploy object outside his specified namespace. Setting this flag to true, requires special rights  | [default to false]
**ValuesOverride** | [**HelmResponseAllOfValuesOverride**](HelmResponseAllOfValuesOverride.md) |  | 
**BlueprintId** | Pointer to **NullableString** | The blueprint ID the service has been created from  | [optional] 
**BuildSettingsEditable** | Pointer to **bool** |  | [optional] 
**AutoDeployConfig** | Pointer to [**TerraformAutoDeployConfig**](TerraformAutoDeployConfig.md) |  | [optional] 
**TerraformFilesSource** | Pointer to [**TerraformResponseAllOfTerraformFilesSource**](TerraformResponseAllOfTerraformFilesSource.md) |  | [optional] 
**TerraformVariablesSource** | [**TerraformVariablesSourceResponse**](TerraformVariablesSourceResponse.md) |  | 
**Engine** | [**TerraformEngineEnum**](TerraformEngineEnum.md) |  | 
**Backend** | [**TerraformBackend**](TerraformBackend.md) |  | 
**ProviderVersion** | [**TerraformProviderVersion**](TerraformProviderVersion.md) |  | 
**JobResources** | [**TerraformJobResourcesResponse**](TerraformJobResourcesResponse.md) |  | 
**UseClusterCredentials** | **bool** |  | 
**ActionExtraArguments** | **map[string][]string** | The key represent the action command name i.e: \&quot;plan\&quot; The value represent the extra arguments to pass to this command  i.e: {\&quot;apply\&quot;, [\&quot;-lock&#x3D;false\&quot;]} is going to prepend &#x60;-lock&#x3D;false&#x60; to terraform apply commands | 
**DockerfileFragment** | Pointer to [**NullableTerraformResponseAllOfDockerfileFragment**](TerraformResponseAllOfDockerfileFragment.md) |  | [optional] 
**Namespace** | **string** |  | 
**EnvironmentId** | **string** |  | 
**ClusterId** | **string** |  | 
**LastSyncedAt** | Pointer to **NullableTime** |  | [optional] 
**ManifestRevision** | Pointer to **NullableString** |  | [optional] 
**Slug** | **string** | URL-friendly identifier derived from the name | 
**WebhookIpAllowlist** | **[]string** | CIDR ranges the incoming webhook request&#39;s source IP is checked against | 
**DockerFragment** | **string** |  | 
**Enabled** | **bool** |  | 
**Mcp** | **string** | Raw JSON blob describing the MCP servers configured for this workflow | 
**McpServerIds** | **[]string** | MCP connectors attached to this workflow. May include a USER-scoped connector, which only its owner can attach or keep attached when saving. | 
**McpServers** | [**[]AgenticWorkflowMcpServer**](AgenticWorkflowMcpServer.md) | MCP connectors attached to this workflow, including their configuration metadata. | 
**ContextServiceIds** | **[]string** | Qovery services explicitly provided as context to this workflow. | 
**Outputs** | [**[]AgenticWorkflowOutput**](AgenticWorkflowOutput.md) |  | 
**Model** | [**AgenticWorkflowModelResponse**](AgenticWorkflowModelResponse.md) |  | 
**ProjectRepositories** | [**[]AgenticWorkflowProjectRepository**](AgenticWorkflowProjectRepository.md) |  | 
**AgentPrompt** | **string** |  | 
**Governance** | [**AgenticWorkflowGovernance**](AgenticWorkflowGovernance.md) |  | 
**Resources** | [**AgenticWorkflowResources**](AgenticWorkflowResources.md) |  | 
**Webhook** | [**AgenticWorkflowWebhook**](AgenticWorkflowWebhook.md) |  | 
**WebhookAuth** | [**AgenticWorkflowWebhookAuthResponse**](AgenticWorkflowWebhookAuthResponse.md) |  | 
**Schedule** | [**NullableAgenticWorkflowResponseAllOfSchedule**](AgenticWorkflowResponseAllOfSchedule.md) |  | 
**ExecutionMode** | [**AgenticWorkflowExecutionMode**](AgenticWorkflowExecutionMode.md) |  | [default to AGENTICWORKFLOWEXECUTIONMODE_IN_PLACE]

## Methods

### NewListServicesByEnvironmentId200ResponseResultsInner

`func NewListServicesByEnvironmentId200ResponseResultsInner(id string, createdAt time.Time, environment ReferenceObject, source HelmResponseAllOfSource, maximumCpu int32, maximumMemory int32, name string, description string, cpu int32, memory int32, gpu int32, minRunningInstances int32, maxRunningInstances int32, healthchecks Healthcheck, autoPreview bool, arguments []string, autoDeploy bool, iconUri string, serviceType ServiceTypeEnum, imageName string, tag string, registry ContainerRegistryProviderDetailsResponse, maximumGpu int32, type_ DatabaseTypeEnum, version string, mode DatabaseModeEnum, timeoutSec int32, allowClusterWideResources bool, valuesOverride HelmResponseAllOfValuesOverride, terraformVariablesSource TerraformVariablesSourceResponse, engine TerraformEngineEnum, backend TerraformBackend, providerVersion TerraformProviderVersion, jobResources TerraformJobResourcesResponse, useClusterCredentials bool, actionExtraArguments map[string][]string, namespace string, environmentId string, clusterId string, slug string, webhookIpAllowlist []string, dockerFragment string, enabled bool, mcp string, mcpServerIds []string, mcpServers []AgenticWorkflowMcpServer, contextServiceIds []string, outputs []AgenticWorkflowOutput, model AgenticWorkflowModelResponse, projectRepositories []AgenticWorkflowProjectRepository, agentPrompt string, governance AgenticWorkflowGovernance, resources AgenticWorkflowResources, webhook AgenticWorkflowWebhook, webhookAuth AgenticWorkflowWebhookAuthResponse, schedule NullableAgenticWorkflowResponseAllOfSchedule, executionMode AgenticWorkflowExecutionMode, ) *ListServicesByEnvironmentId200ResponseResultsInner`

NewListServicesByEnvironmentId200ResponseResultsInner instantiates a new ListServicesByEnvironmentId200ResponseResultsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListServicesByEnvironmentId200ResponseResultsInnerWithDefaults

`func NewListServicesByEnvironmentId200ResponseResultsInnerWithDefaults() *ListServicesByEnvironmentId200ResponseResultsInner`

NewListServicesByEnvironmentId200ResponseResultsInnerWithDefaults instantiates a new ListServicesByEnvironmentId200ResponseResultsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetId(v string)`

SetId sets Id field to given value.


### GetCreatedAt

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetUpdatedAt

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetStorage

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetStorage() int32`

GetStorage returns the Storage field if non-nil, zero value otherwise.

### GetStorageOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetStorageOk() (*int32, bool)`

GetStorageOk returns a tuple with the Storage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStorage

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetStorage(v int32)`

SetStorage sets Storage field to given value.

### HasStorage

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasStorage() bool`

HasStorage returns a boolean if a field has been set.

### GetWarnings

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetWarnings() []ServiceEditWarning`

GetWarnings returns the Warnings field if non-nil, zero value otherwise.

### GetWarningsOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetWarningsOk() (*[]ServiceEditWarning, bool)`

GetWarningsOk returns a tuple with the Warnings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarnings

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetWarnings(v []ServiceEditWarning)`

SetWarnings sets Warnings field to given value.

### HasWarnings

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasWarnings() bool`

HasWarnings returns a boolean if a field has been set.

### GetEnvironment

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetEnvironment() ReferenceObject`

GetEnvironment returns the Environment field if non-nil, zero value otherwise.

### GetEnvironmentOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetEnvironmentOk() (*ReferenceObject, bool)`

GetEnvironmentOk returns a tuple with the Environment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironment

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetEnvironment(v ReferenceObject)`

SetEnvironment sets Environment field to given value.


### GetGitRepository

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetGitRepository() ApplicationGitRepository`

GetGitRepository returns the GitRepository field if non-nil, zero value otherwise.

### GetGitRepositoryOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetGitRepositoryOk() (*ApplicationGitRepository, bool)`

GetGitRepositoryOk returns a tuple with the GitRepository field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGitRepository

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetGitRepository(v ApplicationGitRepository)`

SetGitRepository sets GitRepository field to given value.

### HasGitRepository

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasGitRepository() bool`

HasGitRepository returns a boolean if a field has been set.

### SetGitRepositoryNil

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetGitRepositoryNil(b bool)`

 SetGitRepositoryNil sets the value for GitRepository to be an explicit nil

### UnsetGitRepository
`func (o *ListServicesByEnvironmentId200ResponseResultsInner) UnsetGitRepository()`

UnsetGitRepository ensures that no value is present for GitRepository, not even an explicit nil
### GetSource

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetSource() HelmResponseAllOfSource`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetSourceOk() (*HelmResponseAllOfSource, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetSource(v HelmResponseAllOfSource)`

SetSource sets Source field to given value.


### GetBuildSettings

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetBuildSettings() BuildSettings`

GetBuildSettings returns the BuildSettings field if non-nil, zero value otherwise.

### GetBuildSettingsOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetBuildSettingsOk() (*BuildSettings, bool)`

GetBuildSettingsOk returns a tuple with the BuildSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildSettings

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetBuildSettings(v BuildSettings)`

SetBuildSettings sets BuildSettings field to given value.

### HasBuildSettings

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasBuildSettings() bool`

HasBuildSettings returns a boolean if a field has been set.

### GetMaximumCpu

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetMaximumCpu() int32`

GetMaximumCpu returns the MaximumCpu field if non-nil, zero value otherwise.

### GetMaximumCpuOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetMaximumCpuOk() (*int32, bool)`

GetMaximumCpuOk returns a tuple with the MaximumCpu field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaximumCpu

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetMaximumCpu(v int32)`

SetMaximumCpu sets MaximumCpu field to given value.


### GetMaximumMemory

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetMaximumMemory() int32`

GetMaximumMemory returns the MaximumMemory field if non-nil, zero value otherwise.

### GetMaximumMemoryOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetMaximumMemoryOk() (*int32, bool)`

GetMaximumMemoryOk returns a tuple with the MaximumMemory field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaximumMemory

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetMaximumMemory(v int32)`

SetMaximumMemory sets MaximumMemory field to given value.


### GetMaximunGpu

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetMaximunGpu() int32`

GetMaximunGpu returns the MaximunGpu field if non-nil, zero value otherwise.

### GetMaximunGpuOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetMaximunGpuOk() (*int32, bool)`

GetMaximunGpuOk returns a tuple with the MaximunGpu field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaximunGpu

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetMaximunGpu(v int32)`

SetMaximunGpu sets MaximunGpu field to given value.

### HasMaximunGpu

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasMaximunGpu() bool`

HasMaximunGpu returns a boolean if a field has been set.

### GetName

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetBuildMode

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetBuildMode() BuildModeEnum`

GetBuildMode returns the BuildMode field if non-nil, zero value otherwise.

### GetBuildModeOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetBuildModeOk() (*BuildModeEnum, bool)`

GetBuildModeOk returns a tuple with the BuildMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildMode

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetBuildMode(v BuildModeEnum)`

SetBuildMode sets BuildMode field to given value.

### HasBuildMode

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasBuildMode() bool`

HasBuildMode returns a boolean if a field has been set.

### GetDockerfilePath

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetDockerfilePath() string`

GetDockerfilePath returns the DockerfilePath field if non-nil, zero value otherwise.

### GetDockerfilePathOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetDockerfilePathOk() (*string, bool)`

GetDockerfilePathOk returns a tuple with the DockerfilePath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDockerfilePath

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetDockerfilePath(v string)`

SetDockerfilePath sets DockerfilePath field to given value.

### HasDockerfilePath

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasDockerfilePath() bool`

HasDockerfilePath returns a boolean if a field has been set.

### SetDockerfilePathNil

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetDockerfilePathNil(b bool)`

 SetDockerfilePathNil sets the value for DockerfilePath to be an explicit nil

### UnsetDockerfilePath
`func (o *ListServicesByEnvironmentId200ResponseResultsInner) UnsetDockerfilePath()`

UnsetDockerfilePath ensures that no value is present for DockerfilePath, not even an explicit nil
### GetCpu

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetCpu() int32`

GetCpu returns the Cpu field if non-nil, zero value otherwise.

### GetCpuOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetCpuOk() (*int32, bool)`

GetCpuOk returns a tuple with the Cpu field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCpu

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetCpu(v int32)`

SetCpu sets Cpu field to given value.


### GetMemory

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetMemory() int32`

GetMemory returns the Memory field if non-nil, zero value otherwise.

### GetMemoryOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetMemoryOk() (*int32, bool)`

GetMemoryOk returns a tuple with the Memory field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemory

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetMemory(v int32)`

SetMemory sets Memory field to given value.


### GetGpu

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetGpu() int32`

GetGpu returns the Gpu field if non-nil, zero value otherwise.

### GetGpuOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetGpuOk() (*int32, bool)`

GetGpuOk returns a tuple with the Gpu field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGpu

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetGpu(v int32)`

SetGpu sets Gpu field to given value.


### GetEphemeralStorageInGib

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetEphemeralStorageInGib() int32`

GetEphemeralStorageInGib returns the EphemeralStorageInGib field if non-nil, zero value otherwise.

### GetEphemeralStorageInGibOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetEphemeralStorageInGibOk() (*int32, bool)`

GetEphemeralStorageInGibOk returns a tuple with the EphemeralStorageInGib field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEphemeralStorageInGib

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetEphemeralStorageInGib(v int32)`

SetEphemeralStorageInGib sets EphemeralStorageInGib field to given value.

### HasEphemeralStorageInGib

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasEphemeralStorageInGib() bool`

HasEphemeralStorageInGib returns a boolean if a field has been set.

### GetCpuArchitecture

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetCpuArchitecture() CpuArchitectureEnum`

GetCpuArchitecture returns the CpuArchitecture field if non-nil, zero value otherwise.

### GetCpuArchitectureOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetCpuArchitectureOk() (*CpuArchitectureEnum, bool)`

GetCpuArchitectureOk returns a tuple with the CpuArchitecture field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCpuArchitecture

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetCpuArchitecture(v CpuArchitectureEnum)`

SetCpuArchitecture sets CpuArchitecture field to given value.

### HasCpuArchitecture

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasCpuArchitecture() bool`

HasCpuArchitecture returns a boolean if a field has been set.

### SetCpuArchitectureNil

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetCpuArchitectureNil(b bool)`

 SetCpuArchitectureNil sets the value for CpuArchitecture to be an explicit nil

### UnsetCpuArchitecture
`func (o *ListServicesByEnvironmentId200ResponseResultsInner) UnsetCpuArchitecture()`

UnsetCpuArchitecture ensures that no value is present for CpuArchitecture, not even an explicit nil
### GetNodePool

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetNodePool() string`

GetNodePool returns the NodePool field if non-nil, zero value otherwise.

### GetNodePoolOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetNodePoolOk() (*string, bool)`

GetNodePoolOk returns a tuple with the NodePool field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNodePool

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetNodePool(v string)`

SetNodePool sets NodePool field to given value.

### HasNodePool

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasNodePool() bool`

HasNodePool returns a boolean if a field has been set.

### SetNodePoolNil

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetNodePoolNil(b bool)`

 SetNodePoolNil sets the value for NodePool to be an explicit nil

### UnsetNodePool
`func (o *ListServicesByEnvironmentId200ResponseResultsInner) UnsetNodePool()`

UnsetNodePool ensures that no value is present for NodePool, not even an explicit nil
### GetMinRunningInstances

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetMinRunningInstances() int32`

GetMinRunningInstances returns the MinRunningInstances field if non-nil, zero value otherwise.

### GetMinRunningInstancesOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetMinRunningInstancesOk() (*int32, bool)`

GetMinRunningInstancesOk returns a tuple with the MinRunningInstances field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinRunningInstances

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetMinRunningInstances(v int32)`

SetMinRunningInstances sets MinRunningInstances field to given value.


### GetMaxRunningInstances

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetMaxRunningInstances() int32`

GetMaxRunningInstances returns the MaxRunningInstances field if non-nil, zero value otherwise.

### GetMaxRunningInstancesOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetMaxRunningInstancesOk() (*int32, bool)`

GetMaxRunningInstancesOk returns a tuple with the MaxRunningInstances field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxRunningInstances

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetMaxRunningInstances(v int32)`

SetMaxRunningInstances sets MaxRunningInstances field to given value.


### GetHealthchecks

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetHealthchecks() Healthcheck`

GetHealthchecks returns the Healthchecks field if non-nil, zero value otherwise.

### GetHealthchecksOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetHealthchecksOk() (*Healthcheck, bool)`

GetHealthchecksOk returns a tuple with the Healthchecks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHealthchecks

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetHealthchecks(v Healthcheck)`

SetHealthchecks sets Healthchecks field to given value.


### GetAutoPreview

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetAutoPreview() bool`

GetAutoPreview returns the AutoPreview field if non-nil, zero value otherwise.

### GetAutoPreviewOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetAutoPreviewOk() (*bool, bool)`

GetAutoPreviewOk returns a tuple with the AutoPreview field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoPreview

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetAutoPreview(v bool)`

SetAutoPreview sets AutoPreview field to given value.


### GetPorts

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetPorts() []HelmResponseAllOfPorts`

GetPorts returns the Ports field if non-nil, zero value otherwise.

### GetPortsOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetPortsOk() (*[]HelmResponseAllOfPorts, bool)`

GetPortsOk returns a tuple with the Ports field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPorts

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetPorts(v []HelmResponseAllOfPorts)`

SetPorts sets Ports field to given value.

### HasPorts

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasPorts() bool`

HasPorts returns a boolean if a field has been set.

### GetArguments

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetArguments() []string`

GetArguments returns the Arguments field if non-nil, zero value otherwise.

### GetArgumentsOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetArgumentsOk() (*[]string, bool)`

GetArgumentsOk returns a tuple with the Arguments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArguments

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetArguments(v []string)`

SetArguments sets Arguments field to given value.


### GetEntrypoint

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetEntrypoint() string`

GetEntrypoint returns the Entrypoint field if non-nil, zero value otherwise.

### GetEntrypointOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetEntrypointOk() (*string, bool)`

GetEntrypointOk returns a tuple with the Entrypoint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntrypoint

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetEntrypoint(v string)`

SetEntrypoint sets Entrypoint field to given value.

### HasEntrypoint

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasEntrypoint() bool`

HasEntrypoint returns a boolean if a field has been set.

### GetAutoDeploy

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetAutoDeploy() bool`

GetAutoDeploy returns the AutoDeploy field if non-nil, zero value otherwise.

### GetAutoDeployOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetAutoDeployOk() (*bool, bool)`

GetAutoDeployOk returns a tuple with the AutoDeploy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoDeploy

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetAutoDeploy(v bool)`

SetAutoDeploy sets AutoDeploy field to given value.


### GetAnnotationsGroups

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetAnnotationsGroups() []OrganizationAnnotationsGroupResponse`

GetAnnotationsGroups returns the AnnotationsGroups field if non-nil, zero value otherwise.

### GetAnnotationsGroupsOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetAnnotationsGroupsOk() (*[]OrganizationAnnotationsGroupResponse, bool)`

GetAnnotationsGroupsOk returns a tuple with the AnnotationsGroups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnnotationsGroups

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetAnnotationsGroups(v []OrganizationAnnotationsGroupResponse)`

SetAnnotationsGroups sets AnnotationsGroups field to given value.

### HasAnnotationsGroups

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasAnnotationsGroups() bool`

HasAnnotationsGroups returns a boolean if a field has been set.

### GetLabelsGroups

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetLabelsGroups() []OrganizationLabelsGroupResponse`

GetLabelsGroups returns the LabelsGroups field if non-nil, zero value otherwise.

### GetLabelsGroupsOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetLabelsGroupsOk() (*[]OrganizationLabelsGroupResponse, bool)`

GetLabelsGroupsOk returns a tuple with the LabelsGroups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabelsGroups

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetLabelsGroups(v []OrganizationLabelsGroupResponse)`

SetLabelsGroups sets LabelsGroups field to given value.

### HasLabelsGroups

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasLabelsGroups() bool`

HasLabelsGroups returns a boolean if a field has been set.

### GetIconUri

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetIconUri() string`

GetIconUri returns the IconUri field if non-nil, zero value otherwise.

### GetIconUriOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetIconUriOk() (*string, bool)`

GetIconUriOk returns a tuple with the IconUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIconUri

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetIconUri(v string)`

SetIconUri sets IconUri field to given value.


### GetServiceType

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetServiceType() ServiceTypeEnum`

GetServiceType returns the ServiceType field if non-nil, zero value otherwise.

### GetServiceTypeOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetServiceTypeOk() (*ServiceTypeEnum, bool)`

GetServiceTypeOk returns a tuple with the ServiceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceType

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetServiceType(v ServiceTypeEnum)`

SetServiceType sets ServiceType field to given value.


### GetDockerTargetBuildStage

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetDockerTargetBuildStage() string`

GetDockerTargetBuildStage returns the DockerTargetBuildStage field if non-nil, zero value otherwise.

### GetDockerTargetBuildStageOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetDockerTargetBuildStageOk() (*string, bool)`

GetDockerTargetBuildStageOk returns a tuple with the DockerTargetBuildStage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDockerTargetBuildStage

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetDockerTargetBuildStage(v string)`

SetDockerTargetBuildStage sets DockerTargetBuildStage field to given value.

### HasDockerTargetBuildStage

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasDockerTargetBuildStage() bool`

HasDockerTargetBuildStage returns a boolean if a field has been set.

### SetDockerTargetBuildStageNil

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetDockerTargetBuildStageNil(b bool)`

 SetDockerTargetBuildStageNil sets the value for DockerTargetBuildStage to be an explicit nil

### UnsetDockerTargetBuildStage
`func (o *ListServicesByEnvironmentId200ResponseResultsInner) UnsetDockerTargetBuildStage()`

UnsetDockerTargetBuildStage ensures that no value is present for DockerTargetBuildStage, not even an explicit nil
### GetAutoscaling

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetAutoscaling() AutoscalingPolicyResponse`

GetAutoscaling returns the Autoscaling field if non-nil, zero value otherwise.

### GetAutoscalingOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetAutoscalingOk() (*AutoscalingPolicyResponse, bool)`

GetAutoscalingOk returns a tuple with the Autoscaling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoscaling

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetAutoscaling(v AutoscalingPolicyResponse)`

SetAutoscaling sets Autoscaling field to given value.

### HasAutoscaling

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasAutoscaling() bool`

HasAutoscaling returns a boolean if a field has been set.

### GetImageName

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetImageName() string`

GetImageName returns the ImageName field if non-nil, zero value otherwise.

### GetImageNameOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetImageNameOk() (*string, bool)`

GetImageNameOk returns a tuple with the ImageName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImageName

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetImageName(v string)`

SetImageName sets ImageName field to given value.


### GetTag

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetTag() string`

GetTag returns the Tag field if non-nil, zero value otherwise.

### GetTagOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetTagOk() (*string, bool)`

GetTagOk returns a tuple with the Tag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTag

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetTag(v string)`

SetTag sets Tag field to given value.


### GetRegistry

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetRegistry() ContainerRegistryProviderDetailsResponse`

GetRegistry returns the Registry field if non-nil, zero value otherwise.

### GetRegistryOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetRegistryOk() (*ContainerRegistryProviderDetailsResponse, bool)`

GetRegistryOk returns a tuple with the Registry field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegistry

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetRegistry(v ContainerRegistryProviderDetailsResponse)`

SetRegistry sets Registry field to given value.


### GetMaximumGpu

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetMaximumGpu() int32`

GetMaximumGpu returns the MaximumGpu field if non-nil, zero value otherwise.

### GetMaximumGpuOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetMaximumGpuOk() (*int32, bool)`

GetMaximumGpuOk returns a tuple with the MaximumGpu field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaximumGpu

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetMaximumGpu(v int32)`

SetMaximumGpu sets MaximumGpu field to given value.


### GetType

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetType() DatabaseTypeEnum`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetTypeOk() (*DatabaseTypeEnum, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetType(v DatabaseTypeEnum)`

SetType sets Type field to given value.


### GetVersion

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetVersion() string`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetVersionOk() (*string, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetVersion(v string)`

SetVersion sets Version field to given value.


### GetMode

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetMode() DatabaseModeEnum`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetModeOk() (*DatabaseModeEnum, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetMode(v DatabaseModeEnum)`

SetMode sets Mode field to given value.


### GetAccessibility

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetAccessibility() DatabaseAccessibilityEnum`

GetAccessibility returns the Accessibility field if non-nil, zero value otherwise.

### GetAccessibilityOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetAccessibilityOk() (*DatabaseAccessibilityEnum, bool)`

GetAccessibilityOk returns a tuple with the Accessibility field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccessibility

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetAccessibility(v DatabaseAccessibilityEnum)`

SetAccessibility sets Accessibility field to given value.

### HasAccessibility

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasAccessibility() bool`

HasAccessibility returns a boolean if a field has been set.

### GetInstanceType

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetInstanceType() string`

GetInstanceType returns the InstanceType field if non-nil, zero value otherwise.

### GetInstanceTypeOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetInstanceTypeOk() (*string, bool)`

GetInstanceTypeOk returns a tuple with the InstanceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceType

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetInstanceType(v string)`

SetInstanceType sets InstanceType field to given value.

### HasInstanceType

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasInstanceType() bool`

HasInstanceType returns a boolean if a field has been set.

### GetHost

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetHost(v string)`

SetHost sets Host field to given value.

### HasHost

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasHost() bool`

HasHost returns a boolean if a field has been set.

### GetPort

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetPort() int32`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetPortOk() (*int32, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetPort(v int32)`

SetPort sets Port field to given value.

### HasPort

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasPort() bool`

HasPort returns a boolean if a field has been set.

### GetDiskEncrypted

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetDiskEncrypted() bool`

GetDiskEncrypted returns the DiskEncrypted field if non-nil, zero value otherwise.

### GetDiskEncryptedOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetDiskEncryptedOk() (*bool, bool)`

GetDiskEncryptedOk returns a tuple with the DiskEncrypted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiskEncrypted

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetDiskEncrypted(v bool)`

SetDiskEncrypted sets DiskEncrypted field to given value.

### HasDiskEncrypted

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasDiskEncrypted() bool`

HasDiskEncrypted returns a boolean if a field has been set.

### GetDiskType

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetDiskType() string`

GetDiskType returns the DiskType field if non-nil, zero value otherwise.

### GetDiskTypeOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetDiskTypeOk() (*string, bool)`

GetDiskTypeOk returns a tuple with the DiskType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiskType

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetDiskType(v string)`

SetDiskType sets DiskType field to given value.

### HasDiskType

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasDiskType() bool`

HasDiskType returns a boolean if a field has been set.

### SetDiskTypeNil

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetDiskTypeNil(b bool)`

 SetDiskTypeNil sets the value for DiskType to be an explicit nil

### UnsetDiskType
`func (o *ListServicesByEnvironmentId200ResponseResultsInner) UnsetDiskType()`

UnsetDiskType ensures that no value is present for DiskType, not even an explicit nil
### GetTimeoutSec

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetTimeoutSec() int32`

GetTimeoutSec returns the TimeoutSec field if non-nil, zero value otherwise.

### GetTimeoutSecOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetTimeoutSecOk() (*int32, bool)`

GetTimeoutSecOk returns a tuple with the TimeoutSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeoutSec

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetTimeoutSec(v int32)`

SetTimeoutSec sets TimeoutSec field to given value.


### GetAllowClusterWideResources

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetAllowClusterWideResources() bool`

GetAllowClusterWideResources returns the AllowClusterWideResources field if non-nil, zero value otherwise.

### GetAllowClusterWideResourcesOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetAllowClusterWideResourcesOk() (*bool, bool)`

GetAllowClusterWideResourcesOk returns a tuple with the AllowClusterWideResources field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowClusterWideResources

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetAllowClusterWideResources(v bool)`

SetAllowClusterWideResources sets AllowClusterWideResources field to given value.


### GetValuesOverride

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetValuesOverride() HelmResponseAllOfValuesOverride`

GetValuesOverride returns the ValuesOverride field if non-nil, zero value otherwise.

### GetValuesOverrideOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetValuesOverrideOk() (*HelmResponseAllOfValuesOverride, bool)`

GetValuesOverrideOk returns a tuple with the ValuesOverride field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValuesOverride

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetValuesOverride(v HelmResponseAllOfValuesOverride)`

SetValuesOverride sets ValuesOverride field to given value.


### GetBlueprintId

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetBlueprintId() string`

GetBlueprintId returns the BlueprintId field if non-nil, zero value otherwise.

### GetBlueprintIdOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetBlueprintIdOk() (*string, bool)`

GetBlueprintIdOk returns a tuple with the BlueprintId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBlueprintId

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetBlueprintId(v string)`

SetBlueprintId sets BlueprintId field to given value.

### HasBlueprintId

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasBlueprintId() bool`

HasBlueprintId returns a boolean if a field has been set.

### SetBlueprintIdNil

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetBlueprintIdNil(b bool)`

 SetBlueprintIdNil sets the value for BlueprintId to be an explicit nil

### UnsetBlueprintId
`func (o *ListServicesByEnvironmentId200ResponseResultsInner) UnsetBlueprintId()`

UnsetBlueprintId ensures that no value is present for BlueprintId, not even an explicit nil
### GetBuildSettingsEditable

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetBuildSettingsEditable() bool`

GetBuildSettingsEditable returns the BuildSettingsEditable field if non-nil, zero value otherwise.

### GetBuildSettingsEditableOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetBuildSettingsEditableOk() (*bool, bool)`

GetBuildSettingsEditableOk returns a tuple with the BuildSettingsEditable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildSettingsEditable

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetBuildSettingsEditable(v bool)`

SetBuildSettingsEditable sets BuildSettingsEditable field to given value.

### HasBuildSettingsEditable

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasBuildSettingsEditable() bool`

HasBuildSettingsEditable returns a boolean if a field has been set.

### GetAutoDeployConfig

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetAutoDeployConfig() TerraformAutoDeployConfig`

GetAutoDeployConfig returns the AutoDeployConfig field if non-nil, zero value otherwise.

### GetAutoDeployConfigOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetAutoDeployConfigOk() (*TerraformAutoDeployConfig, bool)`

GetAutoDeployConfigOk returns a tuple with the AutoDeployConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoDeployConfig

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetAutoDeployConfig(v TerraformAutoDeployConfig)`

SetAutoDeployConfig sets AutoDeployConfig field to given value.

### HasAutoDeployConfig

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasAutoDeployConfig() bool`

HasAutoDeployConfig returns a boolean if a field has been set.

### GetTerraformFilesSource

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetTerraformFilesSource() TerraformResponseAllOfTerraformFilesSource`

GetTerraformFilesSource returns the TerraformFilesSource field if non-nil, zero value otherwise.

### GetTerraformFilesSourceOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetTerraformFilesSourceOk() (*TerraformResponseAllOfTerraformFilesSource, bool)`

GetTerraformFilesSourceOk returns a tuple with the TerraformFilesSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTerraformFilesSource

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetTerraformFilesSource(v TerraformResponseAllOfTerraformFilesSource)`

SetTerraformFilesSource sets TerraformFilesSource field to given value.

### HasTerraformFilesSource

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasTerraformFilesSource() bool`

HasTerraformFilesSource returns a boolean if a field has been set.

### GetTerraformVariablesSource

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetTerraformVariablesSource() TerraformVariablesSourceResponse`

GetTerraformVariablesSource returns the TerraformVariablesSource field if non-nil, zero value otherwise.

### GetTerraformVariablesSourceOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetTerraformVariablesSourceOk() (*TerraformVariablesSourceResponse, bool)`

GetTerraformVariablesSourceOk returns a tuple with the TerraformVariablesSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTerraformVariablesSource

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetTerraformVariablesSource(v TerraformVariablesSourceResponse)`

SetTerraformVariablesSource sets TerraformVariablesSource field to given value.


### GetEngine

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetEngine() TerraformEngineEnum`

GetEngine returns the Engine field if non-nil, zero value otherwise.

### GetEngineOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetEngineOk() (*TerraformEngineEnum, bool)`

GetEngineOk returns a tuple with the Engine field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEngine

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetEngine(v TerraformEngineEnum)`

SetEngine sets Engine field to given value.


### GetBackend

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetBackend() TerraformBackend`

GetBackend returns the Backend field if non-nil, zero value otherwise.

### GetBackendOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetBackendOk() (*TerraformBackend, bool)`

GetBackendOk returns a tuple with the Backend field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackend

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetBackend(v TerraformBackend)`

SetBackend sets Backend field to given value.


### GetProviderVersion

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetProviderVersion() TerraformProviderVersion`

GetProviderVersion returns the ProviderVersion field if non-nil, zero value otherwise.

### GetProviderVersionOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetProviderVersionOk() (*TerraformProviderVersion, bool)`

GetProviderVersionOk returns a tuple with the ProviderVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProviderVersion

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetProviderVersion(v TerraformProviderVersion)`

SetProviderVersion sets ProviderVersion field to given value.


### GetJobResources

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetJobResources() TerraformJobResourcesResponse`

GetJobResources returns the JobResources field if non-nil, zero value otherwise.

### GetJobResourcesOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetJobResourcesOk() (*TerraformJobResourcesResponse, bool)`

GetJobResourcesOk returns a tuple with the JobResources field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJobResources

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetJobResources(v TerraformJobResourcesResponse)`

SetJobResources sets JobResources field to given value.


### GetUseClusterCredentials

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetUseClusterCredentials() bool`

GetUseClusterCredentials returns the UseClusterCredentials field if non-nil, zero value otherwise.

### GetUseClusterCredentialsOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetUseClusterCredentialsOk() (*bool, bool)`

GetUseClusterCredentialsOk returns a tuple with the UseClusterCredentials field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseClusterCredentials

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetUseClusterCredentials(v bool)`

SetUseClusterCredentials sets UseClusterCredentials field to given value.


### GetActionExtraArguments

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetActionExtraArguments() map[string][]string`

GetActionExtraArguments returns the ActionExtraArguments field if non-nil, zero value otherwise.

### GetActionExtraArgumentsOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetActionExtraArgumentsOk() (*map[string][]string, bool)`

GetActionExtraArgumentsOk returns a tuple with the ActionExtraArguments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActionExtraArguments

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetActionExtraArguments(v map[string][]string)`

SetActionExtraArguments sets ActionExtraArguments field to given value.


### GetDockerfileFragment

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetDockerfileFragment() TerraformResponseAllOfDockerfileFragment`

GetDockerfileFragment returns the DockerfileFragment field if non-nil, zero value otherwise.

### GetDockerfileFragmentOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetDockerfileFragmentOk() (*TerraformResponseAllOfDockerfileFragment, bool)`

GetDockerfileFragmentOk returns a tuple with the DockerfileFragment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDockerfileFragment

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetDockerfileFragment(v TerraformResponseAllOfDockerfileFragment)`

SetDockerfileFragment sets DockerfileFragment field to given value.

### HasDockerfileFragment

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasDockerfileFragment() bool`

HasDockerfileFragment returns a boolean if a field has been set.

### SetDockerfileFragmentNil

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetDockerfileFragmentNil(b bool)`

 SetDockerfileFragmentNil sets the value for DockerfileFragment to be an explicit nil

### UnsetDockerfileFragment
`func (o *ListServicesByEnvironmentId200ResponseResultsInner) UnsetDockerfileFragment()`

UnsetDockerfileFragment ensures that no value is present for DockerfileFragment, not even an explicit nil
### GetNamespace

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetNamespace() string`

GetNamespace returns the Namespace field if non-nil, zero value otherwise.

### GetNamespaceOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetNamespaceOk() (*string, bool)`

GetNamespaceOk returns a tuple with the Namespace field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNamespace

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetNamespace(v string)`

SetNamespace sets Namespace field to given value.


### GetEnvironmentId

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetEnvironmentId() string`

GetEnvironmentId returns the EnvironmentId field if non-nil, zero value otherwise.

### GetEnvironmentIdOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetEnvironmentIdOk() (*string, bool)`

GetEnvironmentIdOk returns a tuple with the EnvironmentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironmentId

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetEnvironmentId(v string)`

SetEnvironmentId sets EnvironmentId field to given value.


### GetClusterId

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetClusterId() string`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetClusterIdOk() (*string, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetClusterId(v string)`

SetClusterId sets ClusterId field to given value.


### GetLastSyncedAt

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetLastSyncedAt() time.Time`

GetLastSyncedAt returns the LastSyncedAt field if non-nil, zero value otherwise.

### GetLastSyncedAtOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetLastSyncedAtOk() (*time.Time, bool)`

GetLastSyncedAtOk returns a tuple with the LastSyncedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastSyncedAt

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetLastSyncedAt(v time.Time)`

SetLastSyncedAt sets LastSyncedAt field to given value.

### HasLastSyncedAt

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasLastSyncedAt() bool`

HasLastSyncedAt returns a boolean if a field has been set.

### SetLastSyncedAtNil

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetLastSyncedAtNil(b bool)`

 SetLastSyncedAtNil sets the value for LastSyncedAt to be an explicit nil

### UnsetLastSyncedAt
`func (o *ListServicesByEnvironmentId200ResponseResultsInner) UnsetLastSyncedAt()`

UnsetLastSyncedAt ensures that no value is present for LastSyncedAt, not even an explicit nil
### GetManifestRevision

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetManifestRevision() string`

GetManifestRevision returns the ManifestRevision field if non-nil, zero value otherwise.

### GetManifestRevisionOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetManifestRevisionOk() (*string, bool)`

GetManifestRevisionOk returns a tuple with the ManifestRevision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManifestRevision

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetManifestRevision(v string)`

SetManifestRevision sets ManifestRevision field to given value.

### HasManifestRevision

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) HasManifestRevision() bool`

HasManifestRevision returns a boolean if a field has been set.

### SetManifestRevisionNil

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetManifestRevisionNil(b bool)`

 SetManifestRevisionNil sets the value for ManifestRevision to be an explicit nil

### UnsetManifestRevision
`func (o *ListServicesByEnvironmentId200ResponseResultsInner) UnsetManifestRevision()`

UnsetManifestRevision ensures that no value is present for ManifestRevision, not even an explicit nil
### GetSlug

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetSlug() string`

GetSlug returns the Slug field if non-nil, zero value otherwise.

### GetSlugOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetSlugOk() (*string, bool)`

GetSlugOk returns a tuple with the Slug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlug

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetSlug(v string)`

SetSlug sets Slug field to given value.


### GetWebhookIpAllowlist

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetWebhookIpAllowlist() []string`

GetWebhookIpAllowlist returns the WebhookIpAllowlist field if non-nil, zero value otherwise.

### GetWebhookIpAllowlistOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetWebhookIpAllowlistOk() (*[]string, bool)`

GetWebhookIpAllowlistOk returns a tuple with the WebhookIpAllowlist field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookIpAllowlist

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetWebhookIpAllowlist(v []string)`

SetWebhookIpAllowlist sets WebhookIpAllowlist field to given value.


### GetDockerFragment

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetDockerFragment() string`

GetDockerFragment returns the DockerFragment field if non-nil, zero value otherwise.

### GetDockerFragmentOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetDockerFragmentOk() (*string, bool)`

GetDockerFragmentOk returns a tuple with the DockerFragment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDockerFragment

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetDockerFragment(v string)`

SetDockerFragment sets DockerFragment field to given value.


### GetEnabled

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetMcp

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetMcp() string`

GetMcp returns the Mcp field if non-nil, zero value otherwise.

### GetMcpOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetMcpOk() (*string, bool)`

GetMcpOk returns a tuple with the Mcp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMcp

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetMcp(v string)`

SetMcp sets Mcp field to given value.


### GetMcpServerIds

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetMcpServerIds() []string`

GetMcpServerIds returns the McpServerIds field if non-nil, zero value otherwise.

### GetMcpServerIdsOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetMcpServerIdsOk() (*[]string, bool)`

GetMcpServerIdsOk returns a tuple with the McpServerIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMcpServerIds

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetMcpServerIds(v []string)`

SetMcpServerIds sets McpServerIds field to given value.


### GetMcpServers

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetMcpServers() []AgenticWorkflowMcpServer`

GetMcpServers returns the McpServers field if non-nil, zero value otherwise.

### GetMcpServersOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetMcpServersOk() (*[]AgenticWorkflowMcpServer, bool)`

GetMcpServersOk returns a tuple with the McpServers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMcpServers

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetMcpServers(v []AgenticWorkflowMcpServer)`

SetMcpServers sets McpServers field to given value.


### GetContextServiceIds

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetContextServiceIds() []string`

GetContextServiceIds returns the ContextServiceIds field if non-nil, zero value otherwise.

### GetContextServiceIdsOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetContextServiceIdsOk() (*[]string, bool)`

GetContextServiceIdsOk returns a tuple with the ContextServiceIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContextServiceIds

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetContextServiceIds(v []string)`

SetContextServiceIds sets ContextServiceIds field to given value.


### GetOutputs

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetOutputs() []AgenticWorkflowOutput`

GetOutputs returns the Outputs field if non-nil, zero value otherwise.

### GetOutputsOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetOutputsOk() (*[]AgenticWorkflowOutput, bool)`

GetOutputsOk returns a tuple with the Outputs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutputs

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetOutputs(v []AgenticWorkflowOutput)`

SetOutputs sets Outputs field to given value.


### GetModel

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetModel() AgenticWorkflowModelResponse`

GetModel returns the Model field if non-nil, zero value otherwise.

### GetModelOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetModelOk() (*AgenticWorkflowModelResponse, bool)`

GetModelOk returns a tuple with the Model field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModel

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetModel(v AgenticWorkflowModelResponse)`

SetModel sets Model field to given value.


### GetProjectRepositories

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetProjectRepositories() []AgenticWorkflowProjectRepository`

GetProjectRepositories returns the ProjectRepositories field if non-nil, zero value otherwise.

### GetProjectRepositoriesOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetProjectRepositoriesOk() (*[]AgenticWorkflowProjectRepository, bool)`

GetProjectRepositoriesOk returns a tuple with the ProjectRepositories field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectRepositories

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetProjectRepositories(v []AgenticWorkflowProjectRepository)`

SetProjectRepositories sets ProjectRepositories field to given value.


### GetAgentPrompt

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetAgentPrompt() string`

GetAgentPrompt returns the AgentPrompt field if non-nil, zero value otherwise.

### GetAgentPromptOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetAgentPromptOk() (*string, bool)`

GetAgentPromptOk returns a tuple with the AgentPrompt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentPrompt

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetAgentPrompt(v string)`

SetAgentPrompt sets AgentPrompt field to given value.


### GetGovernance

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetGovernance() AgenticWorkflowGovernance`

GetGovernance returns the Governance field if non-nil, zero value otherwise.

### GetGovernanceOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetGovernanceOk() (*AgenticWorkflowGovernance, bool)`

GetGovernanceOk returns a tuple with the Governance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGovernance

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetGovernance(v AgenticWorkflowGovernance)`

SetGovernance sets Governance field to given value.


### GetResources

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetResources() AgenticWorkflowResources`

GetResources returns the Resources field if non-nil, zero value otherwise.

### GetResourcesOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetResourcesOk() (*AgenticWorkflowResources, bool)`

GetResourcesOk returns a tuple with the Resources field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResources

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetResources(v AgenticWorkflowResources)`

SetResources sets Resources field to given value.


### GetWebhook

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetWebhook() AgenticWorkflowWebhook`

GetWebhook returns the Webhook field if non-nil, zero value otherwise.

### GetWebhookOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetWebhookOk() (*AgenticWorkflowWebhook, bool)`

GetWebhookOk returns a tuple with the Webhook field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhook

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetWebhook(v AgenticWorkflowWebhook)`

SetWebhook sets Webhook field to given value.


### GetWebhookAuth

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetWebhookAuth() AgenticWorkflowWebhookAuthResponse`

GetWebhookAuth returns the WebhookAuth field if non-nil, zero value otherwise.

### GetWebhookAuthOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetWebhookAuthOk() (*AgenticWorkflowWebhookAuthResponse, bool)`

GetWebhookAuthOk returns a tuple with the WebhookAuth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookAuth

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetWebhookAuth(v AgenticWorkflowWebhookAuthResponse)`

SetWebhookAuth sets WebhookAuth field to given value.


### GetSchedule

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetSchedule() AgenticWorkflowResponseAllOfSchedule`

GetSchedule returns the Schedule field if non-nil, zero value otherwise.

### GetScheduleOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetScheduleOk() (*AgenticWorkflowResponseAllOfSchedule, bool)`

GetScheduleOk returns a tuple with the Schedule field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSchedule

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetSchedule(v AgenticWorkflowResponseAllOfSchedule)`

SetSchedule sets Schedule field to given value.


### SetScheduleNil

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetScheduleNil(b bool)`

 SetScheduleNil sets the value for Schedule to be an explicit nil

### UnsetSchedule
`func (o *ListServicesByEnvironmentId200ResponseResultsInner) UnsetSchedule()`

UnsetSchedule ensures that no value is present for Schedule, not even an explicit nil
### GetExecutionMode

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetExecutionMode() AgenticWorkflowExecutionMode`

GetExecutionMode returns the ExecutionMode field if non-nil, zero value otherwise.

### GetExecutionModeOk

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) GetExecutionModeOk() (*AgenticWorkflowExecutionMode, bool)`

GetExecutionModeOk returns a tuple with the ExecutionMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExecutionMode

`func (o *ListServicesByEnvironmentId200ResponseResultsInner) SetExecutionMode(v AgenticWorkflowExecutionMode)`

SetExecutionMode sets ExecutionMode field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


