# JobAdvancedSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Warnings** | Pointer to [**[]AdvancedSettingsWarning**](AdvancedSettingsWarning.md) | The keys of a PUT body that name no setting, which the save ignored. Sent only in the 200 of a PUT that ignored keys: absent everywhere else. The API ignores it in a request body, so an answer can be sent back as it is. | [optional] [readonly] 
**BuildTimeoutMaxSec** | Pointer to **int32** | define the max timeout for the build | [optional] 
**BuildCpuMaxInMilli** | Pointer to **int32** | define the max cpu resources (in milli) | [optional] 
**BuildRamMaxInGib** | Pointer to **int32** | define the max ram resources (in gib) | [optional] 
**BuildDisableBuildkitCache** | Pointer to **bool** | disable buildkit registry cache during build | [optional] 
**BuildSkipGitSubmodules** | Pointer to **bool** | skip git submodules update when cloning the repository | [optional] 
**BuildEphemeralStorageInGib** | Pointer to **int32** | Ephemeral storage for the build (in GiB) | [optional] 
**DeploymentTerminationGracePeriodSeconds** | Pointer to **int32** | define how long in seconds an application is supposed to be stopped gracefully | [optional] 
**DeploymentAffinityNodeRequired** | Pointer to **map[string]string** | Set pod placement on specific Kubernetes nodes labels. Its &#x60;karpenter.sh/nodepool&#x60; entry is the service&#39;s &#x60;node_pool&#x60;: prefer that field.  | [optional] 
**JobDeleteTtlSecondsAfterFinished** | Pointer to **NullableInt32** |  | [optional] 
**CronjobConcurrencyPolicy** | Pointer to **string** |  | [optional] 
**CronjobFailedJobsHistoryLimit** | Pointer to **int32** |  | [optional] 
**CronjobSuccessJobsHistoryLimit** | Pointer to **int32** |  | [optional] 
**SecurityServiceAccountName** | Pointer to **string** | Allows you to set an existing Kubernetes service account name  | [optional] 
**SecurityAutomountServiceAccountToken** | Pointer to **bool** | Automount Kubernetes service account token to have access to Kubernetes API from pods  | [optional] 
**SecurityReadOnlyRootFilesystem** | Pointer to **bool** | Mounts the container&#39;s root filesystem as read-only  | [optional] 
**ResourcesOverrideLimitCpuInMilli** | Pointer to **NullableInt32** | The most CPU one instance of the service may use, in millicores (1000 is one vCPU). It must be at least the CPU the service reserves, or -1 to remove the limit: the instance may then use all the CPU of its node. &#x60;null&#x60; (the default): the CPU the service reserves. Setting it needs the cluster setting &#x60;allow_service_cpu_overcommit&#x60; to be true.  | [optional] 
**ResourcesOverrideLimitRamInMib** | Pointer to **NullableInt32** | The most memory one instance of the service may use, in MiB: above it, the instance is killed. It must be at least the memory the service reserves. &#x60;null&#x60; (the default): the memory the service reserves. Setting it needs the cluster setting &#x60;allow_service_ram_overcommit&#x60; to be true.  | [optional] 
**NetworkDnsNdots** | Pointer to **NullableInt32** | The DNS &#x60;ndots&#x60; option of the service&#39;s pods: a name with fewer dots than this is first looked up with the cluster&#39;s search domains appended. A value of 1 saves DNS queries for a service that mostly calls outside domains. &#x60;null&#x60; (the default): the Kubernetes default, 5.  | [optional] 

## Methods

### NewJobAdvancedSettings

`func NewJobAdvancedSettings() *JobAdvancedSettings`

NewJobAdvancedSettings instantiates a new JobAdvancedSettings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewJobAdvancedSettingsWithDefaults

`func NewJobAdvancedSettingsWithDefaults() *JobAdvancedSettings`

NewJobAdvancedSettingsWithDefaults instantiates a new JobAdvancedSettings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetWarnings

`func (o *JobAdvancedSettings) GetWarnings() []AdvancedSettingsWarning`

GetWarnings returns the Warnings field if non-nil, zero value otherwise.

### GetWarningsOk

