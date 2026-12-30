# ContainerAdvancedSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Warnings** | Pointer to [**[]AdvancedSettingsWarning**](AdvancedSettingsWarning.md) | The keys of a PUT body that name no setting, which the save ignored. Sent only in the 200 of a PUT that ignored keys: absent everywhere else. The API ignores it in a request body, so an answer can be sent back as it is. | [optional] [readonly] 
**DeploymentCustomDomainCheckEnabled** | Pointer to **bool** | disable custom domain check when deploying an application | [optional] 
**DeploymentTerminationGracePeriodSeconds** | Pointer to **int32** | define how long in seconds an application is supposed to be stopped gracefully | [optional] 
**DeploymentAffinityNodeRequired** | Pointer to **map[string]string** | Set pod placement on specific Kubernetes nodes labels. Its &#x60;karpenter.sh/nodepool&#x60; entry is the service&#39;s &#x60;node_pool&#x60;: prefer that field.  | [optional] 
**DeploymentAntiaffinityPod** | Pointer to **string** | Define how you want pods affinity to behave: * &#x60;Preferred&#x60; allows, but does not require, pods of a given service are not co-located (or co-hosted) on a single node * &#x60;Required&#x60; ensures that the pods of a given service are not co-located (or co-hosted) on a single node (safer in term of availability but can be expensive depending on the number of replicas) * &#x60;None&#x60; sets no anti-affinity, so pods of a given service can be packed on the same node  | [optional] 
**DeploymentTopologySpreadZone** | Pointer to **string** | Define how you want pods to be spread across availability zones: * &#x60;Disabled&#x60; no topology spread constraints are applied * &#x60;ScheduleAnyway&#x60; pods are spread across zones on a best-effort basis (soft constraint) * &#x60;DoNotSchedule&#x60; pods must be evenly spread across zones with a maxSkew of 1 (hard constraint)  | [optional] 
**DeploymentUpdateStrategyType** | Pointer to **string** | * &#x60;RollingUpdate&#x60; gracefully rollout new versions, and automatically rollback if the new version fails to start * &#x60;Recreate&#x60; stop all current versions and create new ones once all old ones have been shutdown  | [optional] 
**DeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent** | Pointer to **int32** | Define the percentage of a maximum number of pods that can be unavailable during the update process | [optional] 
**DeploymentUpdateStrategyRollingUpdateMaxSurgePercent** | Pointer to **int32** | Define the percentage of the maximum number of pods that can be created over the desired number of pods | [optional] 
**DeploymentLifecyclePostStartExecCommand** | Pointer to **[]string** | A command run in the container right after it starts, as a list of arguments (for example &#x60;[\&quot;/bin/sh\&quot;, \&quot;-c\&quot;, \&quot;touch /tmp/started\&quot;]&#x60;). It runs next to the main process and doesn&#39;t hold back traffic by itself. Empty (the default): no command.  Don&#39;t put credentials in it: it is stored and returned as written to everyone who can read this service.  | [optional] 
**DeploymentLifecyclePreStopExecCommand** | Pointer to **[]string** | A command run in the container before Kubernetes stops it (scale-down, deployment, node drain), as a list of arguments, to let the service drain its requests and close its connections. It must end within &#x60;deployment.termination_grace_period_seconds&#x60;, or Kubernetes kills the pod first. Defaults to &#x60;[\&quot;/bin/sh\&quot;, \&quot;-c\&quot;, \&quot;sleep 15\&quot;]&#x60;, which gives traffic 15 seconds to move away. Empty: no command.  Don&#39;t put credentials in it: it is stored and returned as written to everyone who can read this service.  | [optional] 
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
**NetworkIngressProxyBuffering** | Pointer to **string** | Allows to enable or disable nginx &#x60;proxy-buffering&#x60; | [optional] 
**NetworkIngressProxyRequestBuffering** | Pointer to **string** | Allows to enable or disable nginx &#x60;proxy-request-buffering&#x60; | [optional] 
**NetworkIngressGrpcSendTimeoutSeconds** | Pointer to **int32** | Sets a timeout (in seconds) for transmitting a request to the grpc server | [optional] 
**NetworkIngressGrpcReadTimeoutSeconds** | Pointer to **int32** | Sets a timeout (in seconds) for transmitting a request to the grpc server | [optional] 
**NetworkIngressWhitelistSourceRange** | Pointer to **string** | list of source ranges to allow access to ingress proxy.  This property can be used to whitelist source IP ranges for ingress proxy. The value is a comma separated list of CIDRs, e.g. 10.0.0.0/24,172.10.0.1 To allow all source ranges, set 0.0.0.0/0.  | [optional] 
**NetworkIngressDenylistSourceRange** | Pointer to **string** | list of source ranges to deny access to ingress proxy.  This property can be used to blacklist source IP ranges for ingress proxy. The value is a comma separated list of CIDRs, e.g. 10.0.0.0/24,172.10.0.1  | [optional] 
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
**NetworkIngressBasicAuthEnvVar** | Pointer to **string** | Set the name of an environment variable to use as a basic authentication (&#x60;login:crypted_password&#x60;) from &#x60;htpasswd&#x60; command. You can add multiples comma separated values.  | [optional] 
**NetworkIngressEnableStickySession** | Pointer to **bool** | Enable the load balancer to bind a user&#39;s session to a specific target. This ensures that all requests from the user during the session are sent to the same target  | [optional] 
**SecurityServiceAccountName** | Pointer to **string** | Allows you to set an existing Kubernetes service account name  | [optional] 
**HpaCpuAverageUtilizationPercent** | Pointer to **int32** | Percentage value of cpu usage at which point pods should scale up. | [optional] 
**HpaMemoryAverageUtilizationPercent** | Pointer to **NullableInt32** | Percentage value of memory usage at which point pods should scale up. | [optional] 
**SecurityAutomountServiceAccountToken** | Pointer to **bool** | Automount Kubernetes service account token to have access to Kubernetes API from pods  | [optional] 
**SecurityReadOnlyRootFilesystem** | Pointer to **bool** | Mounts the container&#39;s root filesystem as read-only  | [optional] 
**ResourcesOverrideLimitCpuInMilli** | Pointer to **NullableInt32** | The most CPU one instance of the service may use, in millicores (1000 is one vCPU). It must be at least the CPU the service reserves, or -1 to remove the limit: the instance may then use all the CPU of its node. &#x60;null&#x60; (the default): the CPU the service reserves. Setting it needs the cluster setting &#x60;allow_service_cpu_overcommit&#x60; to be true.  | [optional] 
**ResourcesOverrideLimitRamInMib** | Pointer to **NullableInt32** | The most memory one instance of the service may use, in MiB: above it, the instance is killed. It must be at least the memory the service reserves. &#x60;null&#x60; (the default): the memory the service reserves. Setting it needs the cluster setting &#x60;allow_service_ram_overcommit&#x60; to be true.  | [optional] 
**NetworkDnsNdots** | Pointer to **NullableInt32** | The DNS &#x60;ndots&#x60; option of the service&#39;s pods: a name with fewer dots than this is first looked up with the cluster&#39;s search domains appended. A value of 1 saves DNS queries for a service that mostly calls outside domains. &#x60;null&#x60; (the default): the Kubernetes default, 5.  | [optional] 

## Methods

### NewContainerAdvancedSettings

`func NewContainerAdvancedSettings() *ContainerAdvancedSettings`

NewContainerAdvancedSettings instantiates a new ContainerAdvancedSettings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewContainerAdvancedSettingsWithDefaults

`func NewContainerAdvancedSettingsWithDefaults() *ContainerAdvancedSettings`

NewContainerAdvancedSettingsWithDefaults instantiates a new ContainerAdvancedSettings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetWarnings

`func (o *ContainerAdvancedSettings) GetWarnings() []AdvancedSettingsWarning`

GetWarnings returns the Warnings field if non-nil, zero value otherwise.

### GetWarningsOk

`func (o *ContainerAdvancedSettings) GetWarningsOk() (*[]AdvancedSettingsWarning, bool)`

GetWarningsOk returns a tuple with the Warnings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarnings

`func (o *ContainerAdvancedSettings) SetWarnings(v []AdvancedSettingsWarning)`

SetWarnings sets Warnings field to given value.

### HasWarnings

`func (o *ContainerAdvancedSettings) HasWarnings() bool`

HasWarnings returns a boolean if a field has been set.

### GetDeploymentCustomDomainCheckEnabled

`func (o *ContainerAdvancedSettings) GetDeploymentCustomDomainCheckEnabled() bool`

GetDeploymentCustomDomainCheckEnabled returns the DeploymentCustomDomainCheckEnabled field if non-nil, zero value otherwise.

### GetDeploymentCustomDomainCheckEnabledOk

`func (o *ContainerAdvancedSettings) GetDeploymentCustomDomainCheckEnabledOk() (*bool, bool)`

GetDeploymentCustomDomainCheckEnabledOk returns a tuple with the DeploymentCustomDomainCheckEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentCustomDomainCheckEnabled

`func (o *ContainerAdvancedSettings) SetDeploymentCustomDomainCheckEnabled(v bool)`

SetDeploymentCustomDomainCheckEnabled sets DeploymentCustomDomainCheckEnabled field to given value.

### HasDeploymentCustomDomainCheckEnabled

`func (o *ContainerAdvancedSettings) HasDeploymentCustomDomainCheckEnabled() bool`

HasDeploymentCustomDomainCheckEnabled returns a boolean if a field has been set.

### GetDeploymentTerminationGracePeriodSeconds

`func (o *ContainerAdvancedSettings) GetDeploymentTerminationGracePeriodSeconds() int32`

GetDeploymentTerminationGracePeriodSeconds returns the DeploymentTerminationGracePeriodSeconds field if non-nil, zero value otherwise.

### GetDeploymentTerminationGracePeriodSecondsOk

`func (o *ContainerAdvancedSettings) GetDeploymentTerminationGracePeriodSecondsOk() (*int32, bool)`

GetDeploymentTerminationGracePeriodSecondsOk returns a tuple with the DeploymentTerminationGracePeriodSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentTerminationGracePeriodSeconds

`func (o *ContainerAdvancedSettings) SetDeploymentTerminationGracePeriodSeconds(v int32)`

SetDeploymentTerminationGracePeriodSeconds sets DeploymentTerminationGracePeriodSeconds field to given value.

### HasDeploymentTerminationGracePeriodSeconds

`func (o *ContainerAdvancedSettings) HasDeploymentTerminationGracePeriodSeconds() bool`

HasDeploymentTerminationGracePeriodSeconds returns a boolean if a field has been set.

### GetDeploymentAffinityNodeRequired

`func (o *ContainerAdvancedSettings) GetDeploymentAffinityNodeRequired() map[string]string`

GetDeploymentAffinityNodeRequired returns the DeploymentAffinityNodeRequired field if non-nil, zero value otherwise.

### GetDeploymentAffinityNodeRequiredOk

`func (o *ContainerAdvancedSettings) GetDeploymentAffinityNodeRequiredOk() (*map[string]string, bool)`

GetDeploymentAffinityNodeRequiredOk returns a tuple with the DeploymentAffinityNodeRequired field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentAffinityNodeRequired

`func (o *ContainerAdvancedSettings) SetDeploymentAffinityNodeRequired(v map[string]string)`

SetDeploymentAffinityNodeRequired sets DeploymentAffinityNodeRequired field to given value.

### HasDeploymentAffinityNodeRequired

`func (o *ContainerAdvancedSettings) HasDeploymentAffinityNodeRequired() bool`

HasDeploymentAffinityNodeRequired returns a boolean if a field has been set.

### GetDeploymentAntiaffinityPod

`func (o *ContainerAdvancedSettings) GetDeploymentAntiaffinityPod() string`

GetDeploymentAntiaffinityPod returns the DeploymentAntiaffinityPod field if non-nil, zero value otherwise.

### GetDeploymentAntiaffinityPodOk

`func (o *ContainerAdvancedSettings) GetDeploymentAntiaffinityPodOk() (*string, bool)`

GetDeploymentAntiaffinityPodOk returns a tuple with the DeploymentAntiaffinityPod field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentAntiaffinityPod

`func (o *ContainerAdvancedSettings) SetDeploymentAntiaffinityPod(v string)`

SetDeploymentAntiaffinityPod sets DeploymentAntiaffinityPod field to given value.

### HasDeploymentAntiaffinityPod

`func (o *ContainerAdvancedSettings) HasDeploymentAntiaffinityPod() bool`

HasDeploymentAntiaffinityPod returns a boolean if a field has been set.

### GetDeploymentTopologySpreadZone

`func (o *ContainerAdvancedSettings) GetDeploymentTopologySpreadZone() string`

GetDeploymentTopologySpreadZone returns the DeploymentTopologySpreadZone field if non-nil, zero value otherwise.

### GetDeploymentTopologySpreadZoneOk

`func (o *ContainerAdvancedSettings) GetDeploymentTopologySpreadZoneOk() (*string, bool)`

GetDeploymentTopologySpreadZoneOk returns a tuple with the DeploymentTopologySpreadZone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentTopologySpreadZone

`func (o *ContainerAdvancedSettings) SetDeploymentTopologySpreadZone(v string)`

SetDeploymentTopologySpreadZone sets DeploymentTopologySpreadZone field to given value.

### HasDeploymentTopologySpreadZone

`func (o *ContainerAdvancedSettings) HasDeploymentTopologySpreadZone() bool`

HasDeploymentTopologySpreadZone returns a boolean if a field has been set.

### GetDeploymentUpdateStrategyType

`func (o *ContainerAdvancedSettings) GetDeploymentUpdateStrategyType() string`

GetDeploymentUpdateStrategyType returns the DeploymentUpdateStrategyType field if non-nil, zero value otherwise.

### GetDeploymentUpdateStrategyTypeOk

`func (o *ContainerAdvancedSettings) GetDeploymentUpdateStrategyTypeOk() (*string, bool)`

GetDeploymentUpdateStrategyTypeOk returns a tuple with the DeploymentUpdateStrategyType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentUpdateStrategyType

`func (o *ContainerAdvancedSettings) SetDeploymentUpdateStrategyType(v string)`

SetDeploymentUpdateStrategyType sets DeploymentUpdateStrategyType field to given value.

### HasDeploymentUpdateStrategyType

`func (o *ContainerAdvancedSettings) HasDeploymentUpdateStrategyType() bool`

HasDeploymentUpdateStrategyType returns a boolean if a field has been set.

### GetDeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent

`func (o *ContainerAdvancedSettings) GetDeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent() int32`

GetDeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent returns the DeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent field if non-nil, zero value otherwise.

### GetDeploymentUpdateStrategyRollingUpdateMaxUnavailablePercentOk

`func (o *ContainerAdvancedSettings) GetDeploymentUpdateStrategyRollingUpdateMaxUnavailablePercentOk() (*int32, bool)`

GetDeploymentUpdateStrategyRollingUpdateMaxUnavailablePercentOk returns a tuple with the DeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent

`func (o *ContainerAdvancedSettings) SetDeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent(v int32)`

SetDeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent sets DeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent field to given value.

### HasDeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent

`func (o *ContainerAdvancedSettings) HasDeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent() bool`

HasDeploymentUpdateStrategyRollingUpdateMaxUnavailablePercent returns a boolean if a field has been set.

### GetDeploymentUpdateStrategyRollingUpdateMaxSurgePercent

`func (o *ContainerAdvancedSettings) GetDeploymentUpdateStrategyRollingUpdateMaxSurgePercent() int32`

GetDeploymentUpdateStrategyRollingUpdateMaxSurgePercent returns the DeploymentUpdateStrategyRollingUpdateMaxSurgePercent field if non-nil, zero value otherwise.

### GetDeploymentUpdateStrategyRollingUpdateMaxSurgePercentOk

`func (o *ContainerAdvancedSettings) GetDeploymentUpdateStrategyRollingUpdateMaxSurgePercentOk() (*int32, bool)`

GetDeploymentUpdateStrategyRollingUpdateMaxSurgePercentOk returns a tuple with the DeploymentUpdateStrategyRollingUpdateMaxSurgePercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentUpdateStrategyRollingUpdateMaxSurgePercent

`func (o *ContainerAdvancedSettings) SetDeploymentUpdateStrategyRollingUpdateMaxSurgePercent(v int32)`

SetDeploymentUpdateStrategyRollingUpdateMaxSurgePercent sets DeploymentUpdateStrategyRollingUpdateMaxSurgePercent field to given value.

### HasDeploymentUpdateStrategyRollingUpdateMaxSurgePercent

`func (o *ContainerAdvancedSettings) HasDeploymentUpdateStrategyRollingUpdateMaxSurgePercent() bool`

HasDeploymentUpdateStrategyRollingUpdateMaxSurgePercent returns a boolean if a field has been set.

### GetDeploymentLifecyclePostStartExecCommand

`func (o *ContainerAdvancedSettings) GetDeploymentLifecyclePostStartExecCommand() []string`

GetDeploymentLifecyclePostStartExecCommand returns the DeploymentLifecyclePostStartExecCommand field if non-nil, zero value otherwise.

### GetDeploymentLifecyclePostStartExecCommandOk

`func (o *ContainerAdvancedSettings) GetDeploymentLifecyclePostStartExecCommandOk() (*[]string, bool)`

GetDeploymentLifecyclePostStartExecCommandOk returns a tuple with the DeploymentLifecyclePostStartExecCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentLifecyclePostStartExecCommand

`func (o *ContainerAdvancedSettings) SetDeploymentLifecyclePostStartExecCommand(v []string)`

SetDeploymentLifecyclePostStartExecCommand sets DeploymentLifecyclePostStartExecCommand field to given value.

### HasDeploymentLifecyclePostStartExecCommand

`func (o *ContainerAdvancedSettings) HasDeploymentLifecyclePostStartExecCommand() bool`

HasDeploymentLifecyclePostStartExecCommand returns a boolean if a field has been set.

### GetDeploymentLifecyclePreStopExecCommand

`func (o *ContainerAdvancedSettings) GetDeploymentLifecyclePreStopExecCommand() []string`

GetDeploymentLifecyclePreStopExecCommand returns the DeploymentLifecyclePreStopExecCommand field if non-nil, zero value otherwise.

### GetDeploymentLifecyclePreStopExecCommandOk

`func (o *ContainerAdvancedSettings) GetDeploymentLifecyclePreStopExecCommandOk() (*[]string, bool)`

GetDeploymentLifecyclePreStopExecCommandOk returns a tuple with the DeploymentLifecyclePreStopExecCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentLifecyclePreStopExecCommand

`func (o *ContainerAdvancedSettings) SetDeploymentLifecyclePreStopExecCommand(v []string)`

SetDeploymentLifecyclePreStopExecCommand sets DeploymentLifecyclePreStopExecCommand field to given value.

### HasDeploymentLifecyclePreStopExecCommand

`func (o *ContainerAdvancedSettings) HasDeploymentLifecyclePreStopExecCommand() bool`

HasDeploymentLifecyclePreStopExecCommand returns a boolean if a field has been set.

### GetNetworkIngressProxyBodySizeMb

`func (o *ContainerAdvancedSettings) GetNetworkIngressProxyBodySizeMb() int32`

GetNetworkIngressProxyBodySizeMb returns the NetworkIngressProxyBodySizeMb field if non-nil, zero value otherwise.

### GetNetworkIngressProxyBodySizeMbOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressProxyBodySizeMbOk() (*int32, bool)`

GetNetworkIngressProxyBodySizeMbOk returns a tuple with the NetworkIngressProxyBodySizeMb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressProxyBodySizeMb

`func (o *ContainerAdvancedSettings) SetNetworkIngressProxyBodySizeMb(v int32)`

SetNetworkIngressProxyBodySizeMb sets NetworkIngressProxyBodySizeMb field to given value.

### HasNetworkIngressProxyBodySizeMb

`func (o *ContainerAdvancedSettings) HasNetworkIngressProxyBodySizeMb() bool`

HasNetworkIngressProxyBodySizeMb returns a boolean if a field has been set.

### GetNetworkIngressForceSslRedirect

`func (o *ContainerAdvancedSettings) GetNetworkIngressForceSslRedirect() bool`

GetNetworkIngressForceSslRedirect returns the NetworkIngressForceSslRedirect field if non-nil, zero value otherwise.

### GetNetworkIngressForceSslRedirectOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressForceSslRedirectOk() (*bool, bool)`

GetNetworkIngressForceSslRedirectOk returns a tuple with the NetworkIngressForceSslRedirect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressForceSslRedirect

`func (o *ContainerAdvancedSettings) SetNetworkIngressForceSslRedirect(v bool)`

SetNetworkIngressForceSslRedirect sets NetworkIngressForceSslRedirect field to given value.

### HasNetworkIngressForceSslRedirect

`func (o *ContainerAdvancedSettings) HasNetworkIngressForceSslRedirect() bool`

HasNetworkIngressForceSslRedirect returns a boolean if a field has been set.

### GetNetworkIngressEnableCors

`func (o *ContainerAdvancedSettings) GetNetworkIngressEnableCors() bool`

GetNetworkIngressEnableCors returns the NetworkIngressEnableCors field if non-nil, zero value otherwise.

### GetNetworkIngressEnableCorsOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressEnableCorsOk() (*bool, bool)`

GetNetworkIngressEnableCorsOk returns a tuple with the NetworkIngressEnableCors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressEnableCors

`func (o *ContainerAdvancedSettings) SetNetworkIngressEnableCors(v bool)`

SetNetworkIngressEnableCors sets NetworkIngressEnableCors field to given value.

### HasNetworkIngressEnableCors

`func (o *ContainerAdvancedSettings) HasNetworkIngressEnableCors() bool`

HasNetworkIngressEnableCors returns a boolean if a field has been set.

### GetNetworkIngressCorsAllowOrigin

`func (o *ContainerAdvancedSettings) GetNetworkIngressCorsAllowOrigin() string`

GetNetworkIngressCorsAllowOrigin returns the NetworkIngressCorsAllowOrigin field if non-nil, zero value otherwise.

### GetNetworkIngressCorsAllowOriginOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressCorsAllowOriginOk() (*string, bool)`

GetNetworkIngressCorsAllowOriginOk returns a tuple with the NetworkIngressCorsAllowOrigin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressCorsAllowOrigin

`func (o *ContainerAdvancedSettings) SetNetworkIngressCorsAllowOrigin(v string)`

SetNetworkIngressCorsAllowOrigin sets NetworkIngressCorsAllowOrigin field to given value.

### HasNetworkIngressCorsAllowOrigin

`func (o *ContainerAdvancedSettings) HasNetworkIngressCorsAllowOrigin() bool`

HasNetworkIngressCorsAllowOrigin returns a boolean if a field has been set.

### GetNetworkIngressCorsAllowMethods

`func (o *ContainerAdvancedSettings) GetNetworkIngressCorsAllowMethods() string`

GetNetworkIngressCorsAllowMethods returns the NetworkIngressCorsAllowMethods field if non-nil, zero value otherwise.

### GetNetworkIngressCorsAllowMethodsOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressCorsAllowMethodsOk() (*string, bool)`

GetNetworkIngressCorsAllowMethodsOk returns a tuple with the NetworkIngressCorsAllowMethods field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressCorsAllowMethods

`func (o *ContainerAdvancedSettings) SetNetworkIngressCorsAllowMethods(v string)`

SetNetworkIngressCorsAllowMethods sets NetworkIngressCorsAllowMethods field to given value.

### HasNetworkIngressCorsAllowMethods

`func (o *ContainerAdvancedSettings) HasNetworkIngressCorsAllowMethods() bool`

HasNetworkIngressCorsAllowMethods returns a boolean if a field has been set.

### GetNetworkIngressCorsAllowHeaders

`func (o *ContainerAdvancedSettings) GetNetworkIngressCorsAllowHeaders() string`

GetNetworkIngressCorsAllowHeaders returns the NetworkIngressCorsAllowHeaders field if non-nil, zero value otherwise.

### GetNetworkIngressCorsAllowHeadersOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressCorsAllowHeadersOk() (*string, bool)`

GetNetworkIngressCorsAllowHeadersOk returns a tuple with the NetworkIngressCorsAllowHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressCorsAllowHeaders

`func (o *ContainerAdvancedSettings) SetNetworkIngressCorsAllowHeaders(v string)`

SetNetworkIngressCorsAllowHeaders sets NetworkIngressCorsAllowHeaders field to given value.

### HasNetworkIngressCorsAllowHeaders

`func (o *ContainerAdvancedSettings) HasNetworkIngressCorsAllowHeaders() bool`

HasNetworkIngressCorsAllowHeaders returns a boolean if a field has been set.

### GetNetworkIngressProxyBufferSizeKb

`func (o *ContainerAdvancedSettings) GetNetworkIngressProxyBufferSizeKb() int32`

GetNetworkIngressProxyBufferSizeKb returns the NetworkIngressProxyBufferSizeKb field if non-nil, zero value otherwise.

### GetNetworkIngressProxyBufferSizeKbOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressProxyBufferSizeKbOk() (*int32, bool)`

GetNetworkIngressProxyBufferSizeKbOk returns a tuple with the NetworkIngressProxyBufferSizeKb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressProxyBufferSizeKb

`func (o *ContainerAdvancedSettings) SetNetworkIngressProxyBufferSizeKb(v int32)`

SetNetworkIngressProxyBufferSizeKb sets NetworkIngressProxyBufferSizeKb field to given value.

### HasNetworkIngressProxyBufferSizeKb

`func (o *ContainerAdvancedSettings) HasNetworkIngressProxyBufferSizeKb() bool`

HasNetworkIngressProxyBufferSizeKb returns a boolean if a field has been set.

### GetNetworkIngressKeepaliveTimeSeconds

`func (o *ContainerAdvancedSettings) GetNetworkIngressKeepaliveTimeSeconds() int32`

GetNetworkIngressKeepaliveTimeSeconds returns the NetworkIngressKeepaliveTimeSeconds field if non-nil, zero value otherwise.

### GetNetworkIngressKeepaliveTimeSecondsOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressKeepaliveTimeSecondsOk() (*int32, bool)`

GetNetworkIngressKeepaliveTimeSecondsOk returns a tuple with the NetworkIngressKeepaliveTimeSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressKeepaliveTimeSeconds

`func (o *ContainerAdvancedSettings) SetNetworkIngressKeepaliveTimeSeconds(v int32)`

SetNetworkIngressKeepaliveTimeSeconds sets NetworkIngressKeepaliveTimeSeconds field to given value.

### HasNetworkIngressKeepaliveTimeSeconds

`func (o *ContainerAdvancedSettings) HasNetworkIngressKeepaliveTimeSeconds() bool`

HasNetworkIngressKeepaliveTimeSeconds returns a boolean if a field has been set.

### GetNetworkIngressKeepaliveTimeoutSeconds

`func (o *ContainerAdvancedSettings) GetNetworkIngressKeepaliveTimeoutSeconds() int32`

GetNetworkIngressKeepaliveTimeoutSeconds returns the NetworkIngressKeepaliveTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkIngressKeepaliveTimeoutSecondsOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressKeepaliveTimeoutSecondsOk() (*int32, bool)`

GetNetworkIngressKeepaliveTimeoutSecondsOk returns a tuple with the NetworkIngressKeepaliveTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressKeepaliveTimeoutSeconds

`func (o *ContainerAdvancedSettings) SetNetworkIngressKeepaliveTimeoutSeconds(v int32)`

SetNetworkIngressKeepaliveTimeoutSeconds sets NetworkIngressKeepaliveTimeoutSeconds field to given value.

### HasNetworkIngressKeepaliveTimeoutSeconds

`func (o *ContainerAdvancedSettings) HasNetworkIngressKeepaliveTimeoutSeconds() bool`

HasNetworkIngressKeepaliveTimeoutSeconds returns a boolean if a field has been set.

### GetNetworkIngressSendTimeoutSeconds

`func (o *ContainerAdvancedSettings) GetNetworkIngressSendTimeoutSeconds() int32`

GetNetworkIngressSendTimeoutSeconds returns the NetworkIngressSendTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkIngressSendTimeoutSecondsOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressSendTimeoutSecondsOk() (*int32, bool)`

GetNetworkIngressSendTimeoutSecondsOk returns a tuple with the NetworkIngressSendTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressSendTimeoutSeconds

`func (o *ContainerAdvancedSettings) SetNetworkIngressSendTimeoutSeconds(v int32)`

SetNetworkIngressSendTimeoutSeconds sets NetworkIngressSendTimeoutSeconds field to given value.

### HasNetworkIngressSendTimeoutSeconds

`func (o *ContainerAdvancedSettings) HasNetworkIngressSendTimeoutSeconds() bool`

HasNetworkIngressSendTimeoutSeconds returns a boolean if a field has been set.

### GetNetworkIngressProxyConnectTimeoutSeconds

`func (o *ContainerAdvancedSettings) GetNetworkIngressProxyConnectTimeoutSeconds() int32`

GetNetworkIngressProxyConnectTimeoutSeconds returns the NetworkIngressProxyConnectTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkIngressProxyConnectTimeoutSecondsOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressProxyConnectTimeoutSecondsOk() (*int32, bool)`

GetNetworkIngressProxyConnectTimeoutSecondsOk returns a tuple with the NetworkIngressProxyConnectTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressProxyConnectTimeoutSeconds

`func (o *ContainerAdvancedSettings) SetNetworkIngressProxyConnectTimeoutSeconds(v int32)`

SetNetworkIngressProxyConnectTimeoutSeconds sets NetworkIngressProxyConnectTimeoutSeconds field to given value.

### HasNetworkIngressProxyConnectTimeoutSeconds

`func (o *ContainerAdvancedSettings) HasNetworkIngressProxyConnectTimeoutSeconds() bool`

HasNetworkIngressProxyConnectTimeoutSeconds returns a boolean if a field has been set.

### GetNetworkIngressProxySendTimeoutSeconds

`func (o *ContainerAdvancedSettings) GetNetworkIngressProxySendTimeoutSeconds() int32`

GetNetworkIngressProxySendTimeoutSeconds returns the NetworkIngressProxySendTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkIngressProxySendTimeoutSecondsOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressProxySendTimeoutSecondsOk() (*int32, bool)`

GetNetworkIngressProxySendTimeoutSecondsOk returns a tuple with the NetworkIngressProxySendTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressProxySendTimeoutSeconds

`func (o *ContainerAdvancedSettings) SetNetworkIngressProxySendTimeoutSeconds(v int32)`

SetNetworkIngressProxySendTimeoutSeconds sets NetworkIngressProxySendTimeoutSeconds field to given value.

### HasNetworkIngressProxySendTimeoutSeconds

`func (o *ContainerAdvancedSettings) HasNetworkIngressProxySendTimeoutSeconds() bool`

HasNetworkIngressProxySendTimeoutSeconds returns a boolean if a field has been set.

### GetNetworkIngressProxyReadTimeoutSeconds

`func (o *ContainerAdvancedSettings) GetNetworkIngressProxyReadTimeoutSeconds() int32`

GetNetworkIngressProxyReadTimeoutSeconds returns the NetworkIngressProxyReadTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkIngressProxyReadTimeoutSecondsOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressProxyReadTimeoutSecondsOk() (*int32, bool)`

GetNetworkIngressProxyReadTimeoutSecondsOk returns a tuple with the NetworkIngressProxyReadTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressProxyReadTimeoutSeconds

`func (o *ContainerAdvancedSettings) SetNetworkIngressProxyReadTimeoutSeconds(v int32)`

SetNetworkIngressProxyReadTimeoutSeconds sets NetworkIngressProxyReadTimeoutSeconds field to given value.

### HasNetworkIngressProxyReadTimeoutSeconds

`func (o *ContainerAdvancedSettings) HasNetworkIngressProxyReadTimeoutSeconds() bool`

HasNetworkIngressProxyReadTimeoutSeconds returns a boolean if a field has been set.

### GetNetworkIngressProxyBuffering

`func (o *ContainerAdvancedSettings) GetNetworkIngressProxyBuffering() string`

GetNetworkIngressProxyBuffering returns the NetworkIngressProxyBuffering field if non-nil, zero value otherwise.

### GetNetworkIngressProxyBufferingOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressProxyBufferingOk() (*string, bool)`

GetNetworkIngressProxyBufferingOk returns a tuple with the NetworkIngressProxyBuffering field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressProxyBuffering

`func (o *ContainerAdvancedSettings) SetNetworkIngressProxyBuffering(v string)`

SetNetworkIngressProxyBuffering sets NetworkIngressProxyBuffering field to given value.

### HasNetworkIngressProxyBuffering

`func (o *ContainerAdvancedSettings) HasNetworkIngressProxyBuffering() bool`

HasNetworkIngressProxyBuffering returns a boolean if a field has been set.

### GetNetworkIngressProxyRequestBuffering

`func (o *ContainerAdvancedSettings) GetNetworkIngressProxyRequestBuffering() string`

GetNetworkIngressProxyRequestBuffering returns the NetworkIngressProxyRequestBuffering field if non-nil, zero value otherwise.

### GetNetworkIngressProxyRequestBufferingOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressProxyRequestBufferingOk() (*string, bool)`

GetNetworkIngressProxyRequestBufferingOk returns a tuple with the NetworkIngressProxyRequestBuffering field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressProxyRequestBuffering

`func (o *ContainerAdvancedSettings) SetNetworkIngressProxyRequestBuffering(v string)`

SetNetworkIngressProxyRequestBuffering sets NetworkIngressProxyRequestBuffering field to given value.

### HasNetworkIngressProxyRequestBuffering

`func (o *ContainerAdvancedSettings) HasNetworkIngressProxyRequestBuffering() bool`

HasNetworkIngressProxyRequestBuffering returns a boolean if a field has been set.

### GetNetworkIngressGrpcSendTimeoutSeconds

`func (o *ContainerAdvancedSettings) GetNetworkIngressGrpcSendTimeoutSeconds() int32`

GetNetworkIngressGrpcSendTimeoutSeconds returns the NetworkIngressGrpcSendTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkIngressGrpcSendTimeoutSecondsOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressGrpcSendTimeoutSecondsOk() (*int32, bool)`

GetNetworkIngressGrpcSendTimeoutSecondsOk returns a tuple with the NetworkIngressGrpcSendTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressGrpcSendTimeoutSeconds

`func (o *ContainerAdvancedSettings) SetNetworkIngressGrpcSendTimeoutSeconds(v int32)`

SetNetworkIngressGrpcSendTimeoutSeconds sets NetworkIngressGrpcSendTimeoutSeconds field to given value.

### HasNetworkIngressGrpcSendTimeoutSeconds

`func (o *ContainerAdvancedSettings) HasNetworkIngressGrpcSendTimeoutSeconds() bool`

HasNetworkIngressGrpcSendTimeoutSeconds returns a boolean if a field has been set.

### GetNetworkIngressGrpcReadTimeoutSeconds

`func (o *ContainerAdvancedSettings) GetNetworkIngressGrpcReadTimeoutSeconds() int32`

GetNetworkIngressGrpcReadTimeoutSeconds returns the NetworkIngressGrpcReadTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkIngressGrpcReadTimeoutSecondsOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressGrpcReadTimeoutSecondsOk() (*int32, bool)`

GetNetworkIngressGrpcReadTimeoutSecondsOk returns a tuple with the NetworkIngressGrpcReadTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressGrpcReadTimeoutSeconds

`func (o *ContainerAdvancedSettings) SetNetworkIngressGrpcReadTimeoutSeconds(v int32)`

SetNetworkIngressGrpcReadTimeoutSeconds sets NetworkIngressGrpcReadTimeoutSeconds field to given value.

### HasNetworkIngressGrpcReadTimeoutSeconds

`func (o *ContainerAdvancedSettings) HasNetworkIngressGrpcReadTimeoutSeconds() bool`

HasNetworkIngressGrpcReadTimeoutSeconds returns a boolean if a field has been set.

### GetNetworkIngressWhitelistSourceRange

`func (o *ContainerAdvancedSettings) GetNetworkIngressWhitelistSourceRange() string`

GetNetworkIngressWhitelistSourceRange returns the NetworkIngressWhitelistSourceRange field if non-nil, zero value otherwise.

### GetNetworkIngressWhitelistSourceRangeOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressWhitelistSourceRangeOk() (*string, bool)`

GetNetworkIngressWhitelistSourceRangeOk returns a tuple with the NetworkIngressWhitelistSourceRange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressWhitelistSourceRange

`func (o *ContainerAdvancedSettings) SetNetworkIngressWhitelistSourceRange(v string)`

SetNetworkIngressWhitelistSourceRange sets NetworkIngressWhitelistSourceRange field to given value.

### HasNetworkIngressWhitelistSourceRange

`func (o *ContainerAdvancedSettings) HasNetworkIngressWhitelistSourceRange() bool`

HasNetworkIngressWhitelistSourceRange returns a boolean if a field has been set.

### GetNetworkIngressDenylistSourceRange

`func (o *ContainerAdvancedSettings) GetNetworkIngressDenylistSourceRange() string`

GetNetworkIngressDenylistSourceRange returns the NetworkIngressDenylistSourceRange field if non-nil, zero value otherwise.

### GetNetworkIngressDenylistSourceRangeOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressDenylistSourceRangeOk() (*string, bool)`

GetNetworkIngressDenylistSourceRangeOk returns a tuple with the NetworkIngressDenylistSourceRange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressDenylistSourceRange

`func (o *ContainerAdvancedSettings) SetNetworkIngressDenylistSourceRange(v string)`

SetNetworkIngressDenylistSourceRange sets NetworkIngressDenylistSourceRange field to given value.

### HasNetworkIngressDenylistSourceRange

`func (o *ContainerAdvancedSettings) HasNetworkIngressDenylistSourceRange() bool`

HasNetworkIngressDenylistSourceRange returns a boolean if a field has been set.

### GetNetworkIngressExtraHeaders

`func (o *ContainerAdvancedSettings) GetNetworkIngressExtraHeaders() string`

GetNetworkIngressExtraHeaders returns the NetworkIngressExtraHeaders field if non-nil, zero value otherwise.

### GetNetworkIngressExtraHeadersOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressExtraHeadersOk() (*string, bool)`

GetNetworkIngressExtraHeadersOk returns a tuple with the NetworkIngressExtraHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressExtraHeaders

`func (o *ContainerAdvancedSettings) SetNetworkIngressExtraHeaders(v string)`

SetNetworkIngressExtraHeaders sets NetworkIngressExtraHeaders field to given value.

### HasNetworkIngressExtraHeaders

`func (o *ContainerAdvancedSettings) HasNetworkIngressExtraHeaders() bool`

HasNetworkIngressExtraHeaders returns a boolean if a field has been set.

### GetNetworkIngressAddHeaders

`func (o *ContainerAdvancedSettings) GetNetworkIngressAddHeaders() map[string]string`

GetNetworkIngressAddHeaders returns the NetworkIngressAddHeaders field if non-nil, zero value otherwise.

### GetNetworkIngressAddHeadersOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressAddHeadersOk() (*map[string]string, bool)`

GetNetworkIngressAddHeadersOk returns a tuple with the NetworkIngressAddHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressAddHeaders

`func (o *ContainerAdvancedSettings) SetNetworkIngressAddHeaders(v map[string]string)`

SetNetworkIngressAddHeaders sets NetworkIngressAddHeaders field to given value.

### HasNetworkIngressAddHeaders

`func (o *ContainerAdvancedSettings) HasNetworkIngressAddHeaders() bool`

HasNetworkIngressAddHeaders returns a boolean if a field has been set.

### GetNetworkIngressProxySetHeaders

`func (o *ContainerAdvancedSettings) GetNetworkIngressProxySetHeaders() map[string]string`

GetNetworkIngressProxySetHeaders returns the NetworkIngressProxySetHeaders field if non-nil, zero value otherwise.

### GetNetworkIngressProxySetHeadersOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressProxySetHeadersOk() (*map[string]string, bool)`

GetNetworkIngressProxySetHeadersOk returns a tuple with the NetworkIngressProxySetHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressProxySetHeaders

`func (o *ContainerAdvancedSettings) SetNetworkIngressProxySetHeaders(v map[string]string)`

SetNetworkIngressProxySetHeaders sets NetworkIngressProxySetHeaders field to given value.

### HasNetworkIngressProxySetHeaders

`func (o *ContainerAdvancedSettings) HasNetworkIngressProxySetHeaders() bool`

HasNetworkIngressProxySetHeaders returns a boolean if a field has been set.

### GetNetworkIngressNginxLimitRpm

`func (o *ContainerAdvancedSettings) GetNetworkIngressNginxLimitRpm() int32`

GetNetworkIngressNginxLimitRpm returns the NetworkIngressNginxLimitRpm field if non-nil, zero value otherwise.

### GetNetworkIngressNginxLimitRpmOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressNginxLimitRpmOk() (*int32, bool)`

GetNetworkIngressNginxLimitRpmOk returns a tuple with the NetworkIngressNginxLimitRpm field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressNginxLimitRpm

`func (o *ContainerAdvancedSettings) SetNetworkIngressNginxLimitRpm(v int32)`

SetNetworkIngressNginxLimitRpm sets NetworkIngressNginxLimitRpm field to given value.

### HasNetworkIngressNginxLimitRpm

`func (o *ContainerAdvancedSettings) HasNetworkIngressNginxLimitRpm() bool`

HasNetworkIngressNginxLimitRpm returns a boolean if a field has been set.

### SetNetworkIngressNginxLimitRpmNil

`func (o *ContainerAdvancedSettings) SetNetworkIngressNginxLimitRpmNil(b bool)`

 SetNetworkIngressNginxLimitRpmNil sets the value for NetworkIngressNginxLimitRpm to be an explicit nil

### UnsetNetworkIngressNginxLimitRpm
`func (o *ContainerAdvancedSettings) UnsetNetworkIngressNginxLimitRpm()`

UnsetNetworkIngressNginxLimitRpm ensures that no value is present for NetworkIngressNginxLimitRpm, not even an explicit nil
### GetNetworkIngressNginxLimitRps

`func (o *ContainerAdvancedSettings) GetNetworkIngressNginxLimitRps() int32`

GetNetworkIngressNginxLimitRps returns the NetworkIngressNginxLimitRps field if non-nil, zero value otherwise.

### GetNetworkIngressNginxLimitRpsOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressNginxLimitRpsOk() (*int32, bool)`

GetNetworkIngressNginxLimitRpsOk returns a tuple with the NetworkIngressNginxLimitRps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressNginxLimitRps

`func (o *ContainerAdvancedSettings) SetNetworkIngressNginxLimitRps(v int32)`

SetNetworkIngressNginxLimitRps sets NetworkIngressNginxLimitRps field to given value.

### HasNetworkIngressNginxLimitRps

`func (o *ContainerAdvancedSettings) HasNetworkIngressNginxLimitRps() bool`

HasNetworkIngressNginxLimitRps returns a boolean if a field has been set.

### SetNetworkIngressNginxLimitRpsNil

`func (o *ContainerAdvancedSettings) SetNetworkIngressNginxLimitRpsNil(b bool)`

 SetNetworkIngressNginxLimitRpsNil sets the value for NetworkIngressNginxLimitRps to be an explicit nil

### UnsetNetworkIngressNginxLimitRps
`func (o *ContainerAdvancedSettings) UnsetNetworkIngressNginxLimitRps()`

UnsetNetworkIngressNginxLimitRps ensures that no value is present for NetworkIngressNginxLimitRps, not even an explicit nil
### GetNetworkIngressNginxLimitBurstMultiplier

`func (o *ContainerAdvancedSettings) GetNetworkIngressNginxLimitBurstMultiplier() int32`

GetNetworkIngressNginxLimitBurstMultiplier returns the NetworkIngressNginxLimitBurstMultiplier field if non-nil, zero value otherwise.

### GetNetworkIngressNginxLimitBurstMultiplierOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressNginxLimitBurstMultiplierOk() (*int32, bool)`

GetNetworkIngressNginxLimitBurstMultiplierOk returns a tuple with the NetworkIngressNginxLimitBurstMultiplier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressNginxLimitBurstMultiplier

`func (o *ContainerAdvancedSettings) SetNetworkIngressNginxLimitBurstMultiplier(v int32)`

SetNetworkIngressNginxLimitBurstMultiplier sets NetworkIngressNginxLimitBurstMultiplier field to given value.

### HasNetworkIngressNginxLimitBurstMultiplier

`func (o *ContainerAdvancedSettings) HasNetworkIngressNginxLimitBurstMultiplier() bool`

HasNetworkIngressNginxLimitBurstMultiplier returns a boolean if a field has been set.

### SetNetworkIngressNginxLimitBurstMultiplierNil

`func (o *ContainerAdvancedSettings) SetNetworkIngressNginxLimitBurstMultiplierNil(b bool)`

 SetNetworkIngressNginxLimitBurstMultiplierNil sets the value for NetworkIngressNginxLimitBurstMultiplier to be an explicit nil

### UnsetNetworkIngressNginxLimitBurstMultiplier
`func (o *ContainerAdvancedSettings) UnsetNetworkIngressNginxLimitBurstMultiplier()`

UnsetNetworkIngressNginxLimitBurstMultiplier ensures that no value is present for NetworkIngressNginxLimitBurstMultiplier, not even an explicit nil
### GetNetworkIngressNginxLimitConnections

`func (o *ContainerAdvancedSettings) GetNetworkIngressNginxLimitConnections() int32`

GetNetworkIngressNginxLimitConnections returns the NetworkIngressNginxLimitConnections field if non-nil, zero value otherwise.

### GetNetworkIngressNginxLimitConnectionsOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressNginxLimitConnectionsOk() (*int32, bool)`

GetNetworkIngressNginxLimitConnectionsOk returns a tuple with the NetworkIngressNginxLimitConnections field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressNginxLimitConnections

`func (o *ContainerAdvancedSettings) SetNetworkIngressNginxLimitConnections(v int32)`

SetNetworkIngressNginxLimitConnections sets NetworkIngressNginxLimitConnections field to given value.

### HasNetworkIngressNginxLimitConnections

`func (o *ContainerAdvancedSettings) HasNetworkIngressNginxLimitConnections() bool`

HasNetworkIngressNginxLimitConnections returns a boolean if a field has been set.

### SetNetworkIngressNginxLimitConnectionsNil

`func (o *ContainerAdvancedSettings) SetNetworkIngressNginxLimitConnectionsNil(b bool)`

 SetNetworkIngressNginxLimitConnectionsNil sets the value for NetworkIngressNginxLimitConnections to be an explicit nil

### UnsetNetworkIngressNginxLimitConnections
`func (o *ContainerAdvancedSettings) UnsetNetworkIngressNginxLimitConnections()`

UnsetNetworkIngressNginxLimitConnections ensures that no value is present for NetworkIngressNginxLimitConnections, not even an explicit nil
### GetNetworkIngressNginxControllerServerSnippet

`func (o *ContainerAdvancedSettings) GetNetworkIngressNginxControllerServerSnippet() string`

GetNetworkIngressNginxControllerServerSnippet returns the NetworkIngressNginxControllerServerSnippet field if non-nil, zero value otherwise.

### GetNetworkIngressNginxControllerServerSnippetOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressNginxControllerServerSnippetOk() (*string, bool)`

GetNetworkIngressNginxControllerServerSnippetOk returns a tuple with the NetworkIngressNginxControllerServerSnippet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressNginxControllerServerSnippet

`func (o *ContainerAdvancedSettings) SetNetworkIngressNginxControllerServerSnippet(v string)`

SetNetworkIngressNginxControllerServerSnippet sets NetworkIngressNginxControllerServerSnippet field to given value.

### HasNetworkIngressNginxControllerServerSnippet

`func (o *ContainerAdvancedSettings) HasNetworkIngressNginxControllerServerSnippet() bool`

HasNetworkIngressNginxControllerServerSnippet returns a boolean if a field has been set.

### SetNetworkIngressNginxControllerServerSnippetNil

`func (o *ContainerAdvancedSettings) SetNetworkIngressNginxControllerServerSnippetNil(b bool)`

 SetNetworkIngressNginxControllerServerSnippetNil sets the value for NetworkIngressNginxControllerServerSnippet to be an explicit nil

### UnsetNetworkIngressNginxControllerServerSnippet
`func (o *ContainerAdvancedSettings) UnsetNetworkIngressNginxControllerServerSnippet()`

UnsetNetworkIngressNginxControllerServerSnippet ensures that no value is present for NetworkIngressNginxControllerServerSnippet, not even an explicit nil
### GetNetworkIngressNginxControllerConfigurationSnippet

`func (o *ContainerAdvancedSettings) GetNetworkIngressNginxControllerConfigurationSnippet() string`

GetNetworkIngressNginxControllerConfigurationSnippet returns the NetworkIngressNginxControllerConfigurationSnippet field if non-nil, zero value otherwise.

### GetNetworkIngressNginxControllerConfigurationSnippetOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressNginxControllerConfigurationSnippetOk() (*string, bool)`

GetNetworkIngressNginxControllerConfigurationSnippetOk returns a tuple with the NetworkIngressNginxControllerConfigurationSnippet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressNginxControllerConfigurationSnippet

`func (o *ContainerAdvancedSettings) SetNetworkIngressNginxControllerConfigurationSnippet(v string)`

SetNetworkIngressNginxControllerConfigurationSnippet sets NetworkIngressNginxControllerConfigurationSnippet field to given value.

### HasNetworkIngressNginxControllerConfigurationSnippet

`func (o *ContainerAdvancedSettings) HasNetworkIngressNginxControllerConfigurationSnippet() bool`

HasNetworkIngressNginxControllerConfigurationSnippet returns a boolean if a field has been set.

### SetNetworkIngressNginxControllerConfigurationSnippetNil

`func (o *ContainerAdvancedSettings) SetNetworkIngressNginxControllerConfigurationSnippetNil(b bool)`

 SetNetworkIngressNginxControllerConfigurationSnippetNil sets the value for NetworkIngressNginxControllerConfigurationSnippet to be an explicit nil

### UnsetNetworkIngressNginxControllerConfigurationSnippet
`func (o *ContainerAdvancedSettings) UnsetNetworkIngressNginxControllerConfigurationSnippet()`

UnsetNetworkIngressNginxControllerConfigurationSnippet ensures that no value is present for NetworkIngressNginxControllerConfigurationSnippet, not even an explicit nil
### GetNetworkIngressNginxCustomHttpErrors

`func (o *ContainerAdvancedSettings) GetNetworkIngressNginxCustomHttpErrors() string`

GetNetworkIngressNginxCustomHttpErrors returns the NetworkIngressNginxCustomHttpErrors field if non-nil, zero value otherwise.

### GetNetworkIngressNginxCustomHttpErrorsOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressNginxCustomHttpErrorsOk() (*string, bool)`

GetNetworkIngressNginxCustomHttpErrorsOk returns a tuple with the NetworkIngressNginxCustomHttpErrors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressNginxCustomHttpErrors

`func (o *ContainerAdvancedSettings) SetNetworkIngressNginxCustomHttpErrors(v string)`

SetNetworkIngressNginxCustomHttpErrors sets NetworkIngressNginxCustomHttpErrors field to given value.

### HasNetworkIngressNginxCustomHttpErrors

`func (o *ContainerAdvancedSettings) HasNetworkIngressNginxCustomHttpErrors() bool`

HasNetworkIngressNginxCustomHttpErrors returns a boolean if a field has been set.

### SetNetworkIngressNginxCustomHttpErrorsNil

`func (o *ContainerAdvancedSettings) SetNetworkIngressNginxCustomHttpErrorsNil(b bool)`

 SetNetworkIngressNginxCustomHttpErrorsNil sets the value for NetworkIngressNginxCustomHttpErrors to be an explicit nil

### UnsetNetworkIngressNginxCustomHttpErrors
`func (o *ContainerAdvancedSettings) UnsetNetworkIngressNginxCustomHttpErrors()`

UnsetNetworkIngressNginxCustomHttpErrors ensures that no value is present for NetworkIngressNginxCustomHttpErrors, not even an explicit nil
### GetNetworkGatewayApiEnableStickySession

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiEnableStickySession() bool`

GetNetworkGatewayApiEnableStickySession returns the NetworkGatewayApiEnableStickySession field if non-nil, zero value otherwise.

### GetNetworkGatewayApiEnableStickySessionOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiEnableStickySessionOk() (*bool, bool)`

GetNetworkGatewayApiEnableStickySessionOk returns a tuple with the NetworkGatewayApiEnableStickySession field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiEnableStickySession

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiEnableStickySession(v bool)`

SetNetworkGatewayApiEnableStickySession sets NetworkGatewayApiEnableStickySession field to given value.

### HasNetworkGatewayApiEnableStickySession

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiEnableStickySession() bool`

HasNetworkGatewayApiEnableStickySession returns a boolean if a field has been set.

### GetNetworkGatewayApiStickySessionType

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiStickySessionType() string`

GetNetworkGatewayApiStickySessionType returns the NetworkGatewayApiStickySessionType field if non-nil, zero value otherwise.

### GetNetworkGatewayApiStickySessionTypeOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiStickySessionTypeOk() (*string, bool)`

GetNetworkGatewayApiStickySessionTypeOk returns a tuple with the NetworkGatewayApiStickySessionType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiStickySessionType

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiStickySessionType(v string)`

SetNetworkGatewayApiStickySessionType sets NetworkGatewayApiStickySessionType field to given value.

### HasNetworkGatewayApiStickySessionType

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiStickySessionType() bool`

HasNetworkGatewayApiStickySessionType returns a boolean if a field has been set.

### GetNetworkGatewayApiForceSslRedirect

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiForceSslRedirect() bool`

GetNetworkGatewayApiForceSslRedirect returns the NetworkGatewayApiForceSslRedirect field if non-nil, zero value otherwise.

### GetNetworkGatewayApiForceSslRedirectOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiForceSslRedirectOk() (*bool, bool)`

GetNetworkGatewayApiForceSslRedirectOk returns a tuple with the NetworkGatewayApiForceSslRedirect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiForceSslRedirect

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiForceSslRedirect(v bool)`

SetNetworkGatewayApiForceSslRedirect sets NetworkGatewayApiForceSslRedirect field to given value.

### HasNetworkGatewayApiForceSslRedirect

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiForceSslRedirect() bool`

HasNetworkGatewayApiForceSslRedirect returns a boolean if a field has been set.

### GetNetworkGatewayApiEnableCors

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiEnableCors() bool`

GetNetworkGatewayApiEnableCors returns the NetworkGatewayApiEnableCors field if non-nil, zero value otherwise.

### GetNetworkGatewayApiEnableCorsOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiEnableCorsOk() (*bool, bool)`

GetNetworkGatewayApiEnableCorsOk returns a tuple with the NetworkGatewayApiEnableCors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiEnableCors

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiEnableCors(v bool)`

SetNetworkGatewayApiEnableCors sets NetworkGatewayApiEnableCors field to given value.

### HasNetworkGatewayApiEnableCors

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiEnableCors() bool`

HasNetworkGatewayApiEnableCors returns a boolean if a field has been set.

### GetNetworkGatewayApiCorsAllowOrigin

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiCorsAllowOrigin() string`

GetNetworkGatewayApiCorsAllowOrigin returns the NetworkGatewayApiCorsAllowOrigin field if non-nil, zero value otherwise.

### GetNetworkGatewayApiCorsAllowOriginOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiCorsAllowOriginOk() (*string, bool)`

GetNetworkGatewayApiCorsAllowOriginOk returns a tuple with the NetworkGatewayApiCorsAllowOrigin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiCorsAllowOrigin

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiCorsAllowOrigin(v string)`

SetNetworkGatewayApiCorsAllowOrigin sets NetworkGatewayApiCorsAllowOrigin field to given value.

### HasNetworkGatewayApiCorsAllowOrigin

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiCorsAllowOrigin() bool`

HasNetworkGatewayApiCorsAllowOrigin returns a boolean if a field has been set.

### GetNetworkGatewayApiCorsAllowMethods

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiCorsAllowMethods() string`

GetNetworkGatewayApiCorsAllowMethods returns the NetworkGatewayApiCorsAllowMethods field if non-nil, zero value otherwise.

### GetNetworkGatewayApiCorsAllowMethodsOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiCorsAllowMethodsOk() (*string, bool)`

GetNetworkGatewayApiCorsAllowMethodsOk returns a tuple with the NetworkGatewayApiCorsAllowMethods field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiCorsAllowMethods

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiCorsAllowMethods(v string)`

SetNetworkGatewayApiCorsAllowMethods sets NetworkGatewayApiCorsAllowMethods field to given value.

### HasNetworkGatewayApiCorsAllowMethods

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiCorsAllowMethods() bool`

HasNetworkGatewayApiCorsAllowMethods returns a boolean if a field has been set.

### GetNetworkGatewayApiCorsAllowHeaders

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiCorsAllowHeaders() string`

GetNetworkGatewayApiCorsAllowHeaders returns the NetworkGatewayApiCorsAllowHeaders field if non-nil, zero value otherwise.

### GetNetworkGatewayApiCorsAllowHeadersOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiCorsAllowHeadersOk() (*string, bool)`

GetNetworkGatewayApiCorsAllowHeadersOk returns a tuple with the NetworkGatewayApiCorsAllowHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiCorsAllowHeaders

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiCorsAllowHeaders(v string)`

SetNetworkGatewayApiCorsAllowHeaders sets NetworkGatewayApiCorsAllowHeaders field to given value.

### HasNetworkGatewayApiCorsAllowHeaders

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiCorsAllowHeaders() bool`

HasNetworkGatewayApiCorsAllowHeaders returns a boolean if a field has been set.

### GetNetworkGatewayApiWhitelistSourceRange

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiWhitelistSourceRange() string`

GetNetworkGatewayApiWhitelistSourceRange returns the NetworkGatewayApiWhitelistSourceRange field if non-nil, zero value otherwise.

### GetNetworkGatewayApiWhitelistSourceRangeOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiWhitelistSourceRangeOk() (*string, bool)`

GetNetworkGatewayApiWhitelistSourceRangeOk returns a tuple with the NetworkGatewayApiWhitelistSourceRange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiWhitelistSourceRange

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiWhitelistSourceRange(v string)`

SetNetworkGatewayApiWhitelistSourceRange sets NetworkGatewayApiWhitelistSourceRange field to given value.

### HasNetworkGatewayApiWhitelistSourceRange

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiWhitelistSourceRange() bool`

HasNetworkGatewayApiWhitelistSourceRange returns a boolean if a field has been set.

### GetNetworkGatewayApiDenylistSourceRange

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiDenylistSourceRange() string`

GetNetworkGatewayApiDenylistSourceRange returns the NetworkGatewayApiDenylistSourceRange field if non-nil, zero value otherwise.

### GetNetworkGatewayApiDenylistSourceRangeOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiDenylistSourceRangeOk() (*string, bool)`

GetNetworkGatewayApiDenylistSourceRangeOk returns a tuple with the NetworkGatewayApiDenylistSourceRange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiDenylistSourceRange

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiDenylistSourceRange(v string)`

SetNetworkGatewayApiDenylistSourceRange sets NetworkGatewayApiDenylistSourceRange field to given value.

### HasNetworkGatewayApiDenylistSourceRange

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiDenylistSourceRange() bool`

HasNetworkGatewayApiDenylistSourceRange returns a boolean if a field has been set.

### GetNetworkGatewayApiBasicAuthEnvVar

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiBasicAuthEnvVar() string`

GetNetworkGatewayApiBasicAuthEnvVar returns the NetworkGatewayApiBasicAuthEnvVar field if non-nil, zero value otherwise.

### GetNetworkGatewayApiBasicAuthEnvVarOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiBasicAuthEnvVarOk() (*string, bool)`

GetNetworkGatewayApiBasicAuthEnvVarOk returns a tuple with the NetworkGatewayApiBasicAuthEnvVar field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiBasicAuthEnvVar

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiBasicAuthEnvVar(v string)`

SetNetworkGatewayApiBasicAuthEnvVar sets NetworkGatewayApiBasicAuthEnvVar field to given value.

### HasNetworkGatewayApiBasicAuthEnvVar

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiBasicAuthEnvVar() bool`

HasNetworkGatewayApiBasicAuthEnvVar returns a boolean if a field has been set.

### GetNetworkGatewayApiRouteLimitRpm

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiRouteLimitRpm() int32`

GetNetworkGatewayApiRouteLimitRpm returns the NetworkGatewayApiRouteLimitRpm field if non-nil, zero value otherwise.

### GetNetworkGatewayApiRouteLimitRpmOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiRouteLimitRpmOk() (*int32, bool)`

GetNetworkGatewayApiRouteLimitRpmOk returns a tuple with the NetworkGatewayApiRouteLimitRpm field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiRouteLimitRpm

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiRouteLimitRpm(v int32)`

SetNetworkGatewayApiRouteLimitRpm sets NetworkGatewayApiRouteLimitRpm field to given value.

### HasNetworkGatewayApiRouteLimitRpm

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiRouteLimitRpm() bool`

HasNetworkGatewayApiRouteLimitRpm returns a boolean if a field has been set.

### SetNetworkGatewayApiRouteLimitRpmNil

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiRouteLimitRpmNil(b bool)`

 SetNetworkGatewayApiRouteLimitRpmNil sets the value for NetworkGatewayApiRouteLimitRpm to be an explicit nil

### UnsetNetworkGatewayApiRouteLimitRpm
`func (o *ContainerAdvancedSettings) UnsetNetworkGatewayApiRouteLimitRpm()`

UnsetNetworkGatewayApiRouteLimitRpm ensures that no value is present for NetworkGatewayApiRouteLimitRpm, not even an explicit nil
### GetNetworkGatewayApiRouteLimitRps

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiRouteLimitRps() int32`

GetNetworkGatewayApiRouteLimitRps returns the NetworkGatewayApiRouteLimitRps field if non-nil, zero value otherwise.

### GetNetworkGatewayApiRouteLimitRpsOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiRouteLimitRpsOk() (*int32, bool)`

GetNetworkGatewayApiRouteLimitRpsOk returns a tuple with the NetworkGatewayApiRouteLimitRps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiRouteLimitRps

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiRouteLimitRps(v int32)`

SetNetworkGatewayApiRouteLimitRps sets NetworkGatewayApiRouteLimitRps field to given value.

### HasNetworkGatewayApiRouteLimitRps

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiRouteLimitRps() bool`

HasNetworkGatewayApiRouteLimitRps returns a boolean if a field has been set.

### SetNetworkGatewayApiRouteLimitRpsNil

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiRouteLimitRpsNil(b bool)`

 SetNetworkGatewayApiRouteLimitRpsNil sets the value for NetworkGatewayApiRouteLimitRps to be an explicit nil

### UnsetNetworkGatewayApiRouteLimitRps
`func (o *ContainerAdvancedSettings) UnsetNetworkGatewayApiRouteLimitRps()`

UnsetNetworkGatewayApiRouteLimitRps ensures that no value is present for NetworkGatewayApiRouteLimitRps, not even an explicit nil
### GetNetworkGatewayApiRouteLimitSourceCidrs

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiRouteLimitSourceCidrs() string`

GetNetworkGatewayApiRouteLimitSourceCidrs returns the NetworkGatewayApiRouteLimitSourceCidrs field if non-nil, zero value otherwise.

### GetNetworkGatewayApiRouteLimitSourceCidrsOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiRouteLimitSourceCidrsOk() (*string, bool)`

GetNetworkGatewayApiRouteLimitSourceCidrsOk returns a tuple with the NetworkGatewayApiRouteLimitSourceCidrs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiRouteLimitSourceCidrs

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiRouteLimitSourceCidrs(v string)`

SetNetworkGatewayApiRouteLimitSourceCidrs sets NetworkGatewayApiRouteLimitSourceCidrs field to given value.

### HasNetworkGatewayApiRouteLimitSourceCidrs

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiRouteLimitSourceCidrs() bool`

HasNetworkGatewayApiRouteLimitSourceCidrs returns a boolean if a field has been set.

### GetNetworkGatewayApiRouteLimitHeaders

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiRouteLimitHeaders() string`

GetNetworkGatewayApiRouteLimitHeaders returns the NetworkGatewayApiRouteLimitHeaders field if non-nil, zero value otherwise.

### GetNetworkGatewayApiRouteLimitHeadersOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiRouteLimitHeadersOk() (*string, bool)`

GetNetworkGatewayApiRouteLimitHeadersOk returns a tuple with the NetworkGatewayApiRouteLimitHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiRouteLimitHeaders

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiRouteLimitHeaders(v string)`

SetNetworkGatewayApiRouteLimitHeaders sets NetworkGatewayApiRouteLimitHeaders field to given value.

### HasNetworkGatewayApiRouteLimitHeaders

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiRouteLimitHeaders() bool`

HasNetworkGatewayApiRouteLimitHeaders returns a boolean if a field has been set.

### GetNetworkGatewayApiAddHeaders

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiAddHeaders() map[string]string`

GetNetworkGatewayApiAddHeaders returns the NetworkGatewayApiAddHeaders field if non-nil, zero value otherwise.

### GetNetworkGatewayApiAddHeadersOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiAddHeadersOk() (*map[string]string, bool)`

GetNetworkGatewayApiAddHeadersOk returns a tuple with the NetworkGatewayApiAddHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiAddHeaders

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiAddHeaders(v map[string]string)`

SetNetworkGatewayApiAddHeaders sets NetworkGatewayApiAddHeaders field to given value.

### HasNetworkGatewayApiAddHeaders

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiAddHeaders() bool`

HasNetworkGatewayApiAddHeaders returns a boolean if a field has been set.

### GetNetworkGatewayApiProxySetHeaders

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiProxySetHeaders() map[string]string`

GetNetworkGatewayApiProxySetHeaders returns the NetworkGatewayApiProxySetHeaders field if non-nil, zero value otherwise.

### GetNetworkGatewayApiProxySetHeadersOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiProxySetHeadersOk() (*map[string]string, bool)`

GetNetworkGatewayApiProxySetHeadersOk returns a tuple with the NetworkGatewayApiProxySetHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiProxySetHeaders

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiProxySetHeaders(v map[string]string)`

SetNetworkGatewayApiProxySetHeaders sets NetworkGatewayApiProxySetHeaders field to given value.

### HasNetworkGatewayApiProxySetHeaders

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiProxySetHeaders() bool`

HasNetworkGatewayApiProxySetHeaders returns a boolean if a field has been set.

### GetNetworkGatewayApiCustomHttpErrors

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiCustomHttpErrors() string`

GetNetworkGatewayApiCustomHttpErrors returns the NetworkGatewayApiCustomHttpErrors field if non-nil, zero value otherwise.

### GetNetworkGatewayApiCustomHttpErrorsOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiCustomHttpErrorsOk() (*string, bool)`

GetNetworkGatewayApiCustomHttpErrorsOk returns a tuple with the NetworkGatewayApiCustomHttpErrors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiCustomHttpErrors

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiCustomHttpErrors(v string)`

SetNetworkGatewayApiCustomHttpErrors sets NetworkGatewayApiCustomHttpErrors field to given value.

### HasNetworkGatewayApiCustomHttpErrors

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiCustomHttpErrors() bool`

HasNetworkGatewayApiCustomHttpErrors returns a boolean if a field has been set.

### SetNetworkGatewayApiCustomHttpErrorsNil

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiCustomHttpErrorsNil(b bool)`

 SetNetworkGatewayApiCustomHttpErrorsNil sets the value for NetworkGatewayApiCustomHttpErrors to be an explicit nil

### UnsetNetworkGatewayApiCustomHttpErrors
`func (o *ContainerAdvancedSettings) UnsetNetworkGatewayApiCustomHttpErrors()`

UnsetNetworkGatewayApiCustomHttpErrors ensures that no value is present for NetworkGatewayApiCustomHttpErrors, not even an explicit nil
### GetNetworkGatewayApiCircuitBreakerMaxConnections

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiCircuitBreakerMaxConnections() int32`

GetNetworkGatewayApiCircuitBreakerMaxConnections returns the NetworkGatewayApiCircuitBreakerMaxConnections field if non-nil, zero value otherwise.

### GetNetworkGatewayApiCircuitBreakerMaxConnectionsOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiCircuitBreakerMaxConnectionsOk() (*int32, bool)`

GetNetworkGatewayApiCircuitBreakerMaxConnectionsOk returns a tuple with the NetworkGatewayApiCircuitBreakerMaxConnections field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiCircuitBreakerMaxConnections

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiCircuitBreakerMaxConnections(v int32)`

SetNetworkGatewayApiCircuitBreakerMaxConnections sets NetworkGatewayApiCircuitBreakerMaxConnections field to given value.

### HasNetworkGatewayApiCircuitBreakerMaxConnections

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiCircuitBreakerMaxConnections() bool`

HasNetworkGatewayApiCircuitBreakerMaxConnections returns a boolean if a field has been set.

### SetNetworkGatewayApiCircuitBreakerMaxConnectionsNil

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiCircuitBreakerMaxConnectionsNil(b bool)`

 SetNetworkGatewayApiCircuitBreakerMaxConnectionsNil sets the value for NetworkGatewayApiCircuitBreakerMaxConnections to be an explicit nil

### UnsetNetworkGatewayApiCircuitBreakerMaxConnections
`func (o *ContainerAdvancedSettings) UnsetNetworkGatewayApiCircuitBreakerMaxConnections()`

UnsetNetworkGatewayApiCircuitBreakerMaxConnections ensures that no value is present for NetworkGatewayApiCircuitBreakerMaxConnections, not even an explicit nil
### GetNetworkGatewayApiCircuitBreakerMaxPendingRequests

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiCircuitBreakerMaxPendingRequests() int32`

GetNetworkGatewayApiCircuitBreakerMaxPendingRequests returns the NetworkGatewayApiCircuitBreakerMaxPendingRequests field if non-nil, zero value otherwise.

### GetNetworkGatewayApiCircuitBreakerMaxPendingRequestsOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiCircuitBreakerMaxPendingRequestsOk() (*int32, bool)`

GetNetworkGatewayApiCircuitBreakerMaxPendingRequestsOk returns a tuple with the NetworkGatewayApiCircuitBreakerMaxPendingRequests field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiCircuitBreakerMaxPendingRequests

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiCircuitBreakerMaxPendingRequests(v int32)`

SetNetworkGatewayApiCircuitBreakerMaxPendingRequests sets NetworkGatewayApiCircuitBreakerMaxPendingRequests field to given value.

### HasNetworkGatewayApiCircuitBreakerMaxPendingRequests

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiCircuitBreakerMaxPendingRequests() bool`

HasNetworkGatewayApiCircuitBreakerMaxPendingRequests returns a boolean if a field has been set.

### SetNetworkGatewayApiCircuitBreakerMaxPendingRequestsNil

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiCircuitBreakerMaxPendingRequestsNil(b bool)`

 SetNetworkGatewayApiCircuitBreakerMaxPendingRequestsNil sets the value for NetworkGatewayApiCircuitBreakerMaxPendingRequests to be an explicit nil

### UnsetNetworkGatewayApiCircuitBreakerMaxPendingRequests
`func (o *ContainerAdvancedSettings) UnsetNetworkGatewayApiCircuitBreakerMaxPendingRequests()`

UnsetNetworkGatewayApiCircuitBreakerMaxPendingRequests ensures that no value is present for NetworkGatewayApiCircuitBreakerMaxPendingRequests, not even an explicit nil
### GetNetworkGatewayApiCircuitBreakerMaxParallelRequests

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiCircuitBreakerMaxParallelRequests() int32`

GetNetworkGatewayApiCircuitBreakerMaxParallelRequests returns the NetworkGatewayApiCircuitBreakerMaxParallelRequests field if non-nil, zero value otherwise.

### GetNetworkGatewayApiCircuitBreakerMaxParallelRequestsOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiCircuitBreakerMaxParallelRequestsOk() (*int32, bool)`

GetNetworkGatewayApiCircuitBreakerMaxParallelRequestsOk returns a tuple with the NetworkGatewayApiCircuitBreakerMaxParallelRequests field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiCircuitBreakerMaxParallelRequests

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiCircuitBreakerMaxParallelRequests(v int32)`

SetNetworkGatewayApiCircuitBreakerMaxParallelRequests sets NetworkGatewayApiCircuitBreakerMaxParallelRequests field to given value.

### HasNetworkGatewayApiCircuitBreakerMaxParallelRequests

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiCircuitBreakerMaxParallelRequests() bool`

HasNetworkGatewayApiCircuitBreakerMaxParallelRequests returns a boolean if a field has been set.

### SetNetworkGatewayApiCircuitBreakerMaxParallelRequestsNil

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiCircuitBreakerMaxParallelRequestsNil(b bool)`

 SetNetworkGatewayApiCircuitBreakerMaxParallelRequestsNil sets the value for NetworkGatewayApiCircuitBreakerMaxParallelRequests to be an explicit nil

### UnsetNetworkGatewayApiCircuitBreakerMaxParallelRequests
`func (o *ContainerAdvancedSettings) UnsetNetworkGatewayApiCircuitBreakerMaxParallelRequests()`

UnsetNetworkGatewayApiCircuitBreakerMaxParallelRequests ensures that no value is present for NetworkGatewayApiCircuitBreakerMaxParallelRequests, not even an explicit nil
### GetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds() int32`

GetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds returns the NetworkGatewayApiTcpKeepaliveIdleTimeSeconds field if non-nil, zero value otherwise.

### GetNetworkGatewayApiTcpKeepaliveIdleTimeSecondsOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiTcpKeepaliveIdleTimeSecondsOk() (*int32, bool)`

GetNetworkGatewayApiTcpKeepaliveIdleTimeSecondsOk returns a tuple with the NetworkGatewayApiTcpKeepaliveIdleTimeSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds(v int32)`

SetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds sets NetworkGatewayApiTcpKeepaliveIdleTimeSeconds field to given value.

### HasNetworkGatewayApiTcpKeepaliveIdleTimeSeconds

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiTcpKeepaliveIdleTimeSeconds() bool`

HasNetworkGatewayApiTcpKeepaliveIdleTimeSeconds returns a boolean if a field has been set.

### SetNetworkGatewayApiTcpKeepaliveIdleTimeSecondsNil

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiTcpKeepaliveIdleTimeSecondsNil(b bool)`

 SetNetworkGatewayApiTcpKeepaliveIdleTimeSecondsNil sets the value for NetworkGatewayApiTcpKeepaliveIdleTimeSeconds to be an explicit nil

### UnsetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds
`func (o *ContainerAdvancedSettings) UnsetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds()`

UnsetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds ensures that no value is present for NetworkGatewayApiTcpKeepaliveIdleTimeSeconds, not even an explicit nil
### GetNetworkGatewayApiTcpKeepaliveIntervalSeconds

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiTcpKeepaliveIntervalSeconds() int32`

GetNetworkGatewayApiTcpKeepaliveIntervalSeconds returns the NetworkGatewayApiTcpKeepaliveIntervalSeconds field if non-nil, zero value otherwise.

### GetNetworkGatewayApiTcpKeepaliveIntervalSecondsOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiTcpKeepaliveIntervalSecondsOk() (*int32, bool)`

GetNetworkGatewayApiTcpKeepaliveIntervalSecondsOk returns a tuple with the NetworkGatewayApiTcpKeepaliveIntervalSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiTcpKeepaliveIntervalSeconds

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiTcpKeepaliveIntervalSeconds(v int32)`

SetNetworkGatewayApiTcpKeepaliveIntervalSeconds sets NetworkGatewayApiTcpKeepaliveIntervalSeconds field to given value.

### HasNetworkGatewayApiTcpKeepaliveIntervalSeconds

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiTcpKeepaliveIntervalSeconds() bool`

HasNetworkGatewayApiTcpKeepaliveIntervalSeconds returns a boolean if a field has been set.

### SetNetworkGatewayApiTcpKeepaliveIntervalSecondsNil

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiTcpKeepaliveIntervalSecondsNil(b bool)`

 SetNetworkGatewayApiTcpKeepaliveIntervalSecondsNil sets the value for NetworkGatewayApiTcpKeepaliveIntervalSeconds to be an explicit nil

### UnsetNetworkGatewayApiTcpKeepaliveIntervalSeconds
`func (o *ContainerAdvancedSettings) UnsetNetworkGatewayApiTcpKeepaliveIntervalSeconds()`

UnsetNetworkGatewayApiTcpKeepaliveIntervalSeconds ensures that no value is present for NetworkGatewayApiTcpKeepaliveIntervalSeconds, not even an explicit nil
### GetNetworkGatewayApiHttpRequestTimeoutSeconds

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiHttpRequestTimeoutSeconds() int32`

GetNetworkGatewayApiHttpRequestTimeoutSeconds returns the NetworkGatewayApiHttpRequestTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkGatewayApiHttpRequestTimeoutSecondsOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiHttpRequestTimeoutSecondsOk() (*int32, bool)`

GetNetworkGatewayApiHttpRequestTimeoutSecondsOk returns a tuple with the NetworkGatewayApiHttpRequestTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiHttpRequestTimeoutSeconds

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiHttpRequestTimeoutSeconds(v int32)`

SetNetworkGatewayApiHttpRequestTimeoutSeconds sets NetworkGatewayApiHttpRequestTimeoutSeconds field to given value.

### HasNetworkGatewayApiHttpRequestTimeoutSeconds

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiHttpRequestTimeoutSeconds() bool`

HasNetworkGatewayApiHttpRequestTimeoutSeconds returns a boolean if a field has been set.

### SetNetworkGatewayApiHttpRequestTimeoutSecondsNil

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiHttpRequestTimeoutSecondsNil(b bool)`

 SetNetworkGatewayApiHttpRequestTimeoutSecondsNil sets the value for NetworkGatewayApiHttpRequestTimeoutSeconds to be an explicit nil

### UnsetNetworkGatewayApiHttpRequestTimeoutSeconds
`func (o *ContainerAdvancedSettings) UnsetNetworkGatewayApiHttpRequestTimeoutSeconds()`

UnsetNetworkGatewayApiHttpRequestTimeoutSeconds ensures that no value is present for NetworkGatewayApiHttpRequestTimeoutSeconds, not even an explicit nil
### GetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds() int32`

GetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds returns the NetworkGatewayApiHttpConnectionIdleTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkGatewayApiHttpConnectionIdleTimeoutSecondsOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiHttpConnectionIdleTimeoutSecondsOk() (*int32, bool)`

GetNetworkGatewayApiHttpConnectionIdleTimeoutSecondsOk returns a tuple with the NetworkGatewayApiHttpConnectionIdleTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds(v int32)`

SetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds sets NetworkGatewayApiHttpConnectionIdleTimeoutSeconds field to given value.

### HasNetworkGatewayApiHttpConnectionIdleTimeoutSeconds

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiHttpConnectionIdleTimeoutSeconds() bool`

HasNetworkGatewayApiHttpConnectionIdleTimeoutSeconds returns a boolean if a field has been set.

### SetNetworkGatewayApiHttpConnectionIdleTimeoutSecondsNil

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiHttpConnectionIdleTimeoutSecondsNil(b bool)`

 SetNetworkGatewayApiHttpConnectionIdleTimeoutSecondsNil sets the value for NetworkGatewayApiHttpConnectionIdleTimeoutSeconds to be an explicit nil

### UnsetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds
`func (o *ContainerAdvancedSettings) UnsetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds()`

UnsetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds ensures that no value is present for NetworkGatewayApiHttpConnectionIdleTimeoutSeconds, not even an explicit nil
### GetNetworkGatewayApiHttpMaxStreamDurationSeconds

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiHttpMaxStreamDurationSeconds() int32`

GetNetworkGatewayApiHttpMaxStreamDurationSeconds returns the NetworkGatewayApiHttpMaxStreamDurationSeconds field if non-nil, zero value otherwise.

### GetNetworkGatewayApiHttpMaxStreamDurationSecondsOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiHttpMaxStreamDurationSecondsOk() (*int32, bool)`

GetNetworkGatewayApiHttpMaxStreamDurationSecondsOk returns a tuple with the NetworkGatewayApiHttpMaxStreamDurationSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiHttpMaxStreamDurationSeconds

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiHttpMaxStreamDurationSeconds(v int32)`

SetNetworkGatewayApiHttpMaxStreamDurationSeconds sets NetworkGatewayApiHttpMaxStreamDurationSeconds field to given value.

### HasNetworkGatewayApiHttpMaxStreamDurationSeconds

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiHttpMaxStreamDurationSeconds() bool`

HasNetworkGatewayApiHttpMaxStreamDurationSeconds returns a boolean if a field has been set.

### SetNetworkGatewayApiHttpMaxStreamDurationSecondsNil

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiHttpMaxStreamDurationSecondsNil(b bool)`

 SetNetworkGatewayApiHttpMaxStreamDurationSecondsNil sets the value for NetworkGatewayApiHttpMaxStreamDurationSeconds to be an explicit nil

### UnsetNetworkGatewayApiHttpMaxStreamDurationSeconds
`func (o *ContainerAdvancedSettings) UnsetNetworkGatewayApiHttpMaxStreamDurationSeconds()`

UnsetNetworkGatewayApiHttpMaxStreamDurationSeconds ensures that no value is present for NetworkGatewayApiHttpMaxStreamDurationSeconds, not even an explicit nil
### GetNetworkGatewayApiRetryNumRetries

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiRetryNumRetries() int32`

GetNetworkGatewayApiRetryNumRetries returns the NetworkGatewayApiRetryNumRetries field if non-nil, zero value otherwise.

### GetNetworkGatewayApiRetryNumRetriesOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiRetryNumRetriesOk() (*int32, bool)`

GetNetworkGatewayApiRetryNumRetriesOk returns a tuple with the NetworkGatewayApiRetryNumRetries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiRetryNumRetries

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiRetryNumRetries(v int32)`

SetNetworkGatewayApiRetryNumRetries sets NetworkGatewayApiRetryNumRetries field to given value.

### HasNetworkGatewayApiRetryNumRetries

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiRetryNumRetries() bool`

HasNetworkGatewayApiRetryNumRetries returns a boolean if a field has been set.

### SetNetworkGatewayApiRetryNumRetriesNil

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiRetryNumRetriesNil(b bool)`

 SetNetworkGatewayApiRetryNumRetriesNil sets the value for NetworkGatewayApiRetryNumRetries to be an explicit nil

### UnsetNetworkGatewayApiRetryNumRetries
`func (o *ContainerAdvancedSettings) UnsetNetworkGatewayApiRetryNumRetries()`

UnsetNetworkGatewayApiRetryNumRetries ensures that no value is present for NetworkGatewayApiRetryNumRetries, not even an explicit nil
### GetNetworkGatewayApiRetryRetryOn

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiRetryRetryOn() string`

GetNetworkGatewayApiRetryRetryOn returns the NetworkGatewayApiRetryRetryOn field if non-nil, zero value otherwise.

### GetNetworkGatewayApiRetryRetryOnOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiRetryRetryOnOk() (*string, bool)`

GetNetworkGatewayApiRetryRetryOnOk returns a tuple with the NetworkGatewayApiRetryRetryOn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiRetryRetryOn

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiRetryRetryOn(v string)`

SetNetworkGatewayApiRetryRetryOn sets NetworkGatewayApiRetryRetryOn field to given value.

### HasNetworkGatewayApiRetryRetryOn

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiRetryRetryOn() bool`

HasNetworkGatewayApiRetryRetryOn returns a boolean if a field has been set.

### SetNetworkGatewayApiRetryRetryOnNil

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiRetryRetryOnNil(b bool)`

 SetNetworkGatewayApiRetryRetryOnNil sets the value for NetworkGatewayApiRetryRetryOn to be an explicit nil

### UnsetNetworkGatewayApiRetryRetryOn
`func (o *ContainerAdvancedSettings) UnsetNetworkGatewayApiRetryRetryOn()`

UnsetNetworkGatewayApiRetryRetryOn ensures that no value is present for NetworkGatewayApiRetryRetryOn, not even an explicit nil
### GetNetworkGatewayApiRetryHttpStatusCodes

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiRetryHttpStatusCodes() string`

GetNetworkGatewayApiRetryHttpStatusCodes returns the NetworkGatewayApiRetryHttpStatusCodes field if non-nil, zero value otherwise.

### GetNetworkGatewayApiRetryHttpStatusCodesOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiRetryHttpStatusCodesOk() (*string, bool)`

GetNetworkGatewayApiRetryHttpStatusCodesOk returns a tuple with the NetworkGatewayApiRetryHttpStatusCodes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiRetryHttpStatusCodes

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiRetryHttpStatusCodes(v string)`

SetNetworkGatewayApiRetryHttpStatusCodes sets NetworkGatewayApiRetryHttpStatusCodes field to given value.

### HasNetworkGatewayApiRetryHttpStatusCodes

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiRetryHttpStatusCodes() bool`

HasNetworkGatewayApiRetryHttpStatusCodes returns a boolean if a field has been set.

### SetNetworkGatewayApiRetryHttpStatusCodesNil

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiRetryHttpStatusCodesNil(b bool)`

 SetNetworkGatewayApiRetryHttpStatusCodesNil sets the value for NetworkGatewayApiRetryHttpStatusCodes to be an explicit nil

### UnsetNetworkGatewayApiRetryHttpStatusCodes
`func (o *ContainerAdvancedSettings) UnsetNetworkGatewayApiRetryHttpStatusCodes()`

UnsetNetworkGatewayApiRetryHttpStatusCodes ensures that no value is present for NetworkGatewayApiRetryHttpStatusCodes, not even an explicit nil
### GetNetworkGatewayApiRetryPerTryTimeoutSeconds

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiRetryPerTryTimeoutSeconds() int32`

GetNetworkGatewayApiRetryPerTryTimeoutSeconds returns the NetworkGatewayApiRetryPerTryTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkGatewayApiRetryPerTryTimeoutSecondsOk

`func (o *ContainerAdvancedSettings) GetNetworkGatewayApiRetryPerTryTimeoutSecondsOk() (*int32, bool)`

GetNetworkGatewayApiRetryPerTryTimeoutSecondsOk returns a tuple with the NetworkGatewayApiRetryPerTryTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiRetryPerTryTimeoutSeconds

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiRetryPerTryTimeoutSeconds(v int32)`

SetNetworkGatewayApiRetryPerTryTimeoutSeconds sets NetworkGatewayApiRetryPerTryTimeoutSeconds field to given value.

### HasNetworkGatewayApiRetryPerTryTimeoutSeconds

`func (o *ContainerAdvancedSettings) HasNetworkGatewayApiRetryPerTryTimeoutSeconds() bool`

HasNetworkGatewayApiRetryPerTryTimeoutSeconds returns a boolean if a field has been set.

### SetNetworkGatewayApiRetryPerTryTimeoutSecondsNil

`func (o *ContainerAdvancedSettings) SetNetworkGatewayApiRetryPerTryTimeoutSecondsNil(b bool)`

 SetNetworkGatewayApiRetryPerTryTimeoutSecondsNil sets the value for NetworkGatewayApiRetryPerTryTimeoutSeconds to be an explicit nil

### UnsetNetworkGatewayApiRetryPerTryTimeoutSeconds
`func (o *ContainerAdvancedSettings) UnsetNetworkGatewayApiRetryPerTryTimeoutSeconds()`

UnsetNetworkGatewayApiRetryPerTryTimeoutSeconds ensures that no value is present for NetworkGatewayApiRetryPerTryTimeoutSeconds, not even an explicit nil
### GetNetworkIngressBasicAuthEnvVar

`func (o *ContainerAdvancedSettings) GetNetworkIngressBasicAuthEnvVar() string`

GetNetworkIngressBasicAuthEnvVar returns the NetworkIngressBasicAuthEnvVar field if non-nil, zero value otherwise.

### GetNetworkIngressBasicAuthEnvVarOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressBasicAuthEnvVarOk() (*string, bool)`

GetNetworkIngressBasicAuthEnvVarOk returns a tuple with the NetworkIngressBasicAuthEnvVar field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressBasicAuthEnvVar

`func (o *ContainerAdvancedSettings) SetNetworkIngressBasicAuthEnvVar(v string)`

SetNetworkIngressBasicAuthEnvVar sets NetworkIngressBasicAuthEnvVar field to given value.

### HasNetworkIngressBasicAuthEnvVar

`func (o *ContainerAdvancedSettings) HasNetworkIngressBasicAuthEnvVar() bool`

HasNetworkIngressBasicAuthEnvVar returns a boolean if a field has been set.

### GetNetworkIngressEnableStickySession

`func (o *ContainerAdvancedSettings) GetNetworkIngressEnableStickySession() bool`

GetNetworkIngressEnableStickySession returns the NetworkIngressEnableStickySession field if non-nil, zero value otherwise.

### GetNetworkIngressEnableStickySessionOk

`func (o *ContainerAdvancedSettings) GetNetworkIngressEnableStickySessionOk() (*bool, bool)`

GetNetworkIngressEnableStickySessionOk returns a tuple with the NetworkIngressEnableStickySession field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressEnableStickySession

`func (o *ContainerAdvancedSettings) SetNetworkIngressEnableStickySession(v bool)`

SetNetworkIngressEnableStickySession sets NetworkIngressEnableStickySession field to given value.

### HasNetworkIngressEnableStickySession

`func (o *ContainerAdvancedSettings) HasNetworkIngressEnableStickySession() bool`

HasNetworkIngressEnableStickySession returns a boolean if a field has been set.

### GetSecurityServiceAccountName

`func (o *ContainerAdvancedSettings) GetSecurityServiceAccountName() string`

GetSecurityServiceAccountName returns the SecurityServiceAccountName field if non-nil, zero value otherwise.

### GetSecurityServiceAccountNameOk

`func (o *ContainerAdvancedSettings) GetSecurityServiceAccountNameOk() (*string, bool)`

GetSecurityServiceAccountNameOk returns a tuple with the SecurityServiceAccountName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecurityServiceAccountName

`func (o *ContainerAdvancedSettings) SetSecurityServiceAccountName(v string)`

SetSecurityServiceAccountName sets SecurityServiceAccountName field to given value.

### HasSecurityServiceAccountName

`func (o *ContainerAdvancedSettings) HasSecurityServiceAccountName() bool`

HasSecurityServiceAccountName returns a boolean if a field has been set.

### GetHpaCpuAverageUtilizationPercent

`func (o *ContainerAdvancedSettings) GetHpaCpuAverageUtilizationPercent() int32`

GetHpaCpuAverageUtilizationPercent returns the HpaCpuAverageUtilizationPercent field if non-nil, zero value otherwise.

### GetHpaCpuAverageUtilizationPercentOk

`func (o *ContainerAdvancedSettings) GetHpaCpuAverageUtilizationPercentOk() (*int32, bool)`

GetHpaCpuAverageUtilizationPercentOk returns a tuple with the HpaCpuAverageUtilizationPercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHpaCpuAverageUtilizationPercent

`func (o *ContainerAdvancedSettings) SetHpaCpuAverageUtilizationPercent(v int32)`

SetHpaCpuAverageUtilizationPercent sets HpaCpuAverageUtilizationPercent field to given value.

### HasHpaCpuAverageUtilizationPercent

`func (o *ContainerAdvancedSettings) HasHpaCpuAverageUtilizationPercent() bool`

HasHpaCpuAverageUtilizationPercent returns a boolean if a field has been set.

### GetHpaMemoryAverageUtilizationPercent

`func (o *ContainerAdvancedSettings) GetHpaMemoryAverageUtilizationPercent() int32`

GetHpaMemoryAverageUtilizationPercent returns the HpaMemoryAverageUtilizationPercent field if non-nil, zero value otherwise.

### GetHpaMemoryAverageUtilizationPercentOk

`func (o *ContainerAdvancedSettings) GetHpaMemoryAverageUtilizationPercentOk() (*int32, bool)`

GetHpaMemoryAverageUtilizationPercentOk returns a tuple with the HpaMemoryAverageUtilizationPercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHpaMemoryAverageUtilizationPercent

`func (o *ContainerAdvancedSettings) SetHpaMemoryAverageUtilizationPercent(v int32)`

SetHpaMemoryAverageUtilizationPercent sets HpaMemoryAverageUtilizationPercent field to given value.

### HasHpaMemoryAverageUtilizationPercent

`func (o *ContainerAdvancedSettings) HasHpaMemoryAverageUtilizationPercent() bool`

HasHpaMemoryAverageUtilizationPercent returns a boolean if a field has been set.

### SetHpaMemoryAverageUtilizationPercentNil

`func (o *ContainerAdvancedSettings) SetHpaMemoryAverageUtilizationPercentNil(b bool)`

 SetHpaMemoryAverageUtilizationPercentNil sets the value for HpaMemoryAverageUtilizationPercent to be an explicit nil

### UnsetHpaMemoryAverageUtilizationPercent
`func (o *ContainerAdvancedSettings) UnsetHpaMemoryAverageUtilizationPercent()`

UnsetHpaMemoryAverageUtilizationPercent ensures that no value is present for HpaMemoryAverageUtilizationPercent, not even an explicit nil
### GetSecurityAutomountServiceAccountToken

`func (o *ContainerAdvancedSettings) GetSecurityAutomountServiceAccountToken() bool`

GetSecurityAutomountServiceAccountToken returns the SecurityAutomountServiceAccountToken field if non-nil, zero value otherwise.

### GetSecurityAutomountServiceAccountTokenOk

`func (o *ContainerAdvancedSettings) GetSecurityAutomountServiceAccountTokenOk() (*bool, bool)`

GetSecurityAutomountServiceAccountTokenOk returns a tuple with the SecurityAutomountServiceAccountToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecurityAutomountServiceAccountToken

`func (o *ContainerAdvancedSettings) SetSecurityAutomountServiceAccountToken(v bool)`

SetSecurityAutomountServiceAccountToken sets SecurityAutomountServiceAccountToken field to given value.

### HasSecurityAutomountServiceAccountToken

`func (o *ContainerAdvancedSettings) HasSecurityAutomountServiceAccountToken() bool`

HasSecurityAutomountServiceAccountToken returns a boolean if a field has been set.

### GetSecurityReadOnlyRootFilesystem

`func (o *ContainerAdvancedSettings) GetSecurityReadOnlyRootFilesystem() bool`

GetSecurityReadOnlyRootFilesystem returns the SecurityReadOnlyRootFilesystem field if non-nil, zero value otherwise.

### GetSecurityReadOnlyRootFilesystemOk

`func (o *ContainerAdvancedSettings) GetSecurityReadOnlyRootFilesystemOk() (*bool, bool)`

GetSecurityReadOnlyRootFilesystemOk returns a tuple with the SecurityReadOnlyRootFilesystem field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecurityReadOnlyRootFilesystem

`func (o *ContainerAdvancedSettings) SetSecurityReadOnlyRootFilesystem(v bool)`

SetSecurityReadOnlyRootFilesystem sets SecurityReadOnlyRootFilesystem field to given value.

### HasSecurityReadOnlyRootFilesystem

`func (o *ContainerAdvancedSettings) HasSecurityReadOnlyRootFilesystem() bool`

HasSecurityReadOnlyRootFilesystem returns a boolean if a field has been set.

### GetResourcesOverrideLimitCpuInMilli

`func (o *ContainerAdvancedSettings) GetResourcesOverrideLimitCpuInMilli() int32`

GetResourcesOverrideLimitCpuInMilli returns the ResourcesOverrideLimitCpuInMilli field if non-nil, zero value otherwise.

### GetResourcesOverrideLimitCpuInMilliOk

`func (o *ContainerAdvancedSettings) GetResourcesOverrideLimitCpuInMilliOk() (*int32, bool)`

GetResourcesOverrideLimitCpuInMilliOk returns a tuple with the ResourcesOverrideLimitCpuInMilli field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourcesOverrideLimitCpuInMilli

`func (o *ContainerAdvancedSettings) SetResourcesOverrideLimitCpuInMilli(v int32)`

SetResourcesOverrideLimitCpuInMilli sets ResourcesOverrideLimitCpuInMilli field to given value.

### HasResourcesOverrideLimitCpuInMilli

`func (o *ContainerAdvancedSettings) HasResourcesOverrideLimitCpuInMilli() bool`

HasResourcesOverrideLimitCpuInMilli returns a boolean if a field has been set.

### SetResourcesOverrideLimitCpuInMilliNil

`func (o *ContainerAdvancedSettings) SetResourcesOverrideLimitCpuInMilliNil(b bool)`

 SetResourcesOverrideLimitCpuInMilliNil sets the value for ResourcesOverrideLimitCpuInMilli to be an explicit nil

### UnsetResourcesOverrideLimitCpuInMilli
`func (o *ContainerAdvancedSettings) UnsetResourcesOverrideLimitCpuInMilli()`

UnsetResourcesOverrideLimitCpuInMilli ensures that no value is present for ResourcesOverrideLimitCpuInMilli, not even an explicit nil
### GetResourcesOverrideLimitRamInMib

`func (o *ContainerAdvancedSettings) GetResourcesOverrideLimitRamInMib() int32`

GetResourcesOverrideLimitRamInMib returns the ResourcesOverrideLimitRamInMib field if non-nil, zero value otherwise.

### GetResourcesOverrideLimitRamInMibOk

`func (o *ContainerAdvancedSettings) GetResourcesOverrideLimitRamInMibOk() (*int32, bool)`

GetResourcesOverrideLimitRamInMibOk returns a tuple with the ResourcesOverrideLimitRamInMib field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourcesOverrideLimitRamInMib

`func (o *ContainerAdvancedSettings) SetResourcesOverrideLimitRamInMib(v int32)`

SetResourcesOverrideLimitRamInMib sets ResourcesOverrideLimitRamInMib field to given value.

### HasResourcesOverrideLimitRamInMib

`func (o *ContainerAdvancedSettings) HasResourcesOverrideLimitRamInMib() bool`

HasResourcesOverrideLimitRamInMib returns a boolean if a field has been set.

### SetResourcesOverrideLimitRamInMibNil

`func (o *ContainerAdvancedSettings) SetResourcesOverrideLimitRamInMibNil(b bool)`

 SetResourcesOverrideLimitRamInMibNil sets the value for ResourcesOverrideLimitRamInMib to be an explicit nil

### UnsetResourcesOverrideLimitRamInMib
`func (o *ContainerAdvancedSettings) UnsetResourcesOverrideLimitRamInMib()`

UnsetResourcesOverrideLimitRamInMib ensures that no value is present for ResourcesOverrideLimitRamInMib, not even an explicit nil
### GetNetworkDnsNdots

`func (o *ContainerAdvancedSettings) GetNetworkDnsNdots() int32`

GetNetworkDnsNdots returns the NetworkDnsNdots field if non-nil, zero value otherwise.

### GetNetworkDnsNdotsOk

`func (o *ContainerAdvancedSettings) GetNetworkDnsNdotsOk() (*int32, bool)`

GetNetworkDnsNdotsOk returns a tuple with the NetworkDnsNdots field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkDnsNdots

`func (o *ContainerAdvancedSettings) SetNetworkDnsNdots(v int32)`

SetNetworkDnsNdots sets NetworkDnsNdots field to given value.

### HasNetworkDnsNdots

`func (o *ContainerAdvancedSettings) HasNetworkDnsNdots() bool`

HasNetworkDnsNdots returns a boolean if a field has been set.

### SetNetworkDnsNdotsNil

`func (o *ContainerAdvancedSettings) SetNetworkDnsNdotsNil(b bool)`

 SetNetworkDnsNdotsNil sets the value for NetworkDnsNdots to be an explicit nil

### UnsetNetworkDnsNdots
`func (o *ContainerAdvancedSettings) UnsetNetworkDnsNdots()`

UnsetNetworkDnsNdots ensures that no value is present for NetworkDnsNdots, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


