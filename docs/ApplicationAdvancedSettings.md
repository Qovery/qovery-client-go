# ApplicationAdvancedSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DeploymentCustomDomainCheckEnabled** | Pointer to **bool** | disable custom domain check when deploying an application | [optional] 
**DeploymentTerminationGracePeriodSeconds** | Pointer to **int32** | define how long in seconds an application is supposed to be stopped gracefully | [optional] 
**DeploymentAffinityNodeRequired** | Pointer to **map[string]string** | Set pod placement on specific Kubernetes nodes labels. Its &#x60;karpenter.sh/nodepool&#x60; entry is the service&#39;s &#x60;node_pool&#x60;: prefer that field.  | [optional] 
**DeploymentAntiaffinityPod** | Pointer to **string** | Define how you want pods affinity to behave: * &#x60;Preferred&#x60; allows, but does not require, pods of a given service are not co-located (or co-hosted) on a single node * &#x60;Required&#x60; ensures that the pods of a given service are not co-located (or co-hosted) on a single node (safer in term of availability but can be expensive depending on the number of replicas) * &#x60;None&#x60; sets no anti-affinity, so pods of a given service can be packed on the same node  | [optional] 
**DeploymentTopologySpreadZone** | Pointer to **string** | Define how you want pods to be spread across availability zones: * &#x60;Disabled&#x60; no topology spread constraints are applied * &#x60;ScheduleAnyway&#x60; pods are spread across zones on a best-effort basis (soft constraint) * &#x60;DoNotSchedule&#x60; pods must be evenly spread across zones with a maxSkew of 1 (hard constraint)  | [optional] 
**DeploymentLifecyclePostStartExecCommand** | Pointer to **[]string** | Allows you to run a command after the application is started. The command should be a shell command or script. | [optional] 
**DeploymentLifecyclePreStopExecCommand** | Pointer to **[]string** | Allows you to run a command before the application is stopped. The command should be a shell command or script. Qovery requires the sh shell by default and sets a sleep of 15 seconds to let Nginx update its config. Avoiding error codes returned during a rolling update. | [optional] 
**DeploymentUpdateStrategyType** | Pointer to **string** | * &#x60;RollingUpdate&#x60; gracefully rollout new versions, and automatically rollback if the new version fails to start * &#x60;Recreate&#x60; stop all current versions and create new ones once all old ones have been shutdown  | [optional] 
**DeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent** | Pointer to **int32** | Define the percentage of a maximum number of pods that can be unavailable during the update process | [optional] 
**DeploymentUpdateStrategyRollingUpdateMaxSurgePercent** | Pointer to **int32** | Define the percentage of the maximum number of pods that can be created over the desired number of pods | [optional] 
**BuildTimeoutMaxSec** | Pointer to **int32** |  | [optional] 
**BuildCpuMaxInMilli** | Pointer to **int32** | define the max cpu resources (in milli) | [optional] 
**BuildRamMaxInGib** | Pointer to **int32** | define the max ram resources (in gib) | [optional] 
**BuildDisableBuildkitCache** | Pointer to **bool** | disable buildkit registry cache during build | [optional] 
**BuildSkipGitSubmodules** | Pointer to **bool** | skip git submodules update when cloning the repository | [optional] 
**BuildEphemeralStorageInGib** | Pointer to **int32** | Ephemeral storage for the build (in GiB) | [optional] 
**NetworkIngressProxyBodySizeMb** | Pointer to **int32** |  | [optional] 
**NetworkIngressForceSslRedirect** | Pointer to **bool** | When using SSL offloading outside of cluster, you can enforce a redirect to HTTPS even when there is no TLS certificate available | [optional] 
**NetworkIngressEnableCors** | Pointer to **bool** |  | [optional] 
**NetworkIngressCorsAllowOrigin** | Pointer to **string** |  | [optional] 
**NetworkIngressCorsAllowMethods** | Pointer to **string** |  | [optional] 
**NetworkIngressCorsAllowHeaders** | Pointer to **string** |  | [optional] 
**NetworkIngressProxyBufferSizeKb** | Pointer to **int32** | header buffer size used while reading response header from upstream | [optional] 
**NetworkIngressKeepaliveTimeSeconds** | Pointer to **int32** | Limits the maximum time (in seconds) during which requests can be processed through one keepalive connection | [optional] 
**NetworkIngressKeepaliveTimeoutSeconds** | Pointer to **int32** | Sets a timeout (in seconds) during which an idle keepalive connection to an upstream server will stay open. | [optional] 
**NetworkIngressSendTimeoutSeconds** | Pointer to **int32** | Sets a timeout (in seconds) for transmitting a response to the client | [optional] 
**NetworkIngressProxyConnectTimeoutSeconds** | Pointer to **int32** | Sets a timeout (in seconds) for establishing a connection to a proxied server | [optional] 
**NetworkIngressProxySendTimeoutSeconds** | Pointer to **int32** | Sets a timeout (in seconds) for transmitting a request to the proxied server | [optional] 
**NetworkIngressProxyReadTimeoutSeconds** | Pointer to **int32** | Sets a timeout (in seconds) for reading a response from the proxied server | [optional] 
**NetworkIngressProxyBuffering** | Pointer to **string** | Allows to enable or disable nginx &#x60;proxy-request-buffering&#x60; | [optional] 
**NetworkIngressWhitelistSourceRange** | Pointer to **string** | list of source ranges to allow access to ingress proxy.  This property can be used to whitelist source IP ranges for ingress proxy. The value is a comma separated list of CIDRs, e.g. 10.0.0.0/24,172.10.0.1 To allow all source ranges, set 0.0.0.0/0.  | [optional] 
**NetworkIngressDenylistSourceRange** | Pointer to **string** | list of source ranges to deny access to ingress proxy.  This property can be used to blacklist source IP ranges for ingress proxy. The value is a comma separated list of CIDRs, e.g. 10.0.0.0/24,172.10.0.1  | [optional] 
**NetworkIngressBasicAuthEnvVar** | Pointer to **string** | Set the name of an environment variable to use as a basic authentication (&#x60;login:crypted_password&#x60;) from &#x60;htpasswd&#x60; command.  | [optional] 
**NetworkIngressEnableStickySession** | Pointer to **bool** | Enable the load balancer to bind a user&#39;s session to a specific target. This ensures that all requests from the user during the session are sent to the same target  | [optional] 
**NetworkIngressGrpcSendTimeoutSeconds** | Pointer to **int32** | Sets a timeout (in seconds) for transmitting a request to the grpc server | [optional] 
**NetworkIngressGrpcReadTimeoutSeconds** | Pointer to **int32** | Sets a timeout (in seconds) for transmitting a request to the grpc server | [optional] 
**NetworkIngressExtraHeaders** | Pointer to **string** | Allows to define response headers | [optional] 
**NetworkGatewayApiHttpRequestTimeoutSeconds** | Pointer to **NullableInt32** | Sets a timeout (in seconds) for requests proxied through the Gateway API route. | [optional] 
**NetworkGatewayApiHttpConnectionIdleTimeoutSeconds** | Pointer to **NullableInt32** | Sets the idle timeout (in seconds) for HTTP connections proxied through the Gateway API route. | [optional] 
**NetworkGatewayApiRetryNumRetries** | Pointer to **NullableInt32** | Sets the number of retry attempts for requests proxied through the Gateway API route. | [optional] 
**NetworkGatewayApiRetryRetryOn** | Pointer to **NullableString** | Comma-separated retry triggers (for example connect-failure,reset,refused-stream,retriable-status-codes) for requests proxied through the Gateway API route. | [optional] 
**NetworkGatewayApiRetryHttpStatusCodes** | Pointer to **NullableString** | Comma-separated HTTP status codes (100..599) retried when retry_on includes retriable-status-codes. | [optional] 
**NetworkGatewayApiRetryPerTryTimeoutSeconds** | Pointer to **NullableInt32** | Sets the timeout (in seconds) applied to each retry attempt for requests proxied through the Gateway API route. | [optional] 
**HpaCpuAverageUtilizationPercent** | Pointer to **int32** | Percentage value of cpu usage at which point pods should scale up. | [optional] 
**HpaMemoryAverageUtilizationPercent** | Pointer to **NullableInt32** | Percentage value of memory usage at which point pods should scale up. | [optional] 
**SecurityServiceAccountName** | Pointer to **string** | Allows you to set an existing Kubernetes service account name  | [optional] 
**SecurityAutomountServiceAccountToken** | Pointer to **bool** | Automount Kubernetes service account token to have access to Kubernetes API from pods  | [optional] 
**SecurityReadOnlyRootFilesystem** | Pointer to **bool** | Mounts the container&#39;s root filesystem as read-only  | [optional] 

## Methods

### NewApplicationAdvancedSettings

`func NewApplicationAdvancedSettings() *ApplicationAdvancedSettings`

NewApplicationAdvancedSettings instantiates a new ApplicationAdvancedSettings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApplicationAdvancedSettingsWithDefaults

`func NewApplicationAdvancedSettingsWithDefaults() *ApplicationAdvancedSettings`

NewApplicationAdvancedSettingsWithDefaults instantiates a new ApplicationAdvancedSettings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDeploymentCustomDomainCheckEnabled

`func (o *ApplicationAdvancedSettings) GetDeploymentCustomDomainCheckEnabled() bool`

GetDeploymentCustomDomainCheckEnabled returns the DeploymentCustomDomainCheckEnabled field if non-nil, zero value otherwise.

### GetDeploymentCustomDomainCheckEnabledOk

`func (o *ApplicationAdvancedSettings) GetDeploymentCustomDomainCheckEnabledOk() (*bool, bool)`

GetDeploymentCustomDomainCheckEnabledOk returns a tuple with the DeploymentCustomDomainCheckEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentCustomDomainCheckEnabled

`func (o *ApplicationAdvancedSettings) SetDeploymentCustomDomainCheckEnabled(v bool)`

SetDeploymentCustomDomainCheckEnabled sets DeploymentCustomDomainCheckEnabled field to given value.

### HasDeploymentCustomDomainCheckEnabled

`func (o *ApplicationAdvancedSettings) HasDeploymentCustomDomainCheckEnabled() bool`

HasDeploymentCustomDomainCheckEnabled returns a boolean if a field has been set.

### GetDeploymentTerminationGracePeriodSeconds

`func (o *ApplicationAdvancedSettings) GetDeploymentTerminationGracePeriodSeconds() int32`

GetDeploymentTerminationGracePeriodSeconds returns the DeploymentTerminationGracePeriodSeconds field if non-nil, zero value otherwise.

### GetDeploymentTerminationGracePeriodSecondsOk

`func (o *ApplicationAdvancedSettings) GetDeploymentTerminationGracePeriodSecondsOk() (*int32, bool)`

GetDeploymentTerminationGracePeriodSecondsOk returns a tuple with the DeploymentTerminationGracePeriodSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentTerminationGracePeriodSeconds

`func (o *ApplicationAdvancedSettings) SetDeploymentTerminationGracePeriodSeconds(v int32)`

SetDeploymentTerminationGracePeriodSeconds sets DeploymentTerminationGracePeriodSeconds field to given value.

### HasDeploymentTerminationGracePeriodSeconds

`func (o *ApplicationAdvancedSettings) HasDeploymentTerminationGracePeriodSeconds() bool`

HasDeploymentTerminationGracePeriodSeconds returns a boolean if a field has been set.

### GetDeploymentAffinityNodeRequired

`func (o *ApplicationAdvancedSettings) GetDeploymentAffinityNodeRequired() map[string]string`

GetDeploymentAffinityNodeRequired returns the DeploymentAffinityNodeRequired field if non-nil, zero value otherwise.

### GetDeploymentAffinityNodeRequiredOk

`func (o *ApplicationAdvancedSettings) GetDeploymentAffinityNodeRequiredOk() (*map[string]string, bool)`

GetDeploymentAffinityNodeRequiredOk returns a tuple with the DeploymentAffinityNodeRequired field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentAffinityNodeRequired

`func (o *ApplicationAdvancedSettings) SetDeploymentAffinityNodeRequired(v map[string]string)`

SetDeploymentAffinityNodeRequired sets DeploymentAffinityNodeRequired field to given value.

### HasDeploymentAffinityNodeRequired

`func (o *ApplicationAdvancedSettings) HasDeploymentAffinityNodeRequired() bool`

HasDeploymentAffinityNodeRequired returns a boolean if a field has been set.

### GetDeploymentAntiaffinityPod

`func (o *ApplicationAdvancedSettings) GetDeploymentAntiaffinityPod() string`

GetDeploymentAntiaffinityPod returns the DeploymentAntiaffinityPod field if non-nil, zero value otherwise.

### GetDeploymentAntiaffinityPodOk

`func (o *ApplicationAdvancedSettings) GetDeploymentAntiaffinityPodOk() (*string, bool)`

GetDeploymentAntiaffinityPodOk returns a tuple with the DeploymentAntiaffinityPod field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentAntiaffinityPod

`func (o *ApplicationAdvancedSettings) SetDeploymentAntiaffinityPod(v string)`

SetDeploymentAntiaffinityPod sets DeploymentAntiaffinityPod field to given value.

### HasDeploymentAntiaffinityPod

`func (o *ApplicationAdvancedSettings) HasDeploymentAntiaffinityPod() bool`

HasDeploymentAntiaffinityPod returns a boolean if a field has been set.

### GetDeploymentTopologySpreadZone

`func (o *ApplicationAdvancedSettings) GetDeploymentTopologySpreadZone() string`

GetDeploymentTopologySpreadZone returns the DeploymentTopologySpreadZone field if non-nil, zero value otherwise.

### GetDeploymentTopologySpreadZoneOk

`func (o *ApplicationAdvancedSettings) GetDeploymentTopologySpreadZoneOk() (*string, bool)`

GetDeploymentTopologySpreadZoneOk returns a tuple with the DeploymentTopologySpreadZone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentTopologySpreadZone

`func (o *ApplicationAdvancedSettings) SetDeploymentTopologySpreadZone(v string)`

SetDeploymentTopologySpreadZone sets DeploymentTopologySpreadZone field to given value.

### HasDeploymentTopologySpreadZone

`func (o *ApplicationAdvancedSettings) HasDeploymentTopologySpreadZone() bool`

HasDeploymentTopologySpreadZone returns a boolean if a field has been set.

### GetDeploymentLifecyclePostStartExecCommand

`func (o *ApplicationAdvancedSettings) GetDeploymentLifecyclePostStartExecCommand() []string`

GetDeploymentLifecyclePostStartExecCommand returns the DeploymentLifecyclePostStartExecCommand field if non-nil, zero value otherwise.

### GetDeploymentLifecyclePostStartExecCommandOk

`func (o *ApplicationAdvancedSettings) GetDeploymentLifecyclePostStartExecCommandOk() (*[]string, bool)`

GetDeploymentLifecyclePostStartExecCommandOk returns a tuple with the DeploymentLifecyclePostStartExecCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentLifecyclePostStartExecCommand

`func (o *ApplicationAdvancedSettings) SetDeploymentLifecyclePostStartExecCommand(v []string)`

SetDeploymentLifecyclePostStartExecCommand sets DeploymentLifecyclePostStartExecCommand field to given value.

### HasDeploymentLifecyclePostStartExecCommand

`func (o *ApplicationAdvancedSettings) HasDeploymentLifecyclePostStartExecCommand() bool`

HasDeploymentLifecyclePostStartExecCommand returns a boolean if a field has been set.

### GetDeploymentLifecyclePreStopExecCommand

`func (o *ApplicationAdvancedSettings) GetDeploymentLifecyclePreStopExecCommand() []string`

GetDeploymentLifecyclePreStopExecCommand returns the DeploymentLifecyclePreStopExecCommand field if non-nil, zero value otherwise.

### GetDeploymentLifecyclePreStopExecCommandOk

`func (o *ApplicationAdvancedSettings) GetDeploymentLifecyclePreStopExecCommandOk() (*[]string, bool)`

GetDeploymentLifecyclePreStopExecCommandOk returns a tuple with the DeploymentLifecyclePreStopExecCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentLifecyclePreStopExecCommand

`func (o *ApplicationAdvancedSettings) SetDeploymentLifecyclePreStopExecCommand(v []string)`

SetDeploymentLifecyclePreStopExecCommand sets DeploymentLifecyclePreStopExecCommand field to given value.

### HasDeploymentLifecyclePreStopExecCommand

`func (o *ApplicationAdvancedSettings) HasDeploymentLifecyclePreStopExecCommand() bool`

HasDeploymentLifecyclePreStopExecCommand returns a boolean if a field has been set.

### GetDeploymentUpdateStrategyType

`func (o *ApplicationAdvancedSettings) GetDeploymentUpdateStrategyType() string`

GetDeploymentUpdateStrategyType returns the DeploymentUpdateStrategyType field if non-nil, zero value otherwise.

### GetDeploymentUpdateStrategyTypeOk

`func (o *ApplicationAdvancedSettings) GetDeploymentUpdateStrategyTypeOk() (*string, bool)`

GetDeploymentUpdateStrategyTypeOk returns a tuple with the DeploymentUpdateStrategyType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentUpdateStrategyType

`func (o *ApplicationAdvancedSettings) SetDeploymentUpdateStrategyType(v string)`

SetDeploymentUpdateStrategyType sets DeploymentUpdateStrategyType field to given value.

### HasDeploymentUpdateStrategyType

`func (o *ApplicationAdvancedSettings) HasDeploymentUpdateStrategyType() bool`

HasDeploymentUpdateStrategyType returns a boolean if a field has been set.

### GetDeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent

`func (o *ApplicationAdvancedSettings) GetDeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent() int32`

GetDeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent returns the DeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent field if non-nil, zero value otherwise.

### GetDeploymentUpdateStrategyRollingUpdateMaxUnavailablePercentOk

`func (o *ApplicationAdvancedSettings) GetDeploymentUpdateStrategyRollingUpdateMaxUnavailablePercentOk() (*int32, bool)`

GetDeploymentUpdateStrategyRollingUpdateMaxUnavailablePercentOk returns a tuple with the DeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent

`func (o *ApplicationAdvancedSettings) SetDeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent(v int32)`

SetDeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent sets DeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent field to given value.

### HasDeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent

`func (o *ApplicationAdvancedSettings) HasDeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent() bool`

HasDeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent returns a boolean if a field has been set.

### GetDeploymentUpdateStrategyRollingUpdateMaxSurgePercent

`func (o *ApplicationAdvancedSettings) GetDeploymentUpdateStrategyRollingUpdateMaxSurgePercent() int32`

GetDeploymentUpdateStrategyRollingUpdateMaxSurgePercent returns the DeploymentUpdateStrategyRollingUpdateMaxSurgePercent field if non-nil, zero value otherwise.

### GetDeploymentUpdateStrategyRollingUpdateMaxSurgePercentOk

`func (o *ApplicationAdvancedSettings) GetDeploymentUpdateStrategyRollingUpdateMaxSurgePercentOk() (*int32, bool)`

GetDeploymentUpdateStrategyRollingUpdateMaxSurgePercentOk returns a tuple with the DeploymentUpdateStrategyRollingUpdateMaxSurgePercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentUpdateStrategyRollingUpdateMaxSurgePercent

`func (o *ApplicationAdvancedSettings) SetDeploymentUpdateStrategyRollingUpdateMaxSurgePercent(v int32)`

SetDeploymentUpdateStrategyRollingUpdateMaxSurgePercent sets DeploymentUpdateStrategyRollingUpdateMaxSurgePercent field to given value.

### HasDeploymentUpdateStrategyRollingUpdateMaxSurgePercent

`func (o *ApplicationAdvancedSettings) HasDeploymentUpdateStrategyRollingUpdateMaxSurgePercent() bool`

HasDeploymentUpdateStrategyRollingUpdateMaxSurgePercent returns a boolean if a field has been set.

### GetBuildTimeoutMaxSec

`func (o *ApplicationAdvancedSettings) GetBuildTimeoutMaxSec() int32`

GetBuildTimeoutMaxSec returns the BuildTimeoutMaxSec field if non-nil, zero value otherwise.

### GetBuildTimeoutMaxSecOk

`func (o *ApplicationAdvancedSettings) GetBuildTimeoutMaxSecOk() (*int32, bool)`

GetBuildTimeoutMaxSecOk returns a tuple with the BuildTimeoutMaxSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildTimeoutMaxSec

`func (o *ApplicationAdvancedSettings) SetBuildTimeoutMaxSec(v int32)`

SetBuildTimeoutMaxSec sets BuildTimeoutMaxSec field to given value.

### HasBuildTimeoutMaxSec

`func (o *ApplicationAdvancedSettings) HasBuildTimeoutMaxSec() bool`

HasBuildTimeoutMaxSec returns a boolean if a field has been set.

### GetBuildCpuMaxInMilli

`func (o *ApplicationAdvancedSettings) GetBuildCpuMaxInMilli() int32`

GetBuildCpuMaxInMilli returns the BuildCpuMaxInMilli field if non-nil, zero value otherwise.

### GetBuildCpuMaxInMilliOk

`func (o *ApplicationAdvancedSettings) GetBuildCpuMaxInMilliOk() (*int32, bool)`

GetBuildCpuMaxInMilliOk returns a tuple with the BuildCpuMaxInMilli field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildCpuMaxInMilli

`func (o *ApplicationAdvancedSettings) SetBuildCpuMaxInMilli(v int32)`

SetBuildCpuMaxInMilli sets BuildCpuMaxInMilli field to given value.

### HasBuildCpuMaxInMilli

`func (o *ApplicationAdvancedSettings) HasBuildCpuMaxInMilli() bool`

HasBuildCpuMaxInMilli returns a boolean if a field has been set.

### GetBuildRamMaxInGib

`func (o *ApplicationAdvancedSettings) GetBuildRamMaxInGib() int32`

GetBuildRamMaxInGib returns the BuildRamMaxInGib field if non-nil, zero value otherwise.

### GetBuildRamMaxInGibOk

`func (o *ApplicationAdvancedSettings) GetBuildRamMaxInGibOk() (*int32, bool)`

GetBuildRamMaxInGibOk returns a tuple with the BuildRamMaxInGib field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildRamMaxInGib

`func (o *ApplicationAdvancedSettings) SetBuildRamMaxInGib(v int32)`

SetBuildRamMaxInGib sets BuildRamMaxInGib field to given value.

### HasBuildRamMaxInGib

`func (o *ApplicationAdvancedSettings) HasBuildRamMaxInGib() bool`

HasBuildRamMaxInGib returns a boolean if a field has been set.

### GetBuildDisableBuildkitCache

`func (o *ApplicationAdvancedSettings) GetBuildDisableBuildkitCache() bool`

GetBuildDisableBuildkitCache returns the BuildDisableBuildkitCache field if non-nil, zero value otherwise.

### GetBuildDisableBuildkitCacheOk

`func (o *ApplicationAdvancedSettings) GetBuildDisableBuildkitCacheOk() (*bool, bool)`

GetBuildDisableBuildkitCacheOk returns a tuple with the BuildDisableBuildkitCache field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildDisableBuildkitCache

`func (o *ApplicationAdvancedSettings) SetBuildDisableBuildkitCache(v bool)`

SetBuildDisableBuildkitCache sets BuildDisableBuildkitCache field to given value.

### HasBuildDisableBuildkitCache

`func (o *ApplicationAdvancedSettings) HasBuildDisableBuildkitCache() bool`

HasBuildDisableBuildkitCache returns a boolean if a field has been set.

### GetBuildSkipGitSubmodules

`func (o *ApplicationAdvancedSettings) GetBuildSkipGitSubmodules() bool`

GetBuildSkipGitSubmodules returns the BuildSkipGitSubmodules field if non-nil, zero value otherwise.

### GetBuildSkipGitSubmodulesOk

`func (o *ApplicationAdvancedSettings) GetBuildSkipGitSubmodulesOk() (*bool, bool)`

GetBuildSkipGitSubmodulesOk returns a tuple with the BuildSkipGitSubmodules field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildSkipGitSubmodules

`func (o *ApplicationAdvancedSettings) SetBuildSkipGitSubmodules(v bool)`

SetBuildSkipGitSubmodules sets BuildSkipGitSubmodules field to given value.

### HasBuildSkipGitSubmodules

`func (o *ApplicationAdvancedSettings) HasBuildSkipGitSubmodules() bool`

HasBuildSkipGitSubmodules returns a boolean if a field has been set.

### GetBuildEphemeralStorageInGib

`func (o *ApplicationAdvancedSettings) GetBuildEphemeralStorageInGib() int32`

GetBuildEphemeralStorageInGib returns the BuildEphemeralStorageInGib field if non-nil, zero value otherwise.

### GetBuildEphemeralStorageInGibOk

`func (o *ApplicationAdvancedSettings) GetBuildEphemeralStorageInGibOk() (*int32, bool)`

GetBuildEphemeralStorageInGibOk returns a tuple with the BuildEphemeralStorageInGib field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildEphemeralStorageInGib

`func (o *ApplicationAdvancedSettings) SetBuildEphemeralStorageInGib(v int32)`

SetBuildEphemeralStorageInGib sets BuildEphemeralStorageInGib field to given value.

### HasBuildEphemeralStorageInGib

`func (o *ApplicationAdvancedSettings) HasBuildEphemeralStorageInGib() bool`

HasBuildEphemeralStorageInGib returns a boolean if a field has been set.

### GetNetworkIngressProxyBodySizeMb

`func (o *ApplicationAdvancedSettings) GetNetworkIngressProxyBodySizeMb() int32`

GetNetworkIngressProxyBodySizeMb returns the NetworkIngressProxyBodySizeMb field if non-nil, zero value otherwise.

### GetNetworkIngressProxyBodySizeMbOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressProxyBodySizeMbOk() (*int32, bool)`

GetNetworkIngressProxyBodySizeMbOk returns a tuple with the NetworkIngressProxyBodySizeMb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressProxyBodySizeMb

`func (o *ApplicationAdvancedSettings) SetNetworkIngressProxyBodySizeMb(v int32)`

SetNetworkIngressProxyBodySizeMb sets NetworkIngressProxyBodySizeMb field to given value.

### HasNetworkIngressProxyBodySizeMb

`func (o *ApplicationAdvancedSettings) HasNetworkIngressProxyBodySizeMb() bool`

HasNetworkIngressProxyBodySizeMb returns a boolean if a field has been set.

### GetNetworkIngressForceSslRedirect

`func (o *ApplicationAdvancedSettings) GetNetworkIngressForceSslRedirect() bool`

GetNetworkIngressForceSslRedirect returns the NetworkIngressForceSslRedirect field if non-nil, zero value otherwise.

### GetNetworkIngressForceSslRedirectOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressForceSslRedirectOk() (*bool, bool)`

GetNetworkIngressForceSslRedirectOk returns a tuple with the NetworkIngressForceSslRedirect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressForceSslRedirect

`func (o *ApplicationAdvancedSettings) SetNetworkIngressForceSslRedirect(v bool)`

SetNetworkIngressForceSslRedirect sets NetworkIngressForceSslRedirect field to given value.

### HasNetworkIngressForceSslRedirect

`func (o *ApplicationAdvancedSettings) HasNetworkIngressForceSslRedirect() bool`

HasNetworkIngressForceSslRedirect returns a boolean if a field has been set.

### GetNetworkIngressEnableCors

`func (o *ApplicationAdvancedSettings) GetNetworkIngressEnableCors() bool`

GetNetworkIngressEnableCors returns the NetworkIngressEnableCors field if non-nil, zero value otherwise.

### GetNetworkIngressEnableCorsOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressEnableCorsOk() (*bool, bool)`

GetNetworkIngressEnableCorsOk returns a tuple with the NetworkIngressEnableCors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressEnableCors

`func (o *ApplicationAdvancedSettings) SetNetworkIngressEnableCors(v bool)`

SetNetworkIngressEnableCors sets NetworkIngressEnableCors field to given value.

### HasNetworkIngressEnableCors

`func (o *ApplicationAdvancedSettings) HasNetworkIngressEnableCors() bool`

HasNetworkIngressEnableCors returns a boolean if a field has been set.

### GetNetworkIngressCorsAllowOrigin

`func (o *ApplicationAdvancedSettings) GetNetworkIngressCorsAllowOrigin() string`

GetNetworkIngressCorsAllowOrigin returns the NetworkIngressCorsAllowOrigin field if non-nil, zero value otherwise.

### GetNetworkIngressCorsAllowOriginOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressCorsAllowOriginOk() (*string, bool)`

GetNetworkIngressCorsAllowOriginOk returns a tuple with the NetworkIngressCorsAllowOrigin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressCorsAllowOrigin

`func (o *ApplicationAdvancedSettings) SetNetworkIngressCorsAllowOrigin(v string)`

SetNetworkIngressCorsAllowOrigin sets NetworkIngressCorsAllowOrigin field to given value.

### HasNetworkIngressCorsAllowOrigin

`func (o *ApplicationAdvancedSettings) HasNetworkIngressCorsAllowOrigin() bool`

HasNetworkIngressCorsAllowOrigin returns a boolean if a field has been set.

### GetNetworkIngressCorsAllowMethods

`func (o *ApplicationAdvancedSettings) GetNetworkIngressCorsAllowMethods() string`

GetNetworkIngressCorsAllowMethods returns the NetworkIngressCorsAllowMethods field if non-nil, zero value otherwise.

### GetNetworkIngressCorsAllowMethodsOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressCorsAllowMethodsOk() (*string, bool)`

GetNetworkIngressCorsAllowMethodsOk returns a tuple with the NetworkIngressCorsAllowMethods field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressCorsAllowMethods

`func (o *ApplicationAdvancedSettings) SetNetworkIngressCorsAllowMethods(v string)`

SetNetworkIngressCorsAllowMethods sets NetworkIngressCorsAllowMethods field to given value.

### HasNetworkIngressCorsAllowMethods

`func (o *ApplicationAdvancedSettings) HasNetworkIngressCorsAllowMethods() bool`

HasNetworkIngressCorsAllowMethods returns a boolean if a field has been set.

### GetNetworkIngressCorsAllowHeaders

`func (o *ApplicationAdvancedSettings) GetNetworkIngressCorsAllowHeaders() string`

GetNetworkIngressCorsAllowHeaders returns the NetworkIngressCorsAllowHeaders field if non-nil, zero value otherwise.

### GetNetworkIngressCorsAllowHeadersOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressCorsAllowHeadersOk() (*string, bool)`

GetNetworkIngressCorsAllowHeadersOk returns a tuple with the NetworkIngressCorsAllowHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressCorsAllowHeaders

`func (o *ApplicationAdvancedSettings) SetNetworkIngressCorsAllowHeaders(v string)`

SetNetworkIngressCorsAllowHeaders sets NetworkIngressCorsAllowHeaders field to given value.

### HasNetworkIngressCorsAllowHeaders

`func (o *ApplicationAdvancedSettings) HasNetworkIngressCorsAllowHeaders() bool`

HasNetworkIngressCorsAllowHeaders returns a boolean if a field has been set.

### GetNetworkIngressProxyBufferSizeKb

`func (o *ApplicationAdvancedSettings) GetNetworkIngressProxyBufferSizeKb() int32`

GetNetworkIngressProxyBufferSizeKb returns the NetworkIngressProxyBufferSizeKb field if non-nil, zero value otherwise.

### GetNetworkIngressProxyBufferSizeKbOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressProxyBufferSizeKbOk() (*int32, bool)`

GetNetworkIngressProxyBufferSizeKbOk returns a tuple with the NetworkIngressProxyBufferSizeKb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressProxyBufferSizeKb

`func (o *ApplicationAdvancedSettings) SetNetworkIngressProxyBufferSizeKb(v int32)`

SetNetworkIngressProxyBufferSizeKb sets NetworkIngressProxyBufferSizeKb field to given value.

### HasNetworkIngressProxyBufferSizeKb

`func (o *ApplicationAdvancedSettings) HasNetworkIngressProxyBufferSizeKb() bool`

HasNetworkIngressProxyBufferSizeKb returns a boolean if a field has been set.

### GetNetworkIngressKeepaliveTimeSeconds

`func (o *ApplicationAdvancedSettings) GetNetworkIngressKeepaliveTimeSeconds() int32`

GetNetworkIngressKeepaliveTimeSeconds returns the NetworkIngressKeepaliveTimeSeconds field if non-nil, zero value otherwise.

### GetNetworkIngressKeepaliveTimeSecondsOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressKeepaliveTimeSecondsOk() (*int32, bool)`

GetNetworkIngressKeepaliveTimeSecondsOk returns a tuple with the NetworkIngressKeepaliveTimeSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressKeepaliveTimeSeconds

`func (o *ApplicationAdvancedSettings) SetNetworkIngressKeepaliveTimeSeconds(v int32)`

SetNetworkIngressKeepaliveTimeSeconds sets NetworkIngressKeepaliveTimeSeconds field to given value.

### HasNetworkIngressKeepaliveTimeSeconds

`func (o *ApplicationAdvancedSettings) HasNetworkIngressKeepaliveTimeSeconds() bool`

HasNetworkIngressKeepaliveTimeSeconds returns a boolean if a field has been set.

### GetNetworkIngressKeepaliveTimeoutSeconds

`func (o *ApplicationAdvancedSettings) GetNetworkIngressKeepaliveTimeoutSeconds() int32`

GetNetworkIngressKeepaliveTimeoutSeconds returns the NetworkIngressKeepaliveTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkIngressKeepaliveTimeoutSecondsOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressKeepaliveTimeoutSecondsOk() (*int32, bool)`

GetNetworkIngressKeepaliveTimeoutSecondsOk returns a tuple with the NetworkIngressKeepaliveTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressKeepaliveTimeoutSeconds

`func (o *ApplicationAdvancedSettings) SetNetworkIngressKeepaliveTimeoutSeconds(v int32)`

SetNetworkIngressKeepaliveTimeoutSeconds sets NetworkIngressKeepaliveTimeoutSeconds field to given value.

### HasNetworkIngressKeepaliveTimeoutSeconds

`func (o *ApplicationAdvancedSettings) HasNetworkIngressKeepaliveTimeoutSeconds() bool`

HasNetworkIngressKeepaliveTimeoutSeconds returns a boolean if a field has been set.

### GetNetworkIngressSendTimeoutSeconds

`func (o *ApplicationAdvancedSettings) GetNetworkIngressSendTimeoutSeconds() int32`

GetNetworkIngressSendTimeoutSeconds returns the NetworkIngressSendTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkIngressSendTimeoutSecondsOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressSendTimeoutSecondsOk() (*int32, bool)`

GetNetworkIngressSendTimeoutSecondsOk returns a tuple with the NetworkIngressSendTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressSendTimeoutSeconds

`func (o *ApplicationAdvancedSettings) SetNetworkIngressSendTimeoutSeconds(v int32)`

SetNetworkIngressSendTimeoutSeconds sets NetworkIngressSendTimeoutSeconds field to given value.

### HasNetworkIngressSendTimeoutSeconds

`func (o *ApplicationAdvancedSettings) HasNetworkIngressSendTimeoutSeconds() bool`

HasNetworkIngressSendTimeoutSeconds returns a boolean if a field has been set.

### GetNetworkIngressProxyConnectTimeoutSeconds

`func (o *ApplicationAdvancedSettings) GetNetworkIngressProxyConnectTimeoutSeconds() int32`

GetNetworkIngressProxyConnectTimeoutSeconds returns the NetworkIngressProxyConnectTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkIngressProxyConnectTimeoutSecondsOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressProxyConnectTimeoutSecondsOk() (*int32, bool)`

GetNetworkIngressProxyConnectTimeoutSecondsOk returns a tuple with the NetworkIngressProxyConnectTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressProxyConnectTimeoutSeconds

`func (o *ApplicationAdvancedSettings) SetNetworkIngressProxyConnectTimeoutSeconds(v int32)`

SetNetworkIngressProxyConnectTimeoutSeconds sets NetworkIngressProxyConnectTimeoutSeconds field to given value.

### HasNetworkIngressProxyConnectTimeoutSeconds

`func (o *ApplicationAdvancedSettings) HasNetworkIngressProxyConnectTimeoutSeconds() bool`

HasNetworkIngressProxyConnectTimeoutSeconds returns a boolean if a field has been set.

### GetNetworkIngressProxySendTimeoutSeconds

`func (o *ApplicationAdvancedSettings) GetNetworkIngressProxySendTimeoutSeconds() int32`

GetNetworkIngressProxySendTimeoutSeconds returns the NetworkIngressProxySendTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkIngressProxySendTimeoutSecondsOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressProxySendTimeoutSecondsOk() (*int32, bool)`

GetNetworkIngressProxySendTimeoutSecondsOk returns a tuple with the NetworkIngressProxySendTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressProxySendTimeoutSeconds

`func (o *ApplicationAdvancedSettings) SetNetworkIngressProxySendTimeoutSeconds(v int32)`

SetNetworkIngressProxySendTimeoutSeconds sets NetworkIngressProxySendTimeoutSeconds field to given value.

### HasNetworkIngressProxySendTimeoutSeconds

`func (o *ApplicationAdvancedSettings) HasNetworkIngressProxySendTimeoutSeconds() bool`

HasNetworkIngressProxySendTimeoutSeconds returns a boolean if a field has been set.

### GetNetworkIngressProxyReadTimeoutSeconds

`func (o *ApplicationAdvancedSettings) GetNetworkIngressProxyReadTimeoutSeconds() int32`

GetNetworkIngressProxyReadTimeoutSeconds returns the NetworkIngressProxyReadTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkIngressProxyReadTimeoutSecondsOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressProxyReadTimeoutSecondsOk() (*int32, bool)`

GetNetworkIngressProxyReadTimeoutSecondsOk returns a tuple with the NetworkIngressProxyReadTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressProxyReadTimeoutSeconds

`func (o *ApplicationAdvancedSettings) SetNetworkIngressProxyReadTimeoutSeconds(v int32)`

SetNetworkIngressProxyReadTimeoutSeconds sets NetworkIngressProxyReadTimeoutSeconds field to given value.

### HasNetworkIngressProxyReadTimeoutSeconds

`func (o *ApplicationAdvancedSettings) HasNetworkIngressProxyReadTimeoutSeconds() bool`

HasNetworkIngressProxyReadTimeoutSeconds returns a boolean if a field has been set.

### GetNetworkIngressProxyBuffering

`func (o *ApplicationAdvancedSettings) GetNetworkIngressProxyBuffering() string`

GetNetworkIngressProxyBuffering returns the NetworkIngressProxyBuffering field if non-nil, zero value otherwise.

### GetNetworkIngressProxyBufferingOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressProxyBufferingOk() (*string, bool)`

GetNetworkIngressProxyBufferingOk returns a tuple with the NetworkIngressProxyBuffering field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressProxyBuffering

`func (o *ApplicationAdvancedSettings) SetNetworkIngressProxyBuffering(v string)`

SetNetworkIngressProxyBuffering sets NetworkIngressProxyBuffering field to given value.

### HasNetworkIngressProxyBuffering

`func (o *ApplicationAdvancedSettings) HasNetworkIngressProxyBuffering() bool`

HasNetworkIngressProxyBuffering returns a boolean if a field has been set.

### GetNetworkIngressWhitelistSourceRange

`func (o *ApplicationAdvancedSettings) GetNetworkIngressWhitelistSourceRange() string`

GetNetworkIngressWhitelistSourceRange returns the NetworkIngressWhitelistSourceRange field if non-nil, zero value otherwise.

### GetNetworkIngressWhitelistSourceRangeOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressWhitelistSourceRangeOk() (*string, bool)`

GetNetworkIngressWhitelistSourceRangeOk returns a tuple with the NetworkIngressWhitelistSourceRange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressWhitelistSourceRange

`func (o *ApplicationAdvancedSettings) SetNetworkIngressWhitelistSourceRange(v string)`

SetNetworkIngressWhitelistSourceRange sets NetworkIngressWhitelistSourceRange field to given value.

### HasNetworkIngressWhitelistSourceRange

`func (o *ApplicationAdvancedSettings) HasNetworkIngressWhitelistSourceRange() bool`

HasNetworkIngressWhitelistSourceRange returns a boolean if a field has been set.

### GetNetworkIngressDenylistSourceRange

`func (o *ApplicationAdvancedSettings) GetNetworkIngressDenylistSourceRange() string`

GetNetworkIngressDenylistSourceRange returns the NetworkIngressDenylistSourceRange field if non-nil, zero value otherwise.

### GetNetworkIngressDenylistSourceRangeOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressDenylistSourceRangeOk() (*string, bool)`

GetNetworkIngressDenylistSourceRangeOk returns a tuple with the NetworkIngressDenylistSourceRange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressDenylistSourceRange

`func (o *ApplicationAdvancedSettings) SetNetworkIngressDenylistSourceRange(v string)`

SetNetworkIngressDenylistSourceRange sets NetworkIngressDenylistSourceRange field to given value.

### HasNetworkIngressDenylistSourceRange

`func (o *ApplicationAdvancedSettings) HasNetworkIngressDenylistSourceRange() bool`

HasNetworkIngressDenylistSourceRange returns a boolean if a field has been set.

### GetNetworkIngressBasicAuthEnvVar

`func (o *ApplicationAdvancedSettings) GetNetworkIngressBasicAuthEnvVar() string`

GetNetworkIngressBasicAuthEnvVar returns the NetworkIngressBasicAuthEnvVar field if non-nil, zero value otherwise.

### GetNetworkIngressBasicAuthEnvVarOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressBasicAuthEnvVarOk() (*string, bool)`

GetNetworkIngressBasicAuthEnvVarOk returns a tuple with the NetworkIngressBasicAuthEnvVar field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressBasicAuthEnvVar

`func (o *ApplicationAdvancedSettings) SetNetworkIngressBasicAuthEnvVar(v string)`

SetNetworkIngressBasicAuthEnvVar sets NetworkIngressBasicAuthEnvVar field to given value.

### HasNetworkIngressBasicAuthEnvVar

`func (o *ApplicationAdvancedSettings) HasNetworkIngressBasicAuthEnvVar() bool`

HasNetworkIngressBasicAuthEnvVar returns a boolean if a field has been set.

### GetNetworkIngressEnableStickySession

`func (o *ApplicationAdvancedSettings) GetNetworkIngressEnableStickySession() bool`

GetNetworkIngressEnableStickySession returns the NetworkIngressEnableStickySession field if non-nil, zero value otherwise.

### GetNetworkIngressEnableStickySessionOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressEnableStickySessionOk() (*bool, bool)`

GetNetworkIngressEnableStickySessionOk returns a tuple with the NetworkIngressEnableStickySession field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressEnableStickySession

`func (o *ApplicationAdvancedSettings) SetNetworkIngressEnableStickySession(v bool)`

SetNetworkIngressEnableStickySession sets NetworkIngressEnableStickySession field to given value.

### HasNetworkIngressEnableStickySession

`func (o *ApplicationAdvancedSettings) HasNetworkIngressEnableStickySession() bool`

HasNetworkIngressEnableStickySession returns a boolean if a field has been set.

### GetNetworkIngressGrpcSendTimeoutSeconds

`func (o *ApplicationAdvancedSettings) GetNetworkIngressGrpcSendTimeoutSeconds() int32`

GetNetworkIngressGrpcSendTimeoutSeconds returns the NetworkIngressGrpcSendTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkIngressGrpcSendTimeoutSecondsOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressGrpcSendTimeoutSecondsOk() (*int32, bool)`

GetNetworkIngressGrpcSendTimeoutSecondsOk returns a tuple with the NetworkIngressGrpcSendTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressGrpcSendTimeoutSeconds

`func (o *ApplicationAdvancedSettings) SetNetworkIngressGrpcSendTimeoutSeconds(v int32)`

SetNetworkIngressGrpcSendTimeoutSeconds sets NetworkIngressGrpcSendTimeoutSeconds field to given value.

### HasNetworkIngressGrpcSendTimeoutSeconds

`func (o *ApplicationAdvancedSettings) HasNetworkIngressGrpcSendTimeoutSeconds() bool`

HasNetworkIngressGrpcSendTimeoutSeconds returns a boolean if a field has been set.

### GetNetworkIngressGrpcReadTimeoutSeconds

`func (o *ApplicationAdvancedSettings) GetNetworkIngressGrpcReadTimeoutSeconds() int32`

GetNetworkIngressGrpcReadTimeoutSeconds returns the NetworkIngressGrpcReadTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkIngressGrpcReadTimeoutSecondsOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressGrpcReadTimeoutSecondsOk() (*int32, bool)`

GetNetworkIngressGrpcReadTimeoutSecondsOk returns a tuple with the NetworkIngressGrpcReadTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressGrpcReadTimeoutSeconds

`func (o *ApplicationAdvancedSettings) SetNetworkIngressGrpcReadTimeoutSeconds(v int32)`

SetNetworkIngressGrpcReadTimeoutSeconds sets NetworkIngressGrpcReadTimeoutSeconds field to given value.

### HasNetworkIngressGrpcReadTimeoutSeconds

`func (o *ApplicationAdvancedSettings) HasNetworkIngressGrpcReadTimeoutSeconds() bool`

HasNetworkIngressGrpcReadTimeoutSeconds returns a boolean if a field has been set.

### GetNetworkIngressExtraHeaders

`func (o *ApplicationAdvancedSettings) GetNetworkIngressExtraHeaders() string`

GetNetworkIngressExtraHeaders returns the NetworkIngressExtraHeaders field if non-nil, zero value otherwise.

### GetNetworkIngressExtraHeadersOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressExtraHeadersOk() (*string, bool)`

GetNetworkIngressExtraHeadersOk returns a tuple with the NetworkIngressExtraHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressExtraHeaders

`func (o *ApplicationAdvancedSettings) SetNetworkIngressExtraHeaders(v string)`

SetNetworkIngressExtraHeaders sets NetworkIngressExtraHeaders field to given value.

### HasNetworkIngressExtraHeaders

`func (o *ApplicationAdvancedSettings) HasNetworkIngressExtraHeaders() bool`

HasNetworkIngressExtraHeaders returns a boolean if a field has been set.

### GetNetworkGatewayApiHttpRequestTimeoutSeconds

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiHttpRequestTimeoutSeconds() int32`

GetNetworkGatewayApiHttpRequestTimeoutSeconds returns the NetworkGatewayApiHttpRequestTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkGatewayApiHttpRequestTimeoutSecondsOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiHttpRequestTimeoutSecondsOk() (*int32, bool)`

GetNetworkGatewayApiHttpRequestTimeoutSecondsOk returns a tuple with the NetworkGatewayApiHttpRequestTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiHttpRequestTimeoutSeconds

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiHttpRequestTimeoutSeconds(v int32)`

SetNetworkGatewayApiHttpRequestTimeoutSeconds sets NetworkGatewayApiHttpRequestTimeoutSeconds field to given value.

### HasNetworkGatewayApiHttpRequestTimeoutSeconds

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiHttpRequestTimeoutSeconds() bool`

HasNetworkGatewayApiHttpRequestTimeoutSeconds returns a boolean if a field has been set.

### SetNetworkGatewayApiHttpRequestTimeoutSecondsNil

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiHttpRequestTimeoutSecondsNil(b bool)`

 SetNetworkGatewayApiHttpRequestTimeoutSecondsNil sets the value for NetworkGatewayApiHttpRequestTimeoutSeconds to be an explicit nil

### UnsetNetworkGatewayApiHttpRequestTimeoutSeconds
`func (o *ApplicationAdvancedSettings) UnsetNetworkGatewayApiHttpRequestTimeoutSeconds()`

UnsetNetworkGatewayApiHttpRequestTimeoutSeconds ensures that no value is present for NetworkGatewayApiHttpRequestTimeoutSeconds, not even an explicit nil
### GetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds() int32`

GetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds returns the NetworkGatewayApiHttpConnectionIdleTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkGatewayApiHttpConnectionIdleTimeoutSecondsOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiHttpConnectionIdleTimeoutSecondsOk() (*int32, bool)`

GetNetworkGatewayApiHttpConnectionIdleTimeoutSecondsOk returns a tuple with the NetworkGatewayApiHttpConnectionIdleTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds(v int32)`

SetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds sets NetworkGatewayApiHttpConnectionIdleTimeoutSeconds field to given value.

### HasNetworkGatewayApiHttpConnectionIdleTimeoutSeconds

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiHttpConnectionIdleTimeoutSeconds() bool`

HasNetworkGatewayApiHttpConnectionIdleTimeoutSeconds returns a boolean if a field has been set.

### SetNetworkGatewayApiHttpConnectionIdleTimeoutSecondsNil

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiHttpConnectionIdleTimeoutSecondsNil(b bool)`

 SetNetworkGatewayApiHttpConnectionIdleTimeoutSecondsNil sets the value for NetworkGatewayApiHttpConnectionIdleTimeoutSeconds to be an explicit nil

### UnsetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds
`func (o *ApplicationAdvancedSettings) UnsetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds()`

UnsetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds ensures that no value is present for NetworkGatewayApiHttpConnectionIdleTimeoutSeconds, not even an explicit nil
### GetNetworkGatewayApiRetryNumRetries

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiRetryNumRetries() int32`

GetNetworkGatewayApiRetryNumRetries returns the NetworkGatewayApiRetryNumRetries field if non-nil, zero value otherwise.

### GetNetworkGatewayApiRetryNumRetriesOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiRetryNumRetriesOk() (*int32, bool)`

GetNetworkGatewayApiRetryNumRetriesOk returns a tuple with the NetworkGatewayApiRetryNumRetries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiRetryNumRetries

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiRetryNumRetries(v int32)`

SetNetworkGatewayApiRetryNumRetries sets NetworkGatewayApiRetryNumRetries field to given value.

### HasNetworkGatewayApiRetryNumRetries

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiRetryNumRetries() bool`

HasNetworkGatewayApiRetryNumRetries returns a boolean if a field has been set.

### SetNetworkGatewayApiRetryNumRetriesNil

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiRetryNumRetriesNil(b bool)`

 SetNetworkGatewayApiRetryNumRetriesNil sets the value for NetworkGatewayApiRetryNumRetries to be an explicit nil

### UnsetNetworkGatewayApiRetryNumRetries
`func (o *ApplicationAdvancedSettings) UnsetNetworkGatewayApiRetryNumRetries()`

UnsetNetworkGatewayApiRetryNumRetries ensures that no value is present for NetworkGatewayApiRetryNumRetries, not even an explicit nil
### GetNetworkGatewayApiRetryRetryOn

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiRetryRetryOn() string`

GetNetworkGatewayApiRetryRetryOn returns the NetworkGatewayApiRetryRetryOn field if non-nil, zero value otherwise.

### GetNetworkGatewayApiRetryRetryOnOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiRetryRetryOnOk() (*string, bool)`

GetNetworkGatewayApiRetryRetryOnOk returns a tuple with the NetworkGatewayApiRetryRetryOn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiRetryRetryOn

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiRetryRetryOn(v string)`

SetNetworkGatewayApiRetryRetryOn sets NetworkGatewayApiRetryRetryOn field to given value.

### HasNetworkGatewayApiRetryRetryOn

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiRetryRetryOn() bool`

HasNetworkGatewayApiRetryRetryOn returns a boolean if a field has been set.

### SetNetworkGatewayApiRetryRetryOnNil

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiRetryRetryOnNil(b bool)`

 SetNetworkGatewayApiRetryRetryOnNil sets the value for NetworkGatewayApiRetryRetryOn to be an explicit nil

### UnsetNetworkGatewayApiRetryRetryOn
`func (o *ApplicationAdvancedSettings) UnsetNetworkGatewayApiRetryRetryOn()`

UnsetNetworkGatewayApiRetryRetryOn ensures that no value is present for NetworkGatewayApiRetryRetryOn, not even an explicit nil
### GetNetworkGatewayApiRetryHttpStatusCodes

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiRetryHttpStatusCodes() string`

GetNetworkGatewayApiRetryHttpStatusCodes returns the NetworkGatewayApiRetryHttpStatusCodes field if non-nil, zero value otherwise.

### GetNetworkGatewayApiRetryHttpStatusCodesOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiRetryHttpStatusCodesOk() (*string, bool)`

GetNetworkGatewayApiRetryHttpStatusCodesOk returns a tuple with the NetworkGatewayApiRetryHttpStatusCodes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiRetryHttpStatusCodes

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiRetryHttpStatusCodes(v string)`

SetNetworkGatewayApiRetryHttpStatusCodes sets NetworkGatewayApiRetryHttpStatusCodes field to given value.

### HasNetworkGatewayApiRetryHttpStatusCodes

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiRetryHttpStatusCodes() bool`

HasNetworkGatewayApiRetryHttpStatusCodes returns a boolean if a field has been set.

### SetNetworkGatewayApiRetryHttpStatusCodesNil

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiRetryHttpStatusCodesNil(b bool)`

 SetNetworkGatewayApiRetryHttpStatusCodesNil sets the value for NetworkGatewayApiRetryHttpStatusCodes to be an explicit nil

### UnsetNetworkGatewayApiRetryHttpStatusCodes
`func (o *ApplicationAdvancedSettings) UnsetNetworkGatewayApiRetryHttpStatusCodes()`

UnsetNetworkGatewayApiRetryHttpStatusCodes ensures that no value is present for NetworkGatewayApiRetryHttpStatusCodes, not even an explicit nil
### GetNetworkGatewayApiRetryPerTryTimeoutSeconds

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiRetryPerTryTimeoutSeconds() int32`

GetNetworkGatewayApiRetryPerTryTimeoutSeconds returns the NetworkGatewayApiRetryPerTryTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkGatewayApiRetryPerTryTimeoutSecondsOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiRetryPerTryTimeoutSecondsOk() (*int32, bool)`

GetNetworkGatewayApiRetryPerTryTimeoutSecondsOk returns a tuple with the NetworkGatewayApiRetryPerTryTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiRetryPerTryTimeoutSeconds

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiRetryPerTryTimeoutSeconds(v int32)`

SetNetworkGatewayApiRetryPerTryTimeoutSeconds sets NetworkGatewayApiRetryPerTryTimeoutSeconds field to given value.

### HasNetworkGatewayApiRetryPerTryTimeoutSeconds

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiRetryPerTryTimeoutSeconds() bool`

HasNetworkGatewayApiRetryPerTryTimeoutSeconds returns a boolean if a field has been set.

### SetNetworkGatewayApiRetryPerTryTimeoutSecondsNil

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiRetryPerTryTimeoutSecondsNil(b bool)`

 SetNetworkGatewayApiRetryPerTryTimeoutSecondsNil sets the value for NetworkGatewayApiRetryPerTryTimeoutSeconds to be an explicit nil

### UnsetNetworkGatewayApiRetryPerTryTimeoutSeconds
`func (o *ApplicationAdvancedSettings) UnsetNetworkGatewayApiRetryPerTryTimeoutSeconds()`

UnsetNetworkGatewayApiRetryPerTryTimeoutSeconds ensures that no value is present for NetworkGatewayApiRetryPerTryTimeoutSeconds, not even an explicit nil
### GetHpaCpuAverageUtilizationPercent

`func (o *ApplicationAdvancedSettings) GetHpaCpuAverageUtilizationPercent() int32`

GetHpaCpuAverageUtilizationPercent returns the HpaCpuAverageUtilizationPercent field if non-nil, zero value otherwise.

### GetHpaCpuAverageUtilizationPercentOk

`func (o *ApplicationAdvancedSettings) GetHpaCpuAverageUtilizationPercentOk() (*int32, bool)`

GetHpaCpuAverageUtilizationPercentOk returns a tuple with the HpaCpuAverageUtilizationPercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHpaCpuAverageUtilizationPercent

`func (o *ApplicationAdvancedSettings) SetHpaCpuAverageUtilizationPercent(v int32)`

SetHpaCpuAverageUtilizationPercent sets HpaCpuAverageUtilizationPercent field to given value.

### HasHpaCpuAverageUtilizationPercent

`func (o *ApplicationAdvancedSettings) HasHpaCpuAverageUtilizationPercent() bool`

HasHpaCpuAverageUtilizationPercent returns a boolean if a field has been set.

### GetHpaMemoryAverageUtilizationPercent

`func (o *ApplicationAdvancedSettings) GetHpaMemoryAverageUtilizationPercent() int32`

GetHpaMemoryAverageUtilizationPercent returns the HpaMemoryAverageUtilizationPercent field if non-nil, zero value otherwise.

### GetHpaMemoryAverageUtilizationPercentOk

`func (o *ApplicationAdvancedSettings) GetHpaMemoryAverageUtilizationPercentOk() (*int32, bool)`

GetHpaMemoryAverageUtilizationPercentOk returns a tuple with the HpaMemoryAverageUtilizationPercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHpaMemoryAverageUtilizationPercent

`func (o *ApplicationAdvancedSettings) SetHpaMemoryAverageUtilizationPercent(v int32)`

SetHpaMemoryAverageUtilizationPercent sets HpaMemoryAverageUtilizationPercent field to given value.

### HasHpaMemoryAverageUtilizationPercent

`func (o *ApplicationAdvancedSettings) HasHpaMemoryAverageUtilizationPercent() bool`

HasHpaMemoryAverageUtilizationPercent returns a boolean if a field has been set.

### SetHpaMemoryAverageUtilizationPercentNil

`func (o *ApplicationAdvancedSettings) SetHpaMemoryAverageUtilizationPercentNil(b bool)`

 SetHpaMemoryAverageUtilizationPercentNil sets the value for HpaMemoryAverageUtilizationPercent to be an explicit nil

### UnsetHpaMemoryAverageUtilizationPercent
`func (o *ApplicationAdvancedSettings) UnsetHpaMemoryAverageUtilizationPercent()`

UnsetHpaMemoryAverageUtilizationPercent ensures that no value is present for HpaMemoryAverageUtilizationPercent, not even an explicit nil
### GetSecurityServiceAccountName

`func (o *ApplicationAdvancedSettings) GetSecurityServiceAccountName() string`

GetSecurityServiceAccountName returns the SecurityServiceAccountName field if non-nil, zero value otherwise.

### GetSecurityServiceAccountNameOk

`func (o *ApplicationAdvancedSettings) GetSecurityServiceAccountNameOk() (*string, bool)`

GetSecurityServiceAccountNameOk returns a tuple with the SecurityServiceAccountName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecurityServiceAccountName

`func (o *ApplicationAdvancedSettings) SetSecurityServiceAccountName(v string)`

SetSecurityServiceAccountName sets SecurityServiceAccountName field to given value.

### HasSecurityServiceAccountName

`func (o *ApplicationAdvancedSettings) HasSecurityServiceAccountName() bool`

HasSecurityServiceAccountName returns a boolean if a field has been set.

### GetSecurityAutomountServiceAccountToken

`func (o *ApplicationAdvancedSettings) GetSecurityAutomountServiceAccountToken() bool`

GetSecurityAutomountServiceAccountToken returns the SecurityAutomountServiceAccountToken field if non-nil, zero value otherwise.

### GetSecurityAutomountServiceAccountTokenOk

`func (o *ApplicationAdvancedSettings) GetSecurityAutomountServiceAccountTokenOk() (*bool, bool)`

GetSecurityAutomountServiceAccountTokenOk returns a tuple with the SecurityAutomountServiceAccountToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecurityAutomountServiceAccountToken

`func (o *ApplicationAdvancedSettings) SetSecurityAutomountServiceAccountToken(v bool)`

SetSecurityAutomountServiceAccountToken sets SecurityAutomountServiceAccountToken field to given value.

### HasSecurityAutomountServiceAccountToken

`func (o *ApplicationAdvancedSettings) HasSecurityAutomountServiceAccountToken() bool`

HasSecurityAutomountServiceAccountToken returns a boolean if a field has been set.

### GetSecurityReadOnlyRootFilesystem

`func (o *ApplicationAdvancedSettings) GetSecurityReadOnlyRootFilesystem() bool`

GetSecurityReadOnlyRootFilesystem returns the SecurityReadOnlyRootFilesystem field if non-nil, zero value otherwise.

### GetSecurityReadOnlyRootFilesystemOk

`func (o *ApplicationAdvancedSettings) GetSecurityReadOnlyRootFilesystemOk() (*bool, bool)`

GetSecurityReadOnlyRootFilesystemOk returns a tuple with the SecurityReadOnlyRootFilesystem field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecurityReadOnlyRootFilesystem

`func (o *ApplicationAdvancedSettings) SetSecurityReadOnlyRootFilesystem(v bool)`

SetSecurityReadOnlyRootFilesystem sets SecurityReadOnlyRootFilesystem field to given value.

### HasSecurityReadOnlyRootFilesystem

`func (o *ApplicationAdvancedSettings) HasSecurityReadOnlyRootFilesystem() bool`

HasSecurityReadOnlyRootFilesystem returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