`func (o *JobAdvancedSettings) GetWarningsOk() (*[]AdvancedSettingsWarning, bool)`

GetWarningsOk returns a tuple with the Warnings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarnings

`func (o *JobAdvancedSettings) SetWarnings(v []AdvancedSettingsWarning)`

SetWarnings sets Warnings field to given value.

### HasWarnings

`func (o *JobAdvancedSettings) HasWarnings() bool`

HasWarnings returns a boolean if a field has been set.

### GetBuildTimeoutMaxSec

`func (o *JobAdvancedSettings) GetBuildTimeoutMaxSec() int32`

GetBuildTimeoutMaxSec returns the BuildTimeoutMaxSec field if non-nil, zero value otherwise.

### GetBuildTimeoutMaxSecOk

`func (o *JobAdvancedSettings) GetBuildTimeoutMaxSecOk() (*int32, bool)`

GetBuildTimeoutMaxSecOk returns a tuple with the BuildTimeoutMaxSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildTimeoutMaxSec

`func (o *JobAdvancedSettings) SetBuildTimeoutMaxSec(v int32)`

SetBuildTimeoutMaxSec sets BuildTimeoutMaxSec field to given value.

### HasBuildTimeoutMaxSec

`func (o *JobAdvancedSettings) HasBuildTimeoutMaxSec() bool`

HasBuildTimeoutMaxSec returns a boolean if a field has been set.

### GetBuildCpuMaxInMilli

`func (o *JobAdvancedSettings) GetBuildCpuMaxInMilli() int32`

GetBuildCpuMaxInMilli returns the BuildCpuMaxInMilli field if non-nil, zero value otherwise.

### GetBuildCpuMaxInMilliOk

`func (o *JobAdvancedSettings) GetBuildCpuMaxInMilliOk() (*int32, bool)`

GetBuildCpuMaxInMilliOk returns a tuple with the BuildCpuMaxInMilli field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildCpuMaxInMilli

`func (o *JobAdvancedSettings) SetBuildCpuMaxInMilli(v int32)`

SetBuildCpuMaxInMilli sets BuildCpuMaxInMilli field to given value.

### HasBuildCpuMaxInMilli

`func (o *JobAdvancedSettings) HasBuildCpuMaxInMilli() bool`

HasBuildCpuMaxInMilli returns a boolean if a field has been set.

### GetBuildRamMaxInGib

`func (o *JobAdvancedSettings) GetBuildRamMaxInGib() int32`

GetBuildRamMaxInGib returns the BuildRamMaxInGib field if non-nil, zero value otherwise.

### GetBuildRamMaxInGibOk

`func (o *JobAdvancedSettings) GetBuildRamMaxInGibOk() (*int32, bool)`

GetBuildRamMaxInGibOk returns a tuple with the BuildRamMaxInGib field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildRamMaxInGib

`func (o *JobAdvancedSettings) SetBuildRamMaxInGib(v int32)`

SetBuildRamMaxInGib sets BuildRamMaxInGib field to given value.

### HasBuildRamMaxInGib

`func (o *JobAdvancedSettings) HasBuildRamMaxInGib() bool`

HasBuildRamMaxInGib returns a boolean if a field has been set.

### GetBuildDisableBuildkitCache

`func (o *JobAdvancedSettings) GetBuildDisableBuildkitCache() bool`

GetBuildDisableBuildkitCache returns the BuildDisableBuildkitCache field if non-nil, zero value otherwise.

### GetBuildDisableBuildkitCacheOk

`func (o *JobAdvancedSettings) GetBuildDisableBuildkitCacheOk() (*bool, bool)`

GetBuildDisableBuildkitCacheOk returns a tuple with the BuildDisableBuildkitCache field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildDisableBuildkitCache

`func (o *JobAdvancedSettings) SetBuildDisableBuildkitCache(v bool)`

SetBuildDisableBuildkitCache sets BuildDisableBuildkitCache field to given value.

### HasBuildDisableBuildkitCache

`func (o *JobAdvancedSettings) HasBuildDisableBuildkitCache() bool`

HasBuildDisableBuildkitCache returns a boolean if a field has been set.

### GetBuildSkipGitSubmodules

