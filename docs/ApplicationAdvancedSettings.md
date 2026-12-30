# ApplicationAdvancedSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Warnings** | Pointer to [**[]AdvancedSettingsWarning**](AdvancedSettingsWarning.md) | The keys of a PUT body that name no setting, which the save ignored. Sent only in the 200 of a PUT that ignored keys: absent everywhere else. The API ignores it in a request body, so an answer can be sent back as it is. | [optional] [readonly] 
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
**NetworkIngressProxyRequestBuffering** | Pointer to **string** | An NGINX ingress setting: &#x60;on&#x60; or &#x60;off&#x60;, whether NGINX buffers the body of a client request before it forwards it (nginx &#x60;proxy-request-buffering&#x60;). Turn it &#x60;off&#x60; for streaming or for large uploads sent in parts. Defaults to &#x60;on&#x60;.  | [optional] 
**NetworkIngressWhitelistSourceRange** | Pointer to **string** | list of source ranges to allow access to ingress proxy.  This property can be used to whitelist source IP ranges for ingress proxy. The value is a comma separated list of CIDRs, e.g. 10.0.0.0/24,172.10.0.1 To allow all source ranges, set 0.0.0.0/0.  | [optional] 
**NetworkIngressDenylistSourceRange** | Pointer to **string** | list of source ranges to deny access to ingress proxy.  This property can be used to blacklist source IP ranges for ingress proxy. The value is a comma separated list of CIDRs, e.g. 10.0.0.0/24,172.10.0.1  | [optional] 
**NetworkIngressBasicAuthEnvVar** | Pointer to **string** | Set the name of an environment variable to use as a basic authentication (&#x60;login:crypted_password&#x60;) from &#x60;htpasswd&#x60; command.  | [optional] 
**NetworkIngressEnableStickySession** | Pointer to **bool** | Enable the load balancer to bind a user&#39;s session to a specific target. This ensures that all requests from the user during the session are sent to the same target  | [optional] 
**NetworkIngressGrpcSendTimeoutSeconds** | Pointer to **int32** | Sets a timeout (in seconds) for transmitting a request to the grpc server | [optional] 
**NetworkIngressGrpcReadTimeoutSeconds** | Pointer to **int32** | Sets a timeout (in seconds) for transmitting a request to the grpc server | [optional] 
**NetworkIngressExtraHeaders** | Pointer to **string** | Allows to define response headers | [optional] 
**NetworkIngressAddHeaders** | Pointer to **map[string]string** | An NGINX ingress setting: the headers added to every response sent to visitors, header name to value, such as &#x60;X-Frame-Options&#x60; or &#x60;Content-Security-Policy&#x60;. Defaults to &#x60;{}&#x60;.  Don&#39;t put credentials in it: it is stored and returned as written to everyone who can read this service.  | [optional] 
**NetworkIngressProxySetHeaders** | Pointer to **map[string]string** | An NGINX ingress setting: the headers set on every request forwarded to the service, header name to value. Defaults to &#x60;{}&#x60;.  Don&#39;t put credentials in it: it is stored and returned as written to everyone who can read this service.  | [optional] 
**NetworkIngressNginxLimitRpm** | Pointer to **NullableInt32** | An NGINX ingress setting: the rate limit, in requests per minute. &#x60;null&#x60; (the default): no limit.  | [optional] 
**NetworkIngressNginxLimitRps** | Pointer to **NullableInt32** | An NGINX ingress setting: the rate limit, in requests per second. &#x60;null&#x60; (the default): no limit.  | [optional] 
**NetworkIngressNginxLimitBurstMultiplier** | Pointer to **NullableInt32** | An NGINX ingress setting: the burst size of the rate limits, as a multiple of &#x60;network.ingress.nginx_limit_rps&#x60; or &#x60;network.ingress.nginx_limit_rpm&#x60;: how many requests over the limit a client may send in a short burst. &#x60;null&#x60; (the default): NGINX&#39;s default.  | [optional] 
**NetworkIngressNginxLimitConnections** | Pointer to **NullableInt32** | An NGINX ingress setting: the most connections open at once from one IP address. &#x60;null&#x60; (the default): no limit.  | [optional] 
**NetworkIngressNginxControllerServerSnippet** | Pointer to **NullableString** | An NGINX ingress setting: NGINX configuration added to the &#x60;server&#x60; block of the service&#39;s ingress, which NGINX runs as written. &#x60;null&#x60; (the default): none.  Changing it needs the admin permission on the project and on the cluster, otherwise the API answers 403.  Don&#39;t put credentials in it: it is stored and returned as written to everyone who can read this service.  | [optional] 
**NetworkIngressNginxControllerConfigurationSnippet** | Pointer to **NullableString** | An NGINX ingress setting: NGINX configuration added to the &#x60;location&#x60; block of the service&#39;s ingress, which NGINX runs as written. &#x60;null&#x60; (the default): none.  Changing it needs the admin permission on the project and on the cluster, otherwise the API answers 403.  Don&#39;t put credentials in it: it is stored and returned as written to everyone who can read this service.  | [optional] 
**NetworkIngressNginxCustomHttpErrors** | Pointer to **NullableString** | An NGINX ingress setting: the HTTP status codes, from 100 to 599 and separated by commas, for which NGINX serves its own error page instead of the service&#39;s response. &#x60;null&#x60; (the default): none.  | [optional] 
**NetworkGatewayApiEnableStickySession** | Pointer to **bool** | Sends every request of a visitor to the same instance (session affinity) through the Gateway API route. &#x60;network.gateway_api.sticky_session_type&#x60; sets how a visitor is recognised. Defaults to false.  | [optional] 
**NetworkGatewayApiStickySessionType** | Pointer to **string** | How the Gateway API route recognises a visitor when &#x60;network.gateway_api.enable_sticky_session&#x60; is true: &#x60;Cookie&#x60; (the gateway sets a cookie in the browser), &#x60;SourceIP&#x60; (visitors behind the same address share an instance), or a request header, written &#x60;{\&quot;Header\&quot;:{\&quot;name\&quot;:\&quot;X-Header\&quot;}}&#x60;. A bare header name, as older settings hold it, is read as a header too. Defaults to &#x60;Cookie&#x60;.  | [optional] 
**NetworkGatewayApiForceSslRedirect** | Pointer to **bool** | Redirects every HTTP request to its HTTPS URL with a 301 through the Gateway API route. Defaults to true.  | [optional] 
**NetworkGatewayApiEnableCors** | Pointer to **bool** | Adds CORS headers to the responses of the Gateway API route, from &#x60;network.gateway_api.cors_allow_origin&#x60;, &#x60;network.gateway_api.cors_allow_methods&#x60; and &#x60;network.gateway_api.cors_allow_headers&#x60;, so that websites on other domains can call the service from a browser. Defaults to false.  | [optional] 
**NetworkGatewayApiCorsAllowOrigin** | Pointer to **string** | The origins allowed to call the service from a browser when &#x60;network.gateway_api.enable_cors&#x60; is true, separated by commas: the &#x60;Access-Control-Allow-Origin&#x60; header. Defaults to &#x60;*&#x60;, every origin. Don&#39;t put credentials in it.  | [optional] 
**NetworkGatewayApiCorsAllowMethods** | Pointer to **string** | The HTTP methods allowed in cross-origin requests when &#x60;network.gateway_api.enable_cors&#x60; is true, separated by commas: the &#x60;Access-Control-Allow-Methods&#x60; header. Defaults to &#x60;GET, PUT, POST, DELETE, PATCH, OPTIONS&#x60;. Don&#39;t put credentials in it.  | [optional] 
**NetworkGatewayApiCorsAllowHeaders** | Pointer to **string** | The request headers allowed in cross-origin requests when &#x60;network.gateway_api.enable_cors&#x60; is true, separated by commas: the &#x60;Access-Control-Allow-Headers&#x60; header. Defaults to &#x60;DNT,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range,Authorization&#x60;. Don&#39;t put credentials in it.  | [optional] 
**NetworkGatewayApiWhitelistSourceRange** | Pointer to **string** | The IPv4 or IPv6 addresses or CIDR ranges allowed to reach the service through the Gateway API route, separated by commas: every other source is refused. Defaults to &#x60;0.0.0.0/0, ::/0&#x60;, everyone. Empty: everyone.  | [optional] 
**NetworkGatewayApiDenylistSourceRange** | Pointer to **string** | The IPv4 or IPv6 addresses or CIDR ranges refused by the Gateway API route, separated by commas: every other source is allowed. Empty (the default): nobody is refused.  | [optional] 
**NetworkGatewayApiBasicAuthEnvVar** | Pointer to **string** | The name of an environment variable of the service that holds the users of HTTP basic authentication on the Gateway API route, as plain &#x60;htpasswd&#x60; content (not base64), one &#x60;username:{SHA}...&#x60; entry per line. Visitors must then give a user name and a password. Empty (the default): no password.  It names the variable and never holds credentials: put the &#x60;htpasswd&#x60; content in a secret variable of the service.  | [optional] 
**NetworkGatewayApiRouteLimitRpm** | Pointer to **NullableInt32** | The most requests per minute the service accepts through the Gateway API route: the others get a 429. &#x60;null&#x60; (the default) or 0: no limit.  | [optional] 
**NetworkGatewayApiRouteLimitRps** | Pointer to **NullableInt32** | The most requests per second the service accepts through the Gateway API route: the others get a 429. &#x60;null&#x60; (the default) or 0: no limit.  | [optional] 
**NetworkGatewayApiRouteLimitSourceCidrs** | Pointer to **string** | The IPv4 or IPv6 addresses or CIDR ranges that &#x60;network.gateway_api.route_limit_rpm&#x60; and &#x60;network.gateway_api.route_limit_rps&#x60; apply to, separated by commas: traffic from other sources isn&#39;t limited. Empty (the default): the limits apply to every visitor.  | [optional] 
**NetworkGatewayApiRouteLimitHeaders** | Pointer to **string** | The request headers, separated by commas, whose values &#x60;network.gateway_api.route_limit_rpm&#x60; and &#x60;network.gateway_api.route_limit_rps&#x60; count requests by (for example the header that carries an API key), instead of the source IP address. Empty (the default): counted by source IP address. Don&#39;t put credentials in it.  | [optional] 
**NetworkGatewayApiAddHeaders** | Pointer to **map[string]string** | The headers added to every response the Gateway API route sends to visitors, header name to value. Names use &#x60;[-a-zA-Z0-9]&#x60; only, values printable ASCII characters. Defaults to &#x60;{}&#x60;.  Don&#39;t put credentials in it: it is stored and returned as written to everyone who can read this service.  | [optional] 
**NetworkGatewayApiProxySetHeaders** | Pointer to **map[string]string** | The headers set on every request the Gateway API route forwards to the service, header name to value: each replaces a header of the same name. Names use &#x60;[-a-zA-Z0-9]&#x60; only, values printable ASCII characters. Defaults to &#x60;{}&#x60;.  Don&#39;t put credentials in it: it is stored and returned as written to everyone who can read this service.  | [optional] 
**NetworkGatewayApiCustomHttpErrors** | Pointer to **NullableString** | The HTTP status codes, from 100 to 599 and separated by commas, for which the Gateway API route serves its own error page instead of the service&#39;s response. &#x60;null&#x60; (the default): none.  | [optional] 
**NetworkGatewayApiCircuitBreakerMaxConnections** | Pointer to **NullableInt32** | The most connections open at once from the Gateway API route to all the instances of the service: new ones get a 503. &#x60;null&#x60; (the default) or 0: no limit.  | [optional] 
**NetworkGatewayApiCircuitBreakerMaxPendingRequests** | Pointer to **NullableInt32** | The most requests the Gateway API route holds while they wait for a connection to the service: new ones get a 503. &#x60;null&#x60; (the default) or 0: no limit.  | [optional] 
**NetworkGatewayApiCircuitBreakerMaxParallelRequests** | Pointer to **NullableInt32** | The most requests, active and waiting, the Gateway API route has open at once to the service: new ones get a 503. &#x60;null&#x60; (the default) or 0: no limit.  | [optional] 
**NetworkGatewayApiTcpKeepaliveIdleTimeSeconds** | Pointer to **NullableInt32** | How long, in seconds, a connection from the Gateway API route to the service stays idle before the first TCP keepalive probe. &#x60;null&#x60; (the default) or 0: the gateway&#39;s default.  | [optional] 
**NetworkGatewayApiTcpKeepaliveIntervalSeconds** | Pointer to **NullableInt32** | The time, in seconds, between two TCP keepalive probes on an idle connection from the Gateway API route to the service. &#x60;null&#x60; (the default) or 0: the gateway&#39;s default.  | [optional] 
**NetworkGatewayApiHttpRequestTimeoutSeconds** | Pointer to **NullableInt32** | Sets a timeout (in seconds) for requests proxied through the Gateway API route. | [optional] 
**NetworkGatewayApiHttpConnectionIdleTimeoutSeconds** | Pointer to **NullableInt32** | Sets the idle timeout (in seconds) for HTTP connections proxied through the Gateway API route. | [optional] 
**NetworkGatewayApiHttpMaxStreamDurationSeconds** | Pointer to **NullableInt32** | How long, in seconds, an HTTP stream proxied through the Gateway API route may last, even while data goes through it: the gateway closes it after that (Envoy&#39;s &#x60;max_stream_duration&#x60;). &#x60;null&#x60; (the default) or 0: the cluster&#39;s &#x60;envoy.gateway_api.http_max_stream_duration_seconds&#x60;, or the gateway&#39;s default when the cluster has none.  | [optional] 
**NetworkGatewayApiRetryNumRetries** | Pointer to **NullableInt32** | Sets the number of retry attempts for requests proxied through the Gateway API route. | [optional] 
**NetworkGatewayApiRetryRetryOn** | Pointer to **NullableString** | Comma-separated retry triggers (for example connect-failure,reset,refused-stream,retriable-status-codes) for requests proxied through the Gateway API route. | [optional] 
**NetworkGatewayApiRetryHttpStatusCodes** | Pointer to **NullableString** | Comma-separated HTTP status codes (100..599) retried when retry_on includes retriable-status-codes. | [optional] 
**NetworkGatewayApiRetryPerTryTimeoutSeconds** | Pointer to **NullableInt32** | Sets the timeout (in seconds) applied to each retry attempt for requests proxied through the Gateway API route. | [optional] 
**HpaCpuAverageUtilizationPercent** | Pointer to **int32** | Percentage value of cpu usage at which point pods should scale up. | [optional] 
**HpaMemoryAverageUtilizationPercent** | Pointer to **NullableInt32** | Percentage value of memory usage at which point pods should scale up. | [optional] 
**SecurityServiceAccountName** | Pointer to **string** | Allows you to set an existing Kubernetes service account name  | [optional] 
**SecurityAutomountServiceAccountToken** | Pointer to **bool** | Automount Kubernetes service account token to have access to Kubernetes API from pods  | [optional] 
**SecurityReadOnlyRootFilesystem** | Pointer to **bool** | Mounts the container&#39;s root filesystem as read-only  | [optional] 
**ResourcesOverrideLimitCpuInMilli** | Pointer to **NullableInt32** | The most CPU one instance of the service may use, in millicores (1000 is one vCPU). It must be at least the CPU the service reserves, or -1 to remove the limit: the instance may then use all the CPU of its node. &#x60;null&#x60; (the default): the CPU the service reserves. Setting it needs the cluster setting &#x60;allow_service_cpu_overcommit&#x60; to be true.  | [optional] 
**ResourcesOverrideLimitRamInMib** | Pointer to **NullableInt32** | The most memory one instance of the service may use, in MiB: above it, the instance is killed. It must be at least the memory the service reserves. &#x60;null&#x60; (the default): the memory the service reserves. Setting it needs the cluster setting &#x60;allow_service_ram_overcommit&#x60; to be true.  | [optional] 
**NetworkDnsNdots** | Pointer to **NullableInt32** | The DNS &#x60;ndots&#x60; option of the service&#39;s pods: a name with fewer dots than this is first looked up with the cluster&#39;s search domains appended. A value of 1 saves DNS queries for a service that mostly calls outside domains. &#x60;null&#x60; (the default): the Kubernetes default, 5.  | [optional] 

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

### GetWarnings

`func (o *ApplicationAdvancedSettings) GetWarnings() []AdvancedSettingsWarning`

GetWarnings returns the Warnings field if non-nil, zero value otherwise.

### GetWarningsOk

`func (o *ApplicationAdvancedSettings) GetWarningsOk() (*[]AdvancedSettingsWarning, bool)`

GetWarningsOk returns a tuple with the Warnings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarnings

`func (o *ApplicationAdvancedSettings) SetWarnings(v []AdvancedSettingsWarning)`

SetWarnings sets Warnings field to given value.

### HasWarnings

`func (o *ApplicationAdvancedSettings) HasWarnings() bool`

HasWarnings returns a boolean if a field has been set.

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

### GetNetworkIngressProxyRequestBuffering

`func (o *ApplicationAdvancedSettings) GetNetworkIngressProxyRequestBuffering() string`

GetNetworkIngressProxyRequestBuffering returns the NetworkIngressProxyRequestBuffering field if non-nil, zero value otherwise.

### GetNetworkIngressProxyRequestBufferingOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressProxyRequestBufferingOk() (*string, bool)`

GetNetworkIngressProxyRequestBufferingOk returns a tuple with the NetworkIngressProxyRequestBuffering field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressProxyRequestBuffering

`func (o *ApplicationAdvancedSettings) SetNetworkIngressProxyRequestBuffering(v string)`

SetNetworkIngressProxyRequestBuffering sets NetworkIngressProxyRequestBuffering field to given value.

### HasNetworkIngressProxyRequestBuffering

`func (o *ApplicationAdvancedSettings) HasNetworkIngressProxyRequestBuffering() bool`

HasNetworkIngressProxyRequestBuffering returns a boolean if a field has been set.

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

### GetNetworkIngressAddHeaders

`func (o *ApplicationAdvancedSettings) GetNetworkIngressAddHeaders() map[string]string`

GetNetworkIngressAddHeaders returns the NetworkIngressAddHeaders field if non-nil, zero value otherwise.

### GetNetworkIngressAddHeadersOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressAddHeadersOk() (*map[string]string, bool)`

GetNetworkIngressAddHeadersOk returns a tuple with the NetworkIngressAddHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressAddHeaders

`func (o *ApplicationAdvancedSettings) SetNetworkIngressAddHeaders(v map[string]string)`

SetNetworkIngressAddHeaders sets NetworkIngressAddHeaders field to given value.

### HasNetworkIngressAddHeaders

`func (o *ApplicationAdvancedSettings) HasNetworkIngressAddHeaders() bool`

HasNetworkIngressAddHeaders returns a boolean if a field has been set.

### GetNetworkIngressProxySetHeaders

`func (o *ApplicationAdvancedSettings) GetNetworkIngressProxySetHeaders() map[string]string`

GetNetworkIngressProxySetHeaders returns the NetworkIngressProxySetHeaders field if non-nil, zero value otherwise.

### GetNetworkIngressProxySetHeadersOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressProxySetHeadersOk() (*map[string]string, bool)`

GetNetworkIngressProxySetHeadersOk returns a tuple with the NetworkIngressProxySetHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressProxySetHeaders

`func (o *ApplicationAdvancedSettings) SetNetworkIngressProxySetHeaders(v map[string]string)`

SetNetworkIngressProxySetHeaders sets NetworkIngressProxySetHeaders field to given value.

### HasNetworkIngressProxySetHeaders

`func (o *ApplicationAdvancedSettings) HasNetworkIngressProxySetHeaders() bool`

HasNetworkIngressProxySetHeaders returns a boolean if a field has been set.

### GetNetworkIngressNginxLimitRpm

`func (o *ApplicationAdvancedSettings) GetNetworkIngressNginxLimitRpm() int32`

GetNetworkIngressNginxLimitRpm returns the NetworkIngressNginxLimitRpm field if non-nil, zero value otherwise.

### GetNetworkIngressNginxLimitRpmOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressNginxLimitRpmOk() (*int32, bool)`

GetNetworkIngressNginxLimitRpmOk returns a tuple with the NetworkIngressNginxLimitRpm field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressNginxLimitRpm

`func (o *ApplicationAdvancedSettings) SetNetworkIngressNginxLimitRpm(v int32)`

SetNetworkIngressNginxLimitRpm sets NetworkIngressNginxLimitRpm field to given value.

### HasNetworkIngressNginxLimitRpm

`func (o *ApplicationAdvancedSettings) HasNetworkIngressNginxLimitRpm() bool`

HasNetworkIngressNginxLimitRpm returns a boolean if a field has been set.

### SetNetworkIngressNginxLimitRpmNil

`func (o *ApplicationAdvancedSettings) SetNetworkIngressNginxLimitRpmNil(b bool)`

 SetNetworkIngressNginxLimitRpmNil sets the value for NetworkIngressNginxLimitRpm to be an explicit nil

### UnsetNetworkIngressNginxLimitRpm
`func (o *ApplicationAdvancedSettings) UnsetNetworkIngressNginxLimitRpm()`

UnsetNetworkIngressNginxLimitRpm ensures that no value is present for NetworkIngressNginxLimitRpm, not even an explicit nil
### GetNetworkIngressNginxLimitRps

`func (o *ApplicationAdvancedSettings) GetNetworkIngressNginxLimitRps() int32`

GetNetworkIngressNginxLimitRps returns the NetworkIngressNginxLimitRps field if non-nil, zero value otherwise.

### GetNetworkIngressNginxLimitRpsOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressNginxLimitRpsOk() (*int32, bool)`

GetNetworkIngressNginxLimitRpsOk returns a tuple with the NetworkIngressNginxLimitRps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressNginxLimitRps

`func (o *ApplicationAdvancedSettings) SetNetworkIngressNginxLimitRps(v int32)`

SetNetworkIngressNginxLimitRps sets NetworkIngressNginxLimitRps field to given value.

### HasNetworkIngressNginxLimitRps

`func (o *ApplicationAdvancedSettings) HasNetworkIngressNginxLimitRps() bool`

HasNetworkIngressNginxLimitRps returns a boolean if a field has been set.

### SetNetworkIngressNginxLimitRpsNil

`func (o *ApplicationAdvancedSettings) SetNetworkIngressNginxLimitRpsNil(b bool)`

 SetNetworkIngressNginxLimitRpsNil sets the value for NetworkIngressNginxLimitRps to be an explicit nil

### UnsetNetworkIngressNginxLimitRps
`func (o *ApplicationAdvancedSettings) UnsetNetworkIngressNginxLimitRps()`

UnsetNetworkIngressNginxLimitRps ensures that no value is present for NetworkIngressNginxLimitRps, not even an explicit nil
### GetNetworkIngressNginxLimitBurstMultiplier

`func (o *ApplicationAdvancedSettings) GetNetworkIngressNginxLimitBurstMultiplier() int32`

GetNetworkIngressNginxLimitBurstMultiplier returns the NetworkIngressNginxLimitBurstMultiplier field if non-nil, zero value otherwise.

### GetNetworkIngressNginxLimitBurstMultiplierOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressNginxLimitBurstMultiplierOk() (*int32, bool)`

GetNetworkIngressNginxLimitBurstMultiplierOk returns a tuple with the NetworkIngressNginxLimitBurstMultiplier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressNginxLimitBurstMultiplier

`func (o *ApplicationAdvancedSettings) SetNetworkIngressNginxLimitBurstMultiplier(v int32)`

SetNetworkIngressNginxLimitBurstMultiplier sets NetworkIngressNginxLimitBurstMultiplier field to given value.

### HasNetworkIngressNginxLimitBurstMultiplier

`func (o *ApplicationAdvancedSettings) HasNetworkIngressNginxLimitBurstMultiplier() bool`

HasNetworkIngressNginxLimitBurstMultiplier returns a boolean if a field has been set.

### SetNetworkIngressNginxLimitBurstMultiplierNil

`func (o *ApplicationAdvancedSettings) SetNetworkIngressNginxLimitBurstMultiplierNil(b bool)`

 SetNetworkIngressNginxLimitBurstMultiplierNil sets the value for NetworkIngressNginxLimitBurstMultiplier to be an explicit nil

### UnsetNetworkIngressNginxLimitBurstMultiplier
`func (o *ApplicationAdvancedSettings) UnsetNetworkIngressNginxLimitBurstMultiplier()`

UnsetNetworkIngressNginxLimitBurstMultiplier ensures that no value is present for NetworkIngressNginxLimitBurstMultiplier, not even an explicit nil
### GetNetworkIngressNginxLimitConnections

`func (o *ApplicationAdvancedSettings) GetNetworkIngressNginxLimitConnections() int32`

GetNetworkIngressNginxLimitConnections returns the NetworkIngressNginxLimitConnections field if non-nil, zero value otherwise.

### GetNetworkIngressNginxLimitConnectionsOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressNginxLimitConnectionsOk() (*int32, bool)`

GetNetworkIngressNginxLimitConnectionsOk returns a tuple with the NetworkIngressNginxLimitConnections field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressNginxLimitConnections

`func (o *ApplicationAdvancedSettings) SetNetworkIngressNginxLimitConnections(v int32)`

SetNetworkIngressNginxLimitConnections sets NetworkIngressNginxLimitConnections field to given value.

### HasNetworkIngressNginxLimitConnections

`func (o *ApplicationAdvancedSettings) HasNetworkIngressNginxLimitConnections() bool`

HasNetworkIngressNginxLimitConnections returns a boolean if a field has been set.

### SetNetworkIngressNginxLimitConnectionsNil

`func (o *ApplicationAdvancedSettings) SetNetworkIngressNginxLimitConnectionsNil(b bool)`

 SetNetworkIngressNginxLimitConnectionsNil sets the value for NetworkIngressNginxLimitConnections to be an explicit nil

### UnsetNetworkIngressNginxLimitConnections
`func (o *ApplicationAdvancedSettings) UnsetNetworkIngressNginxLimitConnections()`

UnsetNetworkIngressNginxLimitConnections ensures that no value is present for NetworkIngressNginxLimitConnections, not even an explicit nil
### GetNetworkIngressNginxControllerServerSnippet

`func (o *ApplicationAdvancedSettings) GetNetworkIngressNginxControllerServerSnippet() string`

GetNetworkIngressNginxControllerServerSnippet returns the NetworkIngressNginxControllerServerSnippet field if non-nil, zero value otherwise.

### GetNetworkIngressNginxControllerServerSnippetOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressNginxControllerServerSnippetOk() (*string, bool)`

GetNetworkIngressNginxControllerServerSnippetOk returns a tuple with the NetworkIngressNginxControllerServerSnippet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressNginxControllerServerSnippet

`func (o *ApplicationAdvancedSettings) SetNetworkIngressNginxControllerServerSnippet(v string)`

SetNetworkIngressNginxControllerServerSnippet sets NetworkIngressNginxControllerServerSnippet field to given value.

### HasNetworkIngressNginxControllerServerSnippet

`func (o *ApplicationAdvancedSettings) HasNetworkIngressNginxControllerServerSnippet() bool`

HasNetworkIngressNginxControllerServerSnippet returns a boolean if a field has been set.

### SetNetworkIngressNginxControllerServerSnippetNil

`func (o *ApplicationAdvancedSettings) SetNetworkIngressNginxControllerServerSnippetNil(b bool)`

 SetNetworkIngressNginxControllerServerSnippetNil sets the value for NetworkIngressNginxControllerServerSnippet to be an explicit nil

### UnsetNetworkIngressNginxControllerServerSnippet
`func (o *ApplicationAdvancedSettings) UnsetNetworkIngressNginxControllerServerSnippet()`

UnsetNetworkIngressNginxControllerServerSnippet ensures that no value is present for NetworkIngressNginxControllerServerSnippet, not even an explicit nil
### GetNetworkIngressNginxControllerConfigurationSnippet

`func (o *ApplicationAdvancedSettings) GetNetworkIngressNginxControllerConfigurationSnippet() string`

GetNetworkIngressNginxControllerConfigurationSnippet returns the NetworkIngressNginxControllerConfigurationSnippet field if non-nil, zero value otherwise.

### GetNetworkIngressNginxControllerConfigurationSnippetOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressNginxControllerConfigurationSnippetOk() (*string, bool)`

GetNetworkIngressNginxControllerConfigurationSnippetOk returns a tuple with the NetworkIngressNginxControllerConfigurationSnippet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressNginxControllerConfigurationSnippet

`func (o *ApplicationAdvancedSettings) SetNetworkIngressNginxControllerConfigurationSnippet(v string)`

SetNetworkIngressNginxControllerConfigurationSnippet sets NetworkIngressNginxControllerConfigurationSnippet field to given value.

### HasNetworkIngressNginxControllerConfigurationSnippet

`func (o *ApplicationAdvancedSettings) HasNetworkIngressNginxControllerConfigurationSnippet() bool`

HasNetworkIngressNginxControllerConfigurationSnippet returns a boolean if a field has been set.

### SetNetworkIngressNginxControllerConfigurationSnippetNil

`func (o *ApplicationAdvancedSettings) SetNetworkIngressNginxControllerConfigurationSnippetNil(b bool)`

 SetNetworkIngressNginxControllerConfigurationSnippetNil sets the value for NetworkIngressNginxControllerConfigurationSnippet to be an explicit nil

### UnsetNetworkIngressNginxControllerConfigurationSnippet
`func (o *ApplicationAdvancedSettings) UnsetNetworkIngressNginxControllerConfigurationSnippet()`

UnsetNetworkIngressNginxControllerConfigurationSnippet ensures that no value is present for NetworkIngressNginxControllerConfigurationSnippet, not even an explicit nil
### GetNetworkIngressNginxCustomHttpErrors

`func (o *ApplicationAdvancedSettings) GetNetworkIngressNginxCustomHttpErrors() string`

GetNetworkIngressNginxCustomHttpErrors returns the NetworkIngressNginxCustomHttpErrors field if non-nil, zero value otherwise.

### GetNetworkIngressNginxCustomHttpErrorsOk

`func (o *ApplicationAdvancedSettings) GetNetworkIngressNginxCustomHttpErrorsOk() (*string, bool)`

GetNetworkIngressNginxCustomHttpErrorsOk returns a tuple with the NetworkIngressNginxCustomHttpErrors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressNginxCustomHttpErrors

`func (o *ApplicationAdvancedSettings) SetNetworkIngressNginxCustomHttpErrors(v string)`

SetNetworkIngressNginxCustomHttpErrors sets NetworkIngressNginxCustomHttpErrors field to given value.

### HasNetworkIngressNginxCustomHttpErrors

`func (o *ApplicationAdvancedSettings) HasNetworkIngressNginxCustomHttpErrors() bool`

HasNetworkIngressNginxCustomHttpErrors returns a boolean if a field has been set.

### SetNetworkIngressNginxCustomHttpErrorsNil

`func (o *ApplicationAdvancedSettings) SetNetworkIngressNginxCustomHttpErrorsNil(b bool)`

 SetNetworkIngressNginxCustomHttpErrorsNil sets the value for NetworkIngressNginxCustomHttpErrors to be an explicit nil

### UnsetNetworkIngressNginxCustomHttpErrors
`func (o *ApplicationAdvancedSettings) UnsetNetworkIngressNginxCustomHttpErrors()`

UnsetNetworkIngressNginxCustomHttpErrors ensures that no value is present for NetworkIngressNginxCustomHttpErrors, not even an explicit nil
### GetNetworkGatewayApiEnableStickySession

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiEnableStickySession() bool`

GetNetworkGatewayApiEnableStickySession returns the NetworkGatewayApiEnableStickySession field if non-nil, zero value otherwise.

### GetNetworkGatewayApiEnableStickySessionOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiEnableStickySessionOk() (*bool, bool)`

GetNetworkGatewayApiEnableStickySessionOk returns a tuple with the NetworkGatewayApiEnableStickySession field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiEnableStickySession

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiEnableStickySession(v bool)`

SetNetworkGatewayApiEnableStickySession sets NetworkGatewayApiEnableStickySession field to given value.

### HasNetworkGatewayApiEnableStickySession

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiEnableStickySession() bool`

HasNetworkGatewayApiEnableStickySession returns a boolean if a field has been set.

### GetNetworkGatewayApiStickySessionType

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiStickySessionType() string`

GetNetworkGatewayApiStickySessionType returns the NetworkGatewayApiStickySessionType field if non-nil, zero value otherwise.

### GetNetworkGatewayApiStickySessionTypeOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiStickySessionTypeOk() (*string, bool)`

GetNetworkGatewayApiStickySessionTypeOk returns a tuple with the NetworkGatewayApiStickySessionType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiStickySessionType

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiStickySessionType(v string)`

SetNetworkGatewayApiStickySessionType sets NetworkGatewayApiStickySessionType field to given value.

### HasNetworkGatewayApiStickySessionType

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiStickySessionType() bool`

HasNetworkGatewayApiStickySessionType returns a boolean if a field has been set.

### GetNetworkGatewayApiForceSslRedirect

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiForceSslRedirect() bool`

GetNetworkGatewayApiForceSslRedirect returns the NetworkGatewayApiForceSslRedirect field if non-nil, zero value otherwise.

### GetNetworkGatewayApiForceSslRedirectOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiForceSslRedirectOk() (*bool, bool)`

GetNetworkGatewayApiForceSslRedirectOk returns a tuple with the NetworkGatewayApiForceSslRedirect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiForceSslRedirect

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiForceSslRedirect(v bool)`

SetNetworkGatewayApiForceSslRedirect sets NetworkGatewayApiForceSslRedirect field to given value.

### HasNetworkGatewayApiForceSslRedirect

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiForceSslRedirect() bool`

HasNetworkGatewayApiForceSslRedirect returns a boolean if a field has been set.

### GetNetworkGatewayApiEnableCors

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiEnableCors() bool`

GetNetworkGatewayApiEnableCors returns the NetworkGatewayApiEnableCors field if non-nil, zero value otherwise.

### GetNetworkGatewayApiEnableCorsOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiEnableCorsOk() (*bool, bool)`

GetNetworkGatewayApiEnableCorsOk returns a tuple with the NetworkGatewayApiEnableCors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiEnableCors

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiEnableCors(v bool)`

SetNetworkGatewayApiEnableCors sets NetworkGatewayApiEnableCors field to given value.

### HasNetworkGatewayApiEnableCors

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiEnableCors() bool`

HasNetworkGatewayApiEnableCors returns a boolean if a field has been set.

### GetNetworkGatewayApiCorsAllowOrigin

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiCorsAllowOrigin() string`

GetNetworkGatewayApiCorsAllowOrigin returns the NetworkGatewayApiCorsAllowOrigin field if non-nil, zero value otherwise.

### GetNetworkGatewayApiCorsAllowOriginOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiCorsAllowOriginOk() (*string, bool)`

GetNetworkGatewayApiCorsAllowOriginOk returns a tuple with the NetworkGatewayApiCorsAllowOrigin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiCorsAllowOrigin

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiCorsAllowOrigin(v string)`

SetNetworkGatewayApiCorsAllowOrigin sets NetworkGatewayApiCorsAllowOrigin field to given value.

### HasNetworkGatewayApiCorsAllowOrigin

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiCorsAllowOrigin() bool`

HasNetworkGatewayApiCorsAllowOrigin returns a boolean if a field has been set.

### GetNetworkGatewayApiCorsAllowMethods

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiCorsAllowMethods() string`

GetNetworkGatewayApiCorsAllowMethods returns the NetworkGatewayApiCorsAllowMethods field if non-nil, zero value otherwise.

### GetNetworkGatewayApiCorsAllowMethodsOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiCorsAllowMethodsOk() (*string, bool)`

GetNetworkGatewayApiCorsAllowMethodsOk returns a tuple with the NetworkGatewayApiCorsAllowMethods field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiCorsAllowMethods

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiCorsAllowMethods(v string)`

SetNetworkGatewayApiCorsAllowMethods sets NetworkGatewayApiCorsAllowMethods field to given value.

### HasNetworkGatewayApiCorsAllowMethods

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiCorsAllowMethods() bool`

HasNetworkGatewayApiCorsAllowMethods returns a boolean if a field has been set.

### GetNetworkGatewayApiCorsAllowHeaders

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiCorsAllowHeaders() string`

GetNetworkGatewayApiCorsAllowHeaders returns the NetworkGatewayApiCorsAllowHeaders field if non-nil, zero value otherwise.

### GetNetworkGatewayApiCorsAllowHeadersOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiCorsAllowHeadersOk() (*string, bool)`

GetNetworkGatewayApiCorsAllowHeadersOk returns a tuple with the NetworkGatewayApiCorsAllowHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiCorsAllowHeaders

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiCorsAllowHeaders(v string)`

SetNetworkGatewayApiCorsAllowHeaders sets NetworkGatewayApiCorsAllowHeaders field to given value.

### HasNetworkGatewayApiCorsAllowHeaders

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiCorsAllowHeaders() bool`

HasNetworkGatewayApiCorsAllowHeaders returns a boolean if a field has been set.

### GetNetworkGatewayApiWhitelistSourceRange

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiWhitelistSourceRange() string`

GetNetworkGatewayApiWhitelistSourceRange returns the NetworkGatewayApiWhitelistSourceRange field if non-nil, zero value otherwise.

### GetNetworkGatewayApiWhitelistSourceRangeOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiWhitelistSourceRangeOk() (*string, bool)`

GetNetworkGatewayApiWhitelistSourceRangeOk returns a tuple with the NetworkGatewayApiWhitelistSourceRange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiWhitelistSourceRange

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiWhitelistSourceRange(v string)`

SetNetworkGatewayApiWhitelistSourceRange sets NetworkGatewayApiWhitelistSourceRange field to given value.

### HasNetworkGatewayApiWhitelistSourceRange

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiWhitelistSourceRange() bool`

HasNetworkGatewayApiWhitelistSourceRange returns a boolean if a field has been set.

### GetNetworkGatewayApiDenylistSourceRange

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiDenylistSourceRange() string`

GetNetworkGatewayApiDenylistSourceRange returns the NetworkGatewayApiDenylistSourceRange field if non-nil, zero value otherwise.

### GetNetworkGatewayApiDenylistSourceRangeOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiDenylistSourceRangeOk() (*string, bool)`

GetNetworkGatewayApiDenylistSourceRangeOk returns a tuple with the NetworkGatewayApiDenylistSourceRange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiDenylistSourceRange

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiDenylistSourceRange(v string)`

SetNetworkGatewayApiDenylistSourceRange sets NetworkGatewayApiDenylistSourceRange field to given value.

### HasNetworkGatewayApiDenylistSourceRange

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiDenylistSourceRange() bool`

HasNetworkGatewayApiDenylistSourceRange returns a boolean if a field has been set.

### GetNetworkGatewayApiBasicAuthEnvVar

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiBasicAuthEnvVar() string`

GetNetworkGatewayApiBasicAuthEnvVar returns the NetworkGatewayApiBasicAuthEnvVar field if non-nil, zero value otherwise.

### GetNetworkGatewayApiBasicAuthEnvVarOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiBasicAuthEnvVarOk() (*string, bool)`

GetNetworkGatewayApiBasicAuthEnvVarOk returns a tuple with the NetworkGatewayApiBasicAuthEnvVar field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiBasicAuthEnvVar

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiBasicAuthEnvVar(v string)`

SetNetworkGatewayApiBasicAuthEnvVar sets NetworkGatewayApiBasicAuthEnvVar field to given value.

### HasNetworkGatewayApiBasicAuthEnvVar

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiBasicAuthEnvVar() bool`

HasNetworkGatewayApiBasicAuthEnvVar returns a boolean if a field has been set.

### GetNetworkGatewayApiRouteLimitRpm

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiRouteLimitRpm() int32`

GetNetworkGatewayApiRouteLimitRpm returns the NetworkGatewayApiRouteLimitRpm field if non-nil, zero value otherwise.

### GetNetworkGatewayApiRouteLimitRpmOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiRouteLimitRpmOk() (*int32, bool)`

GetNetworkGatewayApiRouteLimitRpmOk returns a tuple with the NetworkGatewayApiRouteLimitRpm field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiRouteLimitRpm

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiRouteLimitRpm(v int32)`

SetNetworkGatewayApiRouteLimitRpm sets NetworkGatewayApiRouteLimitRpm field to given value.

### HasNetworkGatewayApiRouteLimitRpm

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiRouteLimitRpm() bool`

HasNetworkGatewayApiRouteLimitRpm returns a boolean if a field has been set.

### SetNetworkGatewayApiRouteLimitRpmNil

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiRouteLimitRpmNil(b bool)`

 SetNetworkGatewayApiRouteLimitRpmNil sets the value for NetworkGatewayApiRouteLimitRpm to be an explicit nil

### UnsetNetworkGatewayApiRouteLimitRpm
`func (o *ApplicationAdvancedSettings) UnsetNetworkGatewayApiRouteLimitRpm()`

UnsetNetworkGatewayApiRouteLimitRpm ensures that no value is present for NetworkGatewayApiRouteLimitRpm, not even an explicit nil
### GetNetworkGatewayApiRouteLimitRps

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiRouteLimitRps() int32`

GetNetworkGatewayApiRouteLimitRps returns the NetworkGatewayApiRouteLimitRps field if non-nil, zero value otherwise.

### GetNetworkGatewayApiRouteLimitRpsOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiRouteLimitRpsOk() (*int32, bool)`

GetNetworkGatewayApiRouteLimitRpsOk returns a tuple with the NetworkGatewayApiRouteLimitRps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiRouteLimitRps

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiRouteLimitRps(v int32)`

SetNetworkGatewayApiRouteLimitRps sets NetworkGatewayApiRouteLimitRps field to given value.

### HasNetworkGatewayApiRouteLimitRps

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiRouteLimitRps() bool`

HasNetworkGatewayApiRouteLimitRps returns a boolean if a field has been set.

### SetNetworkGatewayApiRouteLimitRpsNil

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiRouteLimitRpsNil(b bool)`

 SetNetworkGatewayApiRouteLimitRpsNil sets the value for NetworkGatewayApiRouteLimitRps to be an explicit nil

### UnsetNetworkGatewayApiRouteLimitRps
`func (o *ApplicationAdvancedSettings) UnsetNetworkGatewayApiRouteLimitRps()`

UnsetNetworkGatewayApiRouteLimitRps ensures that no value is present for NetworkGatewayApiRouteLimitRps, not even an explicit nil
### GetNetworkGatewayApiRouteLimitSourceCidrs

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiRouteLimitSourceCidrs() string`

GetNetworkGatewayApiRouteLimitSourceCidrs returns the NetworkGatewayApiRouteLimitSourceCidrs field if non-nil, zero value otherwise.

### GetNetworkGatewayApiRouteLimitSourceCidrsOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiRouteLimitSourceCidrsOk() (*string, bool)`

GetNetworkGatewayApiRouteLimitSourceCidrsOk returns a tuple with the NetworkGatewayApiRouteLimitSourceCidrs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiRouteLimitSourceCidrs

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiRouteLimitSourceCidrs(v string)`

SetNetworkGatewayApiRouteLimitSourceCidrs sets NetworkGatewayApiRouteLimitSourceCidrs field to given value.

### HasNetworkGatewayApiRouteLimitSourceCidrs

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiRouteLimitSourceCidrs() bool`

HasNetworkGatewayApiRouteLimitSourceCidrs returns a boolean if a field has been set.

### GetNetworkGatewayApiRouteLimitHeaders

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiRouteLimitHeaders() string`

GetNetworkGatewayApiRouteLimitHeaders returns the NetworkGatewayApiRouteLimitHeaders field if non-nil, zero value otherwise.

### GetNetworkGatewayApiRouteLimitHeadersOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiRouteLimitHeadersOk() (*string, bool)`

GetNetworkGatewayApiRouteLimitHeadersOk returns a tuple with the NetworkGatewayApiRouteLimitHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiRouteLimitHeaders

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiRouteLimitHeaders(v string)`

SetNetworkGatewayApiRouteLimitHeaders sets NetworkGatewayApiRouteLimitHeaders field to given value.

### HasNetworkGatewayApiRouteLimitHeaders

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiRouteLimitHeaders() bool`

HasNetworkGatewayApiRouteLimitHeaders returns a boolean if a field has been set.

### GetNetworkGatewayApiAddHeaders

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiAddHeaders() map[string]string`

GetNetworkGatewayApiAddHeaders returns the NetworkGatewayApiAddHeaders field if non-nil, zero value otherwise.

### GetNetworkGatewayApiAddHeadersOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiAddHeadersOk() (*map[string]string, bool)`

GetNetworkGatewayApiAddHeadersOk returns a tuple with the NetworkGatewayApiAddHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiAddHeaders

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiAddHeaders(v map[string]string)`

SetNetworkGatewayApiAddHeaders sets NetworkGatewayApiAddHeaders field to given value.

### HasNetworkGatewayApiAddHeaders

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiAddHeaders() bool`

HasNetworkGatewayApiAddHeaders returns a boolean if a field has been set.

### GetNetworkGatewayApiProxySetHeaders

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiProxySetHeaders() map[string]string`

GetNetworkGatewayApiProxySetHeaders returns the NetworkGatewayApiProxySetHeaders field if non-nil, zero value otherwise.

### GetNetworkGatewayApiProxySetHeadersOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiProxySetHeadersOk() (*map[string]string, bool)`

GetNetworkGatewayApiProxySetHeadersOk returns a tuple with the NetworkGatewayApiProxySetHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiProxySetHeaders

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiProxySetHeaders(v map[string]string)`

SetNetworkGatewayApiProxySetHeaders sets NetworkGatewayApiProxySetHeaders field to given value.

### HasNetworkGatewayApiProxySetHeaders

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiProxySetHeaders() bool`

HasNetworkGatewayApiProxySetHeaders returns a boolean if a field has been set.

### GetNetworkGatewayApiCustomHttpErrors

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiCustomHttpErrors() string`

GetNetworkGatewayApiCustomHttpErrors returns the NetworkGatewayApiCustomHttpErrors field if non-nil, zero value otherwise.

### GetNetworkGatewayApiCustomHttpErrorsOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiCustomHttpErrorsOk() (*string, bool)`

GetNetworkGatewayApiCustomHttpErrorsOk returns a tuple with the NetworkGatewayApiCustomHttpErrors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiCustomHttpErrors

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiCustomHttpErrors(v string)`

SetNetworkGatewayApiCustomHttpErrors sets NetworkGatewayApiCustomHttpErrors field to given value.

### HasNetworkGatewayApiCustomHttpErrors

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiCustomHttpErrors() bool`

HasNetworkGatewayApiCustomHttpErrors returns a boolean if a field has been set.

### SetNetworkGatewayApiCustomHttpErrorsNil

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiCustomHttpErrorsNil(b bool)`

 SetNetworkGatewayApiCustomHttpErrorsNil sets the value for NetworkGatewayApiCustomHttpErrors to be an explicit nil

### UnsetNetworkGatewayApiCustomHttpErrors
`func (o *ApplicationAdvancedSettings) UnsetNetworkGatewayApiCustomHttpErrors()`

UnsetNetworkGatewayApiCustomHttpErrors ensures that no value is present for NetworkGatewayApiCustomHttpErrors, not even an explicit nil
### GetNetworkGatewayApiCircuitBreakerMaxConnections

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiCircuitBreakerMaxConnections() int32`

GetNetworkGatewayApiCircuitBreakerMaxConnections returns the NetworkGatewayApiCircuitBreakerMaxConnections field if non-nil, zero value otherwise.

### GetNetworkGatewayApiCircuitBreakerMaxConnectionsOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiCircuitBreakerMaxConnectionsOk() (*int32, bool)`

GetNetworkGatewayApiCircuitBreakerMaxConnectionsOk returns a tuple with the NetworkGatewayApiCircuitBreakerMaxConnections field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiCircuitBreakerMaxConnections

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiCircuitBreakerMaxConnections(v int32)`

SetNetworkGatewayApiCircuitBreakerMaxConnections sets NetworkGatewayApiCircuitBreakerMaxConnections field to given value.

### HasNetworkGatewayApiCircuitBreakerMaxConnections

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiCircuitBreakerMaxConnections() bool`

HasNetworkGatewayApiCircuitBreakerMaxConnections returns a boolean if a field has been set.

### SetNetworkGatewayApiCircuitBreakerMaxConnectionsNil

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiCircuitBreakerMaxConnectionsNil(b bool)`

 SetNetworkGatewayApiCircuitBreakerMaxConnectionsNil sets the value for NetworkGatewayApiCircuitBreakerMaxConnections to be an explicit nil

### UnsetNetworkGatewayApiCircuitBreakerMaxConnections
`func (o *ApplicationAdvancedSettings) UnsetNetworkGatewayApiCircuitBreakerMaxConnections()`

UnsetNetworkGatewayApiCircuitBreakerMaxConnections ensures that no value is present for NetworkGatewayApiCircuitBreakerMaxConnections, not even an explicit nil
### GetNetworkGatewayApiCircuitBreakerMaxPendingRequests

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiCircuitBreakerMaxPendingRequests() int32`

GetNetworkGatewayApiCircuitBreakerMaxPendingRequests returns the NetworkGatewayApiCircuitBreakerMaxPendingRequests field if non-nil, zero value otherwise.

### GetNetworkGatewayApiCircuitBreakerMaxPendingRequestsOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiCircuitBreakerMaxPendingRequestsOk() (*int32, bool)`

GetNetworkGatewayApiCircuitBreakerMaxPendingRequestsOk returns a tuple with the NetworkGatewayApiCircuitBreakerMaxPendingRequests field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiCircuitBreakerMaxPendingRequests

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiCircuitBreakerMaxPendingRequests(v int32)`

SetNetworkGatewayApiCircuitBreakerMaxPendingRequests sets NetworkGatewayApiCircuitBreakerMaxPendingRequests field to given value.

### HasNetworkGatewayApiCircuitBreakerMaxPendingRequests

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiCircuitBreakerMaxPendingRequests() bool`

HasNetworkGatewayApiCircuitBreakerMaxPendingRequests returns a boolean if a field has been set.

### SetNetworkGatewayApiCircuitBreakerMaxPendingRequestsNil

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiCircuitBreakerMaxPendingRequestsNil(b bool)`

 SetNetworkGatewayApiCircuitBreakerMaxPendingRequestsNil sets the value for NetworkGatewayApiCircuitBreakerMaxPendingRequests to be an explicit nil

### UnsetNetworkGatewayApiCircuitBreakerMaxPendingRequests
`func (o *ApplicationAdvancedSettings) UnsetNetworkGatewayApiCircuitBreakerMaxPendingRequests()`

UnsetNetworkGatewayApiCircuitBreakerMaxPendingRequests ensures that no value is present for NetworkGatewayApiCircuitBreakerMaxPendingRequests, not even an explicit nil
### GetNetworkGatewayApiCircuitBreakerMaxParallelRequests

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiCircuitBreakerMaxParallelRequests() int32`

GetNetworkGatewayApiCircuitBreakerMaxParallelRequests returns the NetworkGatewayApiCircuitBreakerMaxParallelRequests field if non-nil, zero value otherwise.

### GetNetworkGatewayApiCircuitBreakerMaxParallelRequestsOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiCircuitBreakerMaxParallelRequestsOk() (*int32, bool)`

GetNetworkGatewayApiCircuitBreakerMaxParallelRequestsOk returns a tuple with the NetworkGatewayApiCircuitBreakerMaxParallelRequests field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiCircuitBreakerMaxParallelRequests

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiCircuitBreakerMaxParallelRequests(v int32)`

SetNetworkGatewayApiCircuitBreakerMaxParallelRequests sets NetworkGatewayApiCircuitBreakerMaxParallelRequests field to given value.

### HasNetworkGatewayApiCircuitBreakerMaxParallelRequests

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiCircuitBreakerMaxParallelRequests() bool`

HasNetworkGatewayApiCircuitBreakerMaxParallelRequests returns a boolean if a field has been set.

### SetNetworkGatewayApiCircuitBreakerMaxParallelRequestsNil

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiCircuitBreakerMaxParallelRequestsNil(b bool)`

 SetNetworkGatewayApiCircuitBreakerMaxParallelRequestsNil sets the value for NetworkGatewayApiCircuitBreakerMaxParallelRequests to be an explicit nil

### UnsetNetworkGatewayApiCircuitBreakerMaxParallelRequests
`func (o *ApplicationAdvancedSettings) UnsetNetworkGatewayApiCircuitBreakerMaxParallelRequests()`

UnsetNetworkGatewayApiCircuitBreakerMaxParallelRequests ensures that no value is present for NetworkGatewayApiCircuitBreakerMaxParallelRequests, not even an explicit nil
### GetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds() int32`

GetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds returns the NetworkGatewayApiTcpKeepaliveIdleTimeSeconds field if non-nil, zero value otherwise.

### GetNetworkGatewayApiTcpKeepaliveIdleTimeSecondsOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiTcpKeepaliveIdleTimeSecondsOk() (*int32, bool)`

GetNetworkGatewayApiTcpKeepaliveIdleTimeSecondsOk returns a tuple with the NetworkGatewayApiTcpKeepaliveIdleTimeSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds(v int32)`

SetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds sets NetworkGatewayApiTcpKeepaliveIdleTimeSeconds field to given value.

### HasNetworkGatewayApiTcpKeepaliveIdleTimeSeconds

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiTcpKeepaliveIdleTimeSeconds() bool`

HasNetworkGatewayApiTcpKeepaliveIdleTimeSeconds returns a boolean if a field has been set.

### SetNetworkGatewayApiTcpKeepaliveIdleTimeSecondsNil

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiTcpKeepaliveIdleTimeSecondsNil(b bool)`

 SetNetworkGatewayApiTcpKeepaliveIdleTimeSecondsNil sets the value for NetworkGatewayApiTcpKeepaliveIdleTimeSeconds to be an explicit nil

### UnsetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds
`func (o *ApplicationAdvancedSettings) UnsetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds()`

UnsetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds ensures that no value is present for NetworkGatewayApiTcpKeepaliveIdleTimeSeconds, not even an explicit nil
### GetNetworkGatewayApiTcpKeepaliveIntervalSeconds

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiTcpKeepaliveIntervalSeconds() int32`

GetNetworkGatewayApiTcpKeepaliveIntervalSeconds returns the NetworkGatewayApiTcpKeepaliveIntervalSeconds field if non-nil, zero value otherwise.

### GetNetworkGatewayApiTcpKeepaliveIntervalSecondsOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiTcpKeepaliveIntervalSecondsOk() (*int32, bool)`

GetNetworkGatewayApiTcpKeepaliveIntervalSecondsOk returns a tuple with the NetworkGatewayApiTcpKeepaliveIntervalSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiTcpKeepaliveIntervalSeconds

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiTcpKeepaliveIntervalSeconds(v int32)`

SetNetworkGatewayApiTcpKeepaliveIntervalSeconds sets NetworkGatewayApiTcpKeepaliveIntervalSeconds field to given value.

### HasNetworkGatewayApiTcpKeepaliveIntervalSeconds

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiTcpKeepaliveIntervalSeconds() bool`

HasNetworkGatewayApiTcpKeepaliveIntervalSeconds returns a boolean if a field has been set.

### SetNetworkGatewayApiTcpKeepaliveIntervalSecondsNil

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiTcpKeepaliveIntervalSecondsNil(b bool)`

 SetNetworkGatewayApiTcpKeepaliveIntervalSecondsNil sets the value for NetworkGatewayApiTcpKeepaliveIntervalSeconds to be an explicit nil

### UnsetNetworkGatewayApiTcpKeepaliveIntervalSeconds
`func (o *ApplicationAdvancedSettings) UnsetNetworkGatewayApiTcpKeepaliveIntervalSeconds()`

UnsetNetworkGatewayApiTcpKeepaliveIntervalSeconds ensures that no value is present for NetworkGatewayApiTcpKeepaliveIntervalSeconds, not even an explicit nil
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
### GetNetworkGatewayApiHttpMaxStreamDurationSeconds

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiHttpMaxStreamDurationSeconds() int32`

GetNetworkGatewayApiHttpMaxStreamDurationSeconds returns the NetworkGatewayApiHttpMaxStreamDurationSeconds field if non-nil, zero value otherwise.

### GetNetworkGatewayApiHttpMaxStreamDurationSecondsOk

`func (o *ApplicationAdvancedSettings) GetNetworkGatewayApiHttpMaxStreamDurationSecondsOk() (*int32, bool)`

GetNetworkGatewayApiHttpMaxStreamDurationSecondsOk returns a tuple with the NetworkGatewayApiHttpMaxStreamDurationSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiHttpMaxStreamDurationSeconds

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiHttpMaxStreamDurationSeconds(v int32)`

SetNetworkGatewayApiHttpMaxStreamDurationSeconds sets NetworkGatewayApiHttpMaxStreamDurationSeconds field to given value.

### HasNetworkGatewayApiHttpMaxStreamDurationSeconds

`func (o *ApplicationAdvancedSettings) HasNetworkGatewayApiHttpMaxStreamDurationSeconds() bool`

HasNetworkGatewayApiHttpMaxStreamDurationSeconds returns a boolean if a field has been set.

### SetNetworkGatewayApiHttpMaxStreamDurationSecondsNil

`func (o *ApplicationAdvancedSettings) SetNetworkGatewayApiHttpMaxStreamDurationSecondsNil(b bool)`

 SetNetworkGatewayApiHttpMaxStreamDurationSecondsNil sets the value for NetworkGatewayApiHttpMaxStreamDurationSeconds to be an explicit nil

### UnsetNetworkGatewayApiHttpMaxStreamDurationSeconds
`func (o *ApplicationAdvancedSettings) UnsetNetworkGatewayApiHttpMaxStreamDurationSeconds()`

UnsetNetworkGatewayApiHttpMaxStreamDurationSeconds ensures that no value is present for NetworkGatewayApiHttpMaxStreamDurationSeconds, not even an explicit nil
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

### GetResourcesOverrideLimitCpuInMilli

`func (o *ApplicationAdvancedSettings) GetResourcesOverrideLimitCpuInMilli() int32`

GetResourcesOverrideLimitCpuInMilli returns the ResourcesOverrideLimitCpuInMilli field if non-nil, zero value otherwise.

### GetResourcesOverrideLimitCpuInMilliOk

`func (o *ApplicationAdvancedSettings) GetResourcesOverrideLimitCpuInMilliOk() (*int32, bool)`

GetResourcesOverrideLimitCpuInMilliOk returns a tuple with the ResourcesOverrideLimitCpuInMilli field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourcesOverrideLimitCpuInMilli

`func (o *ApplicationAdvancedSettings) SetResourcesOverrideLimitCpuInMilli(v int32)`

SetResourcesOverrideLimitCpuInMilli sets ResourcesOverrideLimitCpuInMilli field to given value.

### HasResourcesOverrideLimitCpuInMilli

`func (o *ApplicationAdvancedSettings) HasResourcesOverrideLimitCpuInMilli() bool`

HasResourcesOverrideLimitCpuInMilli returns a boolean if a field has been set.

### SetResourcesOverrideLimitCpuInMilliNil

`func (o *ApplicationAdvancedSettings) SetResourcesOverrideLimitCpuInMilliNil(b bool)`

 SetResourcesOverrideLimitCpuInMilliNil sets the value for ResourcesOverrideLimitCpuInMilli to be an explicit nil

### UnsetResourcesOverrideLimitCpuInMilli
`func (o *ApplicationAdvancedSettings) UnsetResourcesOverrideLimitCpuInMilli()`

UnsetResourcesOverrideLimitCpuInMilli ensures that no value is present for ResourcesOverrideLimitCpuInMilli, not even an explicit nil
### GetResourcesOverrideLimitRamInMib

`func (o *ApplicationAdvancedSettings) GetResourcesOverrideLimitRamInMib() int32`

GetResourcesOverrideLimitRamInMib returns the ResourcesOverrideLimitRamInMib field if non-nil, zero value otherwise.

### GetResourcesOverrideLimitRamInMibOk

`func (o *ApplicationAdvancedSettings) GetResourcesOverrideLimitRamInMibOk() (*int32, bool)`

GetResourcesOverrideLimitRamInMibOk returns a tuple with the ResourcesOverrideLimitRamInMib field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourcesOverrideLimitRamInMib

`func (o *ApplicationAdvancedSettings) SetResourcesOverrideLimitRamInMib(v int32)`

SetResourcesOverrideLimitRamInMib sets ResourcesOverrideLimitRamInMib field to given value.

### HasResourcesOverrideLimitRamInMib

`func (o *ApplicationAdvancedSettings) HasResourcesOverrideLimitRamInMib() bool`

HasResourcesOverrideLimitRamInMib returns a boolean if a field has been set.

### SetResourcesOverrideLimitRamInMibNil

`func (o *ApplicationAdvancedSettings) SetResourcesOverrideLimitRamInMibNil(b bool)`

 SetResourcesOverrideLimitRamInMibNil sets the value for ResourcesOverrideLimitRamInMib to be an explicit nil

### UnsetResourcesOverrideLimitRamInMib
`func (o *ApplicationAdvancedSettings) UnsetResourcesOverrideLimitRamInMib()`

UnsetResourcesOverrideLimitRamInMib ensures that no value is present for ResourcesOverrideLimitRamInMib, not even an explicit nil
### GetNetworkDnsNdots

`func (o *ApplicationAdvancedSettings) GetNetworkDnsNdots() int32`

GetNetworkDnsNdots returns the NetworkDnsNdots field if non-nil, zero value otherwise.

### GetNetworkDnsNdotsOk

`func (o *ApplicationAdvancedSettings) GetNetworkDnsNdotsOk() (*int32, bool)`

GetNetworkDnsNdotsOk returns a tuple with the NetworkDnsNdots field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkDnsNdots

`func (o *ApplicationAdvancedSettings) SetNetworkDnsNdots(v int32)`

SetNetworkDnsNdots sets NetworkDnsNdots field to given value.

### HasNetworkDnsNdots

`func (o *ApplicationAdvancedSettings) HasNetworkDnsNdots() bool`

HasNetworkDnsNdots returns a boolean if a field has been set.

### SetNetworkDnsNdotsNil

`func (o *ApplicationAdvancedSettings) SetNetworkDnsNdotsNil(b bool)`

 SetNetworkDnsNdotsNil sets the value for NetworkDnsNdots to be an explicit nil

### UnsetNetworkDnsNdots
`func (o *ApplicationAdvancedSettings) UnsetNetworkDnsNdots()`

UnsetNetworkDnsNdots ensures that no value is present for NetworkDnsNdots, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