`func (o *JobAdvancedSettings) GetBuildSkipGitSubmodules() bool`

GetBuildSkipGitSubmodules returns the BuildSkipGitSubmodules field if non-nil, zero value otherwise.

### GetBuildSkipGitSubmodulesOk

`func (o *JobAdvancedSettings) GetBuildSkipGitSubmodulesOk() (*bool, bool)`

GetBuildSkipGitSubmodulesOk returns a tuple with the BuildSkipGitSubmodules field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildSkipGitSubmodules

`func (o *JobAdvancedSettings) SetBuildSkipGitSubmodules(v bool)`

SetBuildSkipGitSubmodules sets BuildSkipGitSubmodules field to given value.

### HasBuildSkipGitSubmodules

`func (o *JobAdvancedSettings) HasBuildSkipGitSubmodules() bool`

HasBuildSkipGitSubmodules returns a boolean if a field has been set.

### GetBuildEphemeralStorageInGib

`func (o *JobAdvancedSettings) GetBuildEphemeralStorageInGib() int32`

GetBuildEphemeralStorageInGib returns the BuildEphemeralStorageInGib field if non-nil, zero value otherwise.

### GetBuildEphemeralStorageInGibOk

`func (o *JobAdvancedSettings) GetBuildEphemeralStorageInGibOk() (*int32, bool)`

GetBuildEphemeralStorageInGibOk returns a tuple with the BuildEphemeralStorageInGib field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildEphemeralStorageInGib

`func (o *JobAdvancedSettings) SetBuildEphemeralStorageInGib(v int32)`

SetBuildEphemeralStorageInGib sets BuildEphemeralStorageInGib field to given value.

### HasBuildEphemeralStorageInGib

`func (o *JobAdvancedSettings) HasBuildEphemeralStorageInGib() bool`

HasBuildEphemeralStorageInGib returns a boolean if a field has been set.

### GetDeploymentTerminationGracePeriodSeconds

`func (o *JobAdvancedSettings) GetDeploymentTerminationGracePeriodSeconds() int32`

GetDeploymentTerminationGracePeriodSeconds returns the DeploymentTerminationGracePeriodSeconds field if non-nil, zero value otherwise.

### GetDeploymentTerminationGracePeriodSecondsOk

`func (o *JobAdvancedSettings) GetDeploymentTerminationGracePeriodSecondsOk() (*int32, bool)`

GetDeploymentTerminationGracePeriodSecondsOk returns a tuple with the DeploymentTerminationGracePeriodSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentTerminationGracePeriodSeconds

`func (o *JobAdvancedSettings) SetDeploymentTerminationGracePeriodSeconds(v int32)`

SetDeploymentTerminationGracePeriodSeconds sets DeploymentTerminationGracePeriodSeconds field to given value.

### HasDeploymentTerminationGracePeriodSeconds

`func (o *JobAdvancedSettings) HasDeploymentTerminationGracePeriodSeconds() bool`

HasDeploymentTerminationGracePeriodSeconds returns a boolean if a field has been set.

### GetDeploymentAffinityNodeRequired

`func (o *JobAdvancedSettings) GetDeploymentAffinityNodeRequired() map[string]string`

GetDeploymentAffinityNodeRequired returns the DeploymentAffinityNodeRequired field if non-nil, zero value otherwise.

### GetDeploymentAffinityNodeRequiredOk

`func (o *JobAdvancedSettings) GetDeploymentAffinityNodeRequiredOk() (*map[string]string, bool)`

GetDeploymentAffinityNodeRequiredOk returns a tuple with the DeploymentAffinityNodeRequired field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentAffinityNodeRequired

`func (o *JobAdvancedSettings) SetDeploymentAffinityNodeRequired(v map[string]string)`

SetDeploymentAffinityNodeRequired sets DeploymentAffinityNodeRequired field to given value.

### HasDeploymentAffinityNodeRequired

`func (o *JobAdvancedSettings) HasDeploymentAffinityNodeRequired() bool`

HasDeploymentAffinityNodeRequired returns a boolean if a field has been set.

### GetJobDeleteTtlSecondsAfterFinished

`func (o *JobAdvancedSettings) GetJobDeleteTtlSecondsAfterFinished() int32`

GetJobDeleteTtlSecondsAfterFinished returns the JobDeleteTtlSecondsAfterFinished field if non-nil, zero value otherwise.

### GetJobDeleteTtlSecondsAfterFinishedOk

`func (o *JobAdvancedSettings) GetJobDeleteTtlSecondsAfterFinishedOk() (*int32, bool)`

GetJobDeleteTtlSecondsAfterFinishedOk returns a tuple with the JobDeleteTtlSecondsAfterFinished field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJobDeleteTtlSecondsAfterFinished

`func (o *JobAdvancedSettings) SetJobDeleteTtlSecondsAfterFinished(v int32)`

SetJobDeleteTtlSecondsAfterFinished sets JobDeleteTtlSecondsAfterFinished field to given value.

### HasJobDeleteTtlSecondsAfterFinished

`func (o *JobAdvancedSettings) HasJobDeleteTtlSecondsAfterFinished() bool`

HasJobDeleteTtlSecondsAfterFinished returns a boolean if a field has been set.

### SetJobDeleteTtlSecondsAfterFinishedNil

`func (o *JobAdvancedSettings) SetJobDeleteTtlSecondsAfterFinishedNil(b bool)`

 SetJobDeleteTtlSecondsAfterFinishedNil sets the value for JobDeleteTtlSecondsAfterFinished to be an explicit nil

### UnsetJobDeleteTtlSecondsAfterFinished
`func (o *JobAdvancedSettings) UnsetJobDeleteTtlSecondsAfterFinished()`

UnsetJobDeleteTtlSecondsAfterFinished ensures that no value is present for JobDeleteTtlSecondsAfterFinished, not even an explicit nil
### GetCronjobConcurrencyPolicy

`func (o *JobAdvancedSettings) GetCronjobConcurrencyPolicy() string`

GetCronjobConcurrencyPolicy returns the CronjobConcurrencyPolicy field if non-nil, zero value otherwise.

### GetCronjobConcurrencyPolicyOk

`func (o *JobAdvancedSettings) GetCronjobConcurrencyPolicyOk() (*string, bool)`

GetCronjobConcurrencyPolicyOk returns a tuple with the CronjobConcurrencyPolicy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCronjobConcurrencyPolicy

`func (o *JobAdvancedSettings) SetCronjobConcurrencyPolicy(v string)`

SetCronjobConcurrencyPolicy sets CronjobConcurrencyPolicy field to given value.

### HasCronjobConcurrencyPolicy

`func (o *JobAdvancedSettings) HasCronjobConcurrencyPolicy() bool`

HasCronjobConcurrencyPolicy returns a boolean if a field has been set.

### GetCronjobFailedJobsHistoryLimit

`func (o *JobAdvancedSettings) GetCronjobFailedJobsHistoryLimit() int32`

GetCronjobFailedJobsHistoryLimit returns the CronjobFailedJobsHistoryLimit field if non-nil, zero value otherwise.

### GetCronjobFailedJobsHistoryLimitOk

`func (o *JobAdvancedSettings) GetCronjobFailedJobsHistoryLimitOk() (*int32, bool)`

GetCronjobFailedJobsHistoryLimitOk returns a tuple with the CronjobFailedJobsHistoryLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCronjobFailedJobsHistoryLimit

`func (o *JobAdvancedSettings) SetCronjobFailedJobsHistoryLimit(v int32)`

SetCronjobFailedJobsHistoryLimit sets CronjobFailedJobsHistoryLimit field to given value.

### HasCronjobFailedJobsHistoryLimit

`func (o *JobAdvancedSettings) HasCronjobFailedJobsHistoryLimit() bool`

HasCronjobFailedJobsHistoryLimit returns a boolean if a field has been set.

### GetCronjobSuccessJobsHistoryLimit

`func (o *JobAdvancedSettings) GetCronjobSuccessJobsHistoryLimit() int32`

GetCronjobSuccessJobsHistoryLimit returns the CronjobSuccessJobsHistoryLimit field if non-nil, zero value otherwise.

### GetCronjobSuccessJobsHistoryLimitOk

`func (o *JobAdvancedSettings) GetCronjobSuccessJobsHistoryLimitOk() (*int32, bool)`

GetCronjobSuccessJobsHistoryLimitOk returns a tuple with the CronjobSuccessJobsHistoryLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCronjobSuccessJobsHistoryLimit

`func (o *JobAdvancedSettings) SetCronjobSuccessJobsHistoryLimit(v int32)`

SetCronjobSuccessJobsHistoryLimit sets CronjobSuccessJobsHistoryLimit field to given value.

### HasCronjobSuccessJobsHistoryLimit

`func (o *JobAdvancedSettings) HasCronjobSuccessJobsHistoryLimit() bool`

HasCronjobSuccessJobsHistoryLimit returns a boolean if a field has been set.

### GetSecurityServiceAccountName

`func (o *JobAdvancedSettings) GetSecurityServiceAccountName() string`

GetSecurityServiceAccountName returns the SecurityServiceAccountName field if non-nil, zero value otherwise.

### GetSecurityServiceAccountNameOk

`func (o *JobAdvancedSettings) GetSecurityServiceAccountNameOk() (*string, bool)`

GetSecurityServiceAccountNameOk returns a tuple with the SecurityServiceAccountName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecurityServiceAccountName

`func (o *JobAdvancedSettings) SetSecurityServiceAccountName(v string)`

SetSecurityServiceAccountName sets SecurityServiceAccountName field to given value.

### HasSecurityServiceAccountName

`func (o *JobAdvancedSettings) HasSecurityServiceAccountName() bool`

HasSecurityServiceAccountName returns a boolean if a field has been set.

### GetSecurityAutomountServiceAccountToken

`func (o *JobAdvancedSettings) GetSecurityAutomountServiceAccountToken() bool`

GetSecurityAutomountServiceAccountToken returns the SecurityAutomountServiceAccountToken field if non-nil, zero value otherwise.

### GetSecurityAutomountServiceAccountTokenOk

`func (o *JobAdvancedSettings) GetSecurityAutomountServiceAccountTokenOk() (*bool, bool)`

GetSecurityAutomountServiceAccountTokenOk returns a tuple with the SecurityAutomountServiceAccountToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecurityAutomountServiceAccountToken

`func (o *JobAdvancedSettings) SetSecurityAutomountServiceAccountToken(v bool)`

SetSecurityAutomountServiceAccountToken sets SecurityAutomountServiceAccountToken field to given value.

### HasSecurityAutomountServiceAccountToken

`func (o *JobAdvancedSettings) HasSecurityAutomountServiceAccountToken() bool`

HasSecurityAutomountServiceAccountToken returns a boolean if a field has been set.

### GetSecurityReadOnlyRootFilesystem

`func (o *JobAdvancedSettings) GetSecurityReadOnlyRootFilesystem() bool`

GetSecurityReadOnlyRootFilesystem returns the SecurityReadOnlyRootFilesystem field if non-nil, zero value otherwise.

### GetSecurityReadOnlyRootFilesystemOk

`func (o *JobAdvancedSettings) GetSecurityReadOnlyRootFilesystemOk() (*bool, bool)`

GetSecurityReadOnlyRootFilesystemOk returns a tuple with the SecurityReadOnlyRootFilesystem field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecurityReadOnlyRootFilesystem

`func (o *JobAdvancedSettings) SetSecurityReadOnlyRootFilesystem(v bool)`

SetSecurityReadOnlyRootFilesystem sets SecurityReadOnlyRootFilesystem field to given value.

### HasSecurityReadOnlyRootFilesystem

`func (o *JobAdvancedSettings) HasSecurityReadOnlyRootFilesystem() bool`

HasSecurityReadOnlyRootFilesystem returns a boolean if a field has been set.

### GetResourcesOverrideLimitCpuInMilli

`func (o *JobAdvancedSettings) GetResourcesOverrideLimitCpuInMilli() int32`

GetResourcesOverrideLimitCpuInMilli returns the ResourcesOverrideLimitCpuInMilli field if non-nil, zero value otherwise.

### GetResourcesOverrideLimitCpuInMilliOk

`func (o *JobAdvancedSettings) GetResourcesOverrideLimitCpuInMilliOk() (*int32, bool)`

GetResourcesOverrideLimitCpuInMilliOk returns a tuple with the ResourcesOverrideLimitCpuInMilli field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourcesOverrideLimitCpuInMilli

`func (o *JobAdvancedSettings) SetResourcesOverrideLimitCpuInMilli(v int32)`

SetResourcesOverrideLimitCpuInMilli sets ResourcesOverrideLimitCpuInMilli field to given value.

### HasResourcesOverrideLimitCpuInMilli

`func (o *JobAdvancedSettings) HasResourcesOverrideLimitCpuInMilli() bool`

HasResourcesOverrideLimitCpuInMilli returns a boolean if a field has been set.

### SetResourcesOverrideLimitCpuInMilliNil

`func (o *JobAdvancedSettings) SetResourcesOverrideLimitCpuInMilliNil(b bool)`

 SetResourcesOverrideLimitCpuInMilliNil sets the value for ResourcesOverrideLimitCpuInMilli to be an explicit nil

### UnsetResourcesOverrideLimitCpuInMilli
`func (o *JobAdvancedSettings) UnsetResourcesOverrideLimitCpuInMilli()`

UnsetResourcesOverrideLimitCpuInMilli ensures that no value is present for ResourcesOverrideLimitCpuInMilli, not even an explicit nil
### GetResourcesOverrideLimitRamInMib

`func (o *JobAdvancedSettings) GetResourcesOverrideLimitRamInMib() int32`

GetResourcesOverrideLimitRamInMib returns the ResourcesOverrideLimitRamInMib field if non-nil, zero value otherwise.

### GetResourcesOverrideLimitRamInMibOk

`func (o *JobAdvancedSettings) GetResourcesOverrideLimitRamInMibOk() (*int32, bool)`

GetResourcesOverrideLimitRamInMibOk returns a tuple with the ResourcesOverrideLimitRamInMib field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourcesOverrideLimitRamInMib

`func (o *JobAdvancedSettings) SetResourcesOverrideLimitRamInMib(v int32)`

SetResourcesOverrideLimitRamInMib sets ResourcesOverrideLimitRamInMib field to given value.

### HasResourcesOverrideLimitRamInMib

`func (o *JobAdvancedSettings) HasResourcesOverrideLimitRamInMib() bool`

HasResourcesOverrideLimitRamInMib returns a boolean if a field has been set.

### SetResourcesOverrideLimitRamInMibNil

`func (o *JobAdvancedSettings) SetResourcesOverrideLimitRamInMibNil(b bool)`

 SetResourcesOverrideLimitRamInMibNil sets the value for ResourcesOverrideLimitRamInMib to be an explicit nil

### UnsetResourcesOverrideLimitRamInMib
`func (o *JobAdvancedSettings) UnsetResourcesOverrideLimitRamInMib()`

UnsetResourcesOverrideLimitRamInMib ensures that no value is present for ResourcesOverrideLimitRamInMib, not even an explicit nil
### GetNetworkDnsNdots

`func (o *JobAdvancedSettings) GetNetworkDnsNdots() int32`

GetNetworkDnsNdots returns the NetworkDnsNdots field if non-nil, zero value otherwise.

### GetNetworkDnsNdotsOk

`func (o *JobAdvancedSettings) GetNetworkDnsNdotsOk() (*int32, bool)`

GetNetworkDnsNdotsOk returns a tuple with the NetworkDnsNdots field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkDnsNdots

`func (o *JobAdvancedSettings) SetNetworkDnsNdots(v int32)`

SetNetworkDnsNdots sets NetworkDnsNdots field to given value.

### HasNetworkDnsNdots

`func (o *JobAdvancedSettings) HasNetworkDnsNdots() bool`

HasNetworkDnsNdots returns a boolean if a field has been set.

### SetNetworkDnsNdotsNil

`func (o *JobAdvancedSettings) SetNetworkDnsNdotsNil(b bool)`

 SetNetworkDnsNdotsNil sets the value for NetworkDnsNdots to be an explicit nil

### UnsetNetworkDnsNdots
`func (o *JobAdvancedSettings) UnsetNetworkDnsNdots()`

UnsetNetworkDnsNdots ensures that no value is present for NetworkDnsNdots, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


