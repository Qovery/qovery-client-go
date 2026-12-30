# HelmAdvancedSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Warnings** | Pointer to [**[]AdvancedSettingsWarning**](AdvancedSettingsWarning.md) | The keys of a PUT body that name no setting, which the save ignored. Sent only in the 200 of a PUT that ignored keys: absent everywhere else. The API ignores it in a request body, so an answer can be sent back as it is. | [optional] [readonly] 
**DeploymentCustomDomainCheckEnabled** | Pointer to **bool** | disable custom domain check when deploying a helm | [optional] 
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
**NetworkIngressBasicAuthEnvVar** | Pointer to **string** | Set the name of an environment variable to use as a basic authentication (&#x60;login:crypted_password&#x60;) from &#x60;htpasswd&#x60; command. You can add multiples comma separated values.  | [optional] 
**NetworkIngressEnableStickySession** | Pointer to **bool** | Enable the load balancer to bind a user&#39;s session to a specific target. This ensures that all requests from the user during the session are sent to the same target  | [optional] 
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

## Methods

### NewHelmAdvancedSettings

`func NewHelmAdvancedSettings() *HelmAdvancedSettings`

NewHelmAdvancedSettings instantiates a new HelmAdvancedSettings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewHelmAdvancedSettingsWithDefaults

`func NewHelmAdvancedSettingsWithDefaults() *HelmAdvancedSettings`

NewHelmAdvancedSettingsWithDefaults instantiates a new HelmAdvancedSettings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetWarnings

`func (o *HelmAdvancedSettings) GetWarnings() []AdvancedSettingsWarning`

GetWarnings returns the Warnings field if non-nil, zero value otherwise.

### GetWarningsOk

`func (o *HelmAdvancedSettings) GetWarningsOk() (*[]AdvancedSettingsWarning, bool)`

GetWarningsOk returns a tuple with the Warnings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarnings

`func (o *HelmAdvancedSettings) SetWarnings(v []AdvancedSettingsWarning)`

SetWarnings sets Warnings field to given value.

### HasWarnings

`func (o *HelmAdvancedSettings) HasWarnings() bool`

HasWarnings returns a boolean if a field has been set.

### GetDeploymentCustomDomainCheckEnabled

`func (o *HelmAdvancedSettings) GetDeploymentCustomDomainCheckEnabled() bool`

GetDeploymentCustomDomainCheckEnabled returns the DeploymentCustomDomainCheckEnabled field if non-nil, zero value otherwise.

### GetDeploymentCustomDomainCheckEnabledOk

`func (o *HelmAdvancedSettings) GetDeploymentCustomDomainCheckEnabledOk() (*bool, bool)`

GetDeploymentCustomDomainCheckEnabledOk returns a tuple with the DeploymentCustomDomainCheckEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentCustomDomainCheckEnabled

`func (o *HelmAdvancedSettings) SetDeploymentCustomDomainCheckEnabled(v bool)`

SetDeploymentCustomDomainCheckEnabled sets DeploymentCustomDomainCheckEnabled field to given value.

### HasDeploymentCustomDomainCheckEnabled

`func (o *HelmAdvancedSettings) HasDeploymentCustomDomainCheckEnabled() bool`

HasDeploymentCustomDomainCheckEnabled returns a boolean if a field has been set.

### GetNetworkIngressProxyBodySizeMb

`func (o *HelmAdvancedSettings) GetNetworkIngressProxyBodySizeMb() int32`

GetNetworkIngressProxyBodySizeMb returns the NetworkIngressProxyBodySizeMb field if non-nil, zero value otherwise.

### GetNetworkIngressProxyBodySizeMbOk

`func (o *HelmAdvancedSettings) GetNetworkIngressProxyBodySizeMbOk() (*int32, bool)`

GetNetworkIngressProxyBodySizeMbOk returns a tuple with the NetworkIngressProxyBodySizeMb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressProxyBodySizeMb

`func (o *HelmAdvancedSettings) SetNetworkIngressProxyBodySizeMb(v int32)`

SetNetworkIngressProxyBodySizeMb sets NetworkIngressProxyBodySizeMb field to given value.

### HasNetworkIngressProxyBodySizeMb

`func (o *HelmAdvancedSettings) HasNetworkIngressProxyBodySizeMb() bool`

HasNetworkIngressProxyBodySizeMb returns a boolean if a field has been set.

### GetNetworkIngressForceSslRedirect

`func (o *HelmAdvancedSettings) GetNetworkIngressForceSslRedirect() bool`

GetNetworkIngressForceSslRedirect returns the NetworkIngressForceSslRedirect field if non-nil, zero value otherwise.

### GetNetworkIngressForceSslRedirectOk

`func (o *HelmAdvancedSettings) GetNetworkIngressForceSslRedirectOk() (*bool, bool)`

GetNetworkIngressForceSslRedirectOk returns a tuple with the NetworkIngressForceSslRedirect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressForceSslRedirect

`func (o *HelmAdvancedSettings) SetNetworkIngressForceSslRedirect(v bool)`

SetNetworkIngressForceSslRedirect sets NetworkIngressForceSslRedirect field to given value.

### HasNetworkIngressForceSslRedirect

`func (o *HelmAdvancedSettings) HasNetworkIngressForceSslRedirect() bool`

HasNetworkIngressForceSslRedirect returns a boolean if a field has been set.

### GetNetworkIngressEnableCors

`func (o *HelmAdvancedSettings) GetNetworkIngressEnableCors() bool`

GetNetworkIngressEnableCors returns the NetworkIngressEnableCors field if non-nil, zero value otherwise.

### GetNetworkIngressEnableCorsOk

`func (o *HelmAdvancedSettings) GetNetworkIngressEnableCorsOk() (*bool, bool)`

GetNetworkIngressEnableCorsOk returns a tuple with the NetworkIngressEnableCors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressEnableCors

`func (o *HelmAdvancedSettings) SetNetworkIngressEnableCors(v bool)`

SetNetworkIngressEnableCors sets NetworkIngressEnableCors field to given value.

### HasNetworkIngressEnableCors

`func (o *HelmAdvancedSettings) HasNetworkIngressEnableCors() bool`

HasNetworkIngressEnableCors returns a boolean if a field has been set.

### GetNetworkIngressCorsAllowOrigin

`func (o *HelmAdvancedSettings) GetNetworkIngressCorsAllowOrigin() string`

GetNetworkIngressCorsAllowOrigin returns the NetworkIngressCorsAllowOrigin field if non-nil, zero value otherwise.

### GetNetworkIngressCorsAllowOriginOk

`func (o *HelmAdvancedSettings) GetNetworkIngressCorsAllowOriginOk() (*string, bool)`

GetNetworkIngressCorsAllowOriginOk returns a tuple with the NetworkIngressCorsAllowOrigin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressCorsAllowOrigin

`func (o *HelmAdvancedSettings) SetNetworkIngressCorsAllowOrigin(v string)`

SetNetworkIngressCorsAllowOrigin sets NetworkIngressCorsAllowOrigin field to given value.

### HasNetworkIngressCorsAllowOrigin

`func (o *HelmAdvancedSettings) HasNetworkIngressCorsAllowOrigin() bool`

HasNetworkIngressCorsAllowOrigin returns a boolean if a field has been set.

### GetNetworkIngressCorsAllowMethods

`func (o *HelmAdvancedSettings) GetNetworkIngressCorsAllowMethods() string`

GetNetworkIngressCorsAllowMethods returns the NetworkIngressCorsAllowMethods field if non-nil, zero value otherwise.

### GetNetworkIngressCorsAllowMethodsOk

`func (o *HelmAdvancedSettings) GetNetworkIngressCorsAllowMethodsOk() (*string, bool)`

GetNetworkIngressCorsAllowMethodsOk returns a tuple with the NetworkIngressCorsAllowMethods field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressCorsAllowMethods

`func (o *HelmAdvancedSettings) SetNetworkIngressCorsAllowMethods(v string)`

SetNetworkIngressCorsAllowMethods sets NetworkIngressCorsAllowMethods field to given value.

### HasNetworkIngressCorsAllowMethods

`func (o *HelmAdvancedSettings) HasNetworkIngressCorsAllowMethods() bool`

HasNetworkIngressCorsAllowMethods returns a boolean if a field has been set.

### GetNetworkIngressCorsAllowHeaders

`func (o *HelmAdvancedSettings) GetNetworkIngressCorsAllowHeaders() string`

GetNetworkIngressCorsAllowHeaders returns the NetworkIngressCorsAllowHeaders field if non-nil, zero value otherwise.

### GetNetworkIngressCorsAllowHeadersOk

`func (o *HelmAdvancedSettings) GetNetworkIngressCorsAllowHeadersOk() (*string, bool)`

GetNetworkIngressCorsAllowHeadersOk returns a tuple with the NetworkIngressCorsAllowHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressCorsAllowHeaders

`func (o *HelmAdvancedSettings) SetNetworkIngressCorsAllowHeaders(v string)`

SetNetworkIngressCorsAllowHeaders sets NetworkIngressCorsAllowHeaders field to given value.

### HasNetworkIngressCorsAllowHeaders

`func (o *HelmAdvancedSettings) HasNetworkIngressCorsAllowHeaders() bool`

HasNetworkIngressCorsAllowHeaders returns a boolean if a field has been set.

### GetNetworkIngressProxyBufferSizeKb

`func (o *HelmAdvancedSettings) GetNetworkIngressProxyBufferSizeKb() int32`

GetNetworkIngressProxyBufferSizeKb returns the NetworkIngressProxyBufferSizeKb field if non-nil, zero value otherwise.

### GetNetworkIngressProxyBufferSizeKbOk

`func (o *HelmAdvancedSettings) GetNetworkIngressProxyBufferSizeKbOk() (*int32, bool)`

GetNetworkIngressProxyBufferSizeKbOk returns a tuple with the NetworkIngressProxyBufferSizeKb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressProxyBufferSizeKb

`func (o *HelmAdvancedSettings) SetNetworkIngressProxyBufferSizeKb(v int32)`

SetNetworkIngressProxyBufferSizeKb sets NetworkIngressProxyBufferSizeKb field to given value.

### HasNetworkIngressProxyBufferSizeKb

`func (o *HelmAdvancedSettings) HasNetworkIngressProxyBufferSizeKb() bool`

HasNetworkIngressProxyBufferSizeKb returns a boolean if a field has been set.

### GetNetworkIngressKeepaliveTimeSeconds

`func (o *HelmAdvancedSettings) GetNetworkIngressKeepaliveTimeSeconds() int32`

GetNetworkIngressKeepaliveTimeSeconds returns the NetworkIngressKeepaliveTimeSeconds field if non-nil, zero value otherwise.

### GetNetworkIngressKeepaliveTimeSecondsOk

`func (o *HelmAdvancedSettings) GetNetworkIngressKeepaliveTimeSecondsOk() (*int32, bool)`

GetNetworkIngressKeepaliveTimeSecondsOk returns a tuple with the NetworkIngressKeepaliveTimeSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressKeepaliveTimeSeconds

`func (o *HelmAdvancedSettings) SetNetworkIngressKeepaliveTimeSeconds(v int32)`

SetNetworkIngressKeepaliveTimeSeconds sets NetworkIngressKeepaliveTimeSeconds field to given value.

### HasNetworkIngressKeepaliveTimeSeconds

`func (o *HelmAdvancedSettings) HasNetworkIngressKeepaliveTimeSeconds() bool`

HasNetworkIngressKeepaliveTimeSeconds returns a boolean if a field has been set.

### GetNetworkIngressKeepaliveTimeoutSeconds

`func (o *HelmAdvancedSettings) GetNetworkIngressKeepaliveTimeoutSeconds() int32`

GetNetworkIngressKeepaliveTimeoutSeconds returns the NetworkIngressKeepaliveTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkIngressKeepaliveTimeoutSecondsOk

`func (o *HelmAdvancedSettings) GetNetworkIngressKeepaliveTimeoutSecondsOk() (*int32, bool)`

GetNetworkIngressKeepaliveTimeoutSecondsOk returns a tuple with the NetworkIngressKeepaliveTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressKeepaliveTimeoutSeconds

`func (o *HelmAdvancedSettings) SetNetworkIngressKeepaliveTimeoutSeconds(v int32)`

SetNetworkIngressKeepaliveTimeoutSeconds sets NetworkIngressKeepaliveTimeoutSeconds field to given value.

### HasNetworkIngressKeepaliveTimeoutSeconds

`func (o *HelmAdvancedSettings) HasNetworkIngressKeepaliveTimeoutSeconds() bool`

HasNetworkIngressKeepaliveTimeoutSeconds returns a boolean if a field has been set.

### GetNetworkIngressSendTimeoutSeconds

`func (o *HelmAdvancedSettings) GetNetworkIngressSendTimeoutSeconds() int32`

GetNetworkIngressSendTimeoutSeconds returns the NetworkIngressSendTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkIngressSendTimeoutSecondsOk

`func (o *HelmAdvancedSettings) GetNetworkIngressSendTimeoutSecondsOk() (*int32, bool)`

GetNetworkIngressSendTimeoutSecondsOk returns a tuple with the NetworkIngressSendTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressSendTimeoutSeconds

`func (o *HelmAdvancedSettings) SetNetworkIngressSendTimeoutSeconds(v int32)`

SetNetworkIngressSendTimeoutSeconds sets NetworkIngressSendTimeoutSeconds field to given value.

### HasNetworkIngressSendTimeoutSeconds

`func (o *HelmAdvancedSettings) HasNetworkIngressSendTimeoutSeconds() bool`

HasNetworkIngressSendTimeoutSeconds returns a boolean if a field has been set.

### GetNetworkIngressProxyConnectTimeoutSeconds

`func (o *HelmAdvancedSettings) GetNetworkIngressProxyConnectTimeoutSeconds() int32`

GetNetworkIngressProxyConnectTimeoutSeconds returns the NetworkIngressProxyConnectTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkIngressProxyConnectTimeoutSecondsOk

`func (o *HelmAdvancedSettings) GetNetworkIngressProxyConnectTimeoutSecondsOk() (*int32, bool)`

GetNetworkIngressProxyConnectTimeoutSecondsOk returns a tuple with the NetworkIngressProxyConnectTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressProxyConnectTimeoutSeconds

`func (o *HelmAdvancedSettings) SetNetworkIngressProxyConnectTimeoutSeconds(v int32)`

SetNetworkIngressProxyConnectTimeoutSeconds sets NetworkIngressProxyConnectTimeoutSeconds field to given value.

### HasNetworkIngressProxyConnectTimeoutSeconds

`func (o *HelmAdvancedSettings) HasNetworkIngressProxyConnectTimeoutSeconds() bool`

HasNetworkIngressProxyConnectTimeoutSeconds returns a boolean if a field has been set.

### GetNetworkIngressProxySendTimeoutSeconds

`func (o *HelmAdvancedSettings) GetNetworkIngressProxySendTimeoutSeconds() int32`

GetNetworkIngressProxySendTimeoutSeconds returns the NetworkIngressProxySendTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkIngressProxySendTimeoutSecondsOk

`func (o *HelmAdvancedSettings) GetNetworkIngressProxySendTimeoutSecondsOk() (*int32, bool)`

GetNetworkIngressProxySendTimeoutSecondsOk returns a tuple with the NetworkIngressProxySendTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressProxySendTimeoutSeconds

`func (o *HelmAdvancedSettings) SetNetworkIngressProxySendTimeoutSeconds(v int32)`

SetNetworkIngressProxySendTimeoutSeconds sets NetworkIngressProxySendTimeoutSeconds field to given value.

### HasNetworkIngressProxySendTimeoutSeconds

`func (o *HelmAdvancedSettings) HasNetworkIngressProxySendTimeoutSeconds() bool`

HasNetworkIngressProxySendTimeoutSeconds returns a boolean if a field has been set.

### GetNetworkIngressProxyReadTimeoutSeconds

`func (o *HelmAdvancedSettings) GetNetworkIngressProxyReadTimeoutSeconds() int32`

GetNetworkIngressProxyReadTimeoutSeconds returns the NetworkIngressProxyReadTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkIngressProxyReadTimeoutSecondsOk

`func (o *HelmAdvancedSettings) GetNetworkIngressProxyReadTimeoutSecondsOk() (*int32, bool)`

GetNetworkIngressProxyReadTimeoutSecondsOk returns a tuple with the NetworkIngressProxyReadTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressProxyReadTimeoutSeconds

`func (o *HelmAdvancedSettings) SetNetworkIngressProxyReadTimeoutSeconds(v int32)`

SetNetworkIngressProxyReadTimeoutSeconds sets NetworkIngressProxyReadTimeoutSeconds field to given value.

### HasNetworkIngressProxyReadTimeoutSeconds

`func (o *HelmAdvancedSettings) HasNetworkIngressProxyReadTimeoutSeconds() bool`

HasNetworkIngressProxyReadTimeoutSeconds returns a boolean if a field has been set.

### GetNetworkIngressProxyBuffering

`func (o *HelmAdvancedSettings) GetNetworkIngressProxyBuffering() string`

GetNetworkIngressProxyBuffering returns the NetworkIngressProxyBuffering field if non-nil, zero value otherwise.

### GetNetworkIngressProxyBufferingOk

`func (o *HelmAdvancedSettings) GetNetworkIngressProxyBufferingOk() (*string, bool)`

GetNetworkIngressProxyBufferingOk returns a tuple with the NetworkIngressProxyBuffering field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressProxyBuffering

`func (o *HelmAdvancedSettings) SetNetworkIngressProxyBuffering(v string)`

SetNetworkIngressProxyBuffering sets NetworkIngressProxyBuffering field to given value.

### HasNetworkIngressProxyBuffering

`func (o *HelmAdvancedSettings) HasNetworkIngressProxyBuffering() bool`

HasNetworkIngressProxyBuffering returns a boolean if a field has been set.

### GetNetworkIngressProxyRequestBuffering

`func (o *HelmAdvancedSettings) GetNetworkIngressProxyRequestBuffering() string`

GetNetworkIngressProxyRequestBuffering returns the NetworkIngressProxyRequestBuffering field if non-nil, zero value otherwise.

### GetNetworkIngressProxyRequestBufferingOk

`func (o *HelmAdvancedSettings) GetNetworkIngressProxyRequestBufferingOk() (*string, bool)`

GetNetworkIngressProxyRequestBufferingOk returns a tuple with the NetworkIngressProxyRequestBuffering field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressProxyRequestBuffering

`func (o *HelmAdvancedSettings) SetNetworkIngressProxyRequestBuffering(v string)`

SetNetworkIngressProxyRequestBuffering sets NetworkIngressProxyRequestBuffering field to given value.

### HasNetworkIngressProxyRequestBuffering

`func (o *HelmAdvancedSettings) HasNetworkIngressProxyRequestBuffering() bool`

HasNetworkIngressProxyRequestBuffering returns a boolean if a field has been set.

### GetNetworkIngressGrpcSendTimeoutSeconds

`func (o *HelmAdvancedSettings) GetNetworkIngressGrpcSendTimeoutSeconds() int32`

GetNetworkIngressGrpcSendTimeoutSeconds returns the NetworkIngressGrpcSendTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkIngressGrpcSendTimeoutSecondsOk

`func (o *HelmAdvancedSettings) GetNetworkIngressGrpcSendTimeoutSecondsOk() (*int32, bool)`

GetNetworkIngressGrpcSendTimeoutSecondsOk returns a tuple with the NetworkIngressGrpcSendTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressGrpcSendTimeoutSeconds

`func (o *HelmAdvancedSettings) SetNetworkIngressGrpcSendTimeoutSeconds(v int32)`

SetNetworkIngressGrpcSendTimeoutSeconds sets NetworkIngressGrpcSendTimeoutSeconds field to given value.

### HasNetworkIngressGrpcSendTimeoutSeconds

`func (o *HelmAdvancedSettings) HasNetworkIngressGrpcSendTimeoutSeconds() bool`

HasNetworkIngressGrpcSendTimeoutSeconds returns a boolean if a field has been set.

### GetNetworkIngressGrpcReadTimeoutSeconds

`func (o *HelmAdvancedSettings) GetNetworkIngressGrpcReadTimeoutSeconds() int32`

GetNetworkIngressGrpcReadTimeoutSeconds returns the NetworkIngressGrpcReadTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkIngressGrpcReadTimeoutSecondsOk

`func (o *HelmAdvancedSettings) GetNetworkIngressGrpcReadTimeoutSecondsOk() (*int32, bool)`

GetNetworkIngressGrpcReadTimeoutSecondsOk returns a tuple with the NetworkIngressGrpcReadTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressGrpcReadTimeoutSeconds

`func (o *HelmAdvancedSettings) SetNetworkIngressGrpcReadTimeoutSeconds(v int32)`

SetNetworkIngressGrpcReadTimeoutSeconds sets NetworkIngressGrpcReadTimeoutSeconds field to given value.

### HasNetworkIngressGrpcReadTimeoutSeconds

`func (o *HelmAdvancedSettings) HasNetworkIngressGrpcReadTimeoutSeconds() bool`

HasNetworkIngressGrpcReadTimeoutSeconds returns a boolean if a field has been set.

### GetNetworkIngressWhitelistSourceRange

`func (o *HelmAdvancedSettings) GetNetworkIngressWhitelistSourceRange() string`

GetNetworkIngressWhitelistSourceRange returns the NetworkIngressWhitelistSourceRange field if non-nil, zero value otherwise.

### GetNetworkIngressWhitelistSourceRangeOk

`func (o *HelmAdvancedSettings) GetNetworkIngressWhitelistSourceRangeOk() (*string, bool)`

GetNetworkIngressWhitelistSourceRangeOk returns a tuple with the NetworkIngressWhitelistSourceRange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressWhitelistSourceRange

`func (o *HelmAdvancedSettings) SetNetworkIngressWhitelistSourceRange(v string)`

SetNetworkIngressWhitelistSourceRange sets NetworkIngressWhitelistSourceRange field to given value.

### HasNetworkIngressWhitelistSourceRange

`func (o *HelmAdvancedSettings) HasNetworkIngressWhitelistSourceRange() bool`

HasNetworkIngressWhitelistSourceRange returns a boolean if a field has been set.

### GetNetworkIngressDenylistSourceRange

`func (o *HelmAdvancedSettings) GetNetworkIngressDenylistSourceRange() string`

GetNetworkIngressDenylistSourceRange returns the NetworkIngressDenylistSourceRange field if non-nil, zero value otherwise.

### GetNetworkIngressDenylistSourceRangeOk

`func (o *HelmAdvancedSettings) GetNetworkIngressDenylistSourceRangeOk() (*string, bool)`

GetNetworkIngressDenylistSourceRangeOk returns a tuple with the NetworkIngressDenylistSourceRange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressDenylistSourceRange

`func (o *HelmAdvancedSettings) SetNetworkIngressDenylistSourceRange(v string)`

SetNetworkIngressDenylistSourceRange sets NetworkIngressDenylistSourceRange field to given value.

### HasNetworkIngressDenylistSourceRange

`func (o *HelmAdvancedSettings) HasNetworkIngressDenylistSourceRange() bool`

HasNetworkIngressDenylistSourceRange returns a boolean if a field has been set.

### GetNetworkIngressExtraHeaders

`func (o *HelmAdvancedSettings) GetNetworkIngressExtraHeaders() string`

GetNetworkIngressExtraHeaders returns the NetworkIngressExtraHeaders field if non-nil, zero value otherwise.

### GetNetworkIngressExtraHeadersOk

`func (o *HelmAdvancedSettings) GetNetworkIngressExtraHeadersOk() (*string, bool)`

GetNetworkIngressExtraHeadersOk returns a tuple with the NetworkIngressExtraHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressExtraHeaders

`func (o *HelmAdvancedSettings) SetNetworkIngressExtraHeaders(v string)`

SetNetworkIngressExtraHeaders sets NetworkIngressExtraHeaders field to given value.

### HasNetworkIngressExtraHeaders

`func (o *HelmAdvancedSettings) HasNetworkIngressExtraHeaders() bool`

HasNetworkIngressExtraHeaders returns a boolean if a field has been set.

### GetNetworkIngressBasicAuthEnvVar

`func (o *HelmAdvancedSettings) GetNetworkIngressBasicAuthEnvVar() string`

GetNetworkIngressBasicAuthEnvVar returns the NetworkIngressBasicAuthEnvVar field if non-nil, zero value otherwise.

### GetNetworkIngressBasicAuthEnvVarOk

`func (o *HelmAdvancedSettings) GetNetworkIngressBasicAuthEnvVarOk() (*string, bool)`

GetNetworkIngressBasicAuthEnvVarOk returns a tuple with the NetworkIngressBasicAuthEnvVar field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressBasicAuthEnvVar

`func (o *HelmAdvancedSettings) SetNetworkIngressBasicAuthEnvVar(v string)`

SetNetworkIngressBasicAuthEnvVar sets NetworkIngressBasicAuthEnvVar field to given value.

### HasNetworkIngressBasicAuthEnvVar

`func (o *HelmAdvancedSettings) HasNetworkIngressBasicAuthEnvVar() bool`

HasNetworkIngressBasicAuthEnvVar returns a boolean if a field has been set.

### GetNetworkIngressEnableStickySession

`func (o *HelmAdvancedSettings) GetNetworkIngressEnableStickySession() bool`

GetNetworkIngressEnableStickySession returns the NetworkIngressEnableStickySession field if non-nil, zero value otherwise.

### GetNetworkIngressEnableStickySessionOk

`func (o *HelmAdvancedSettings) GetNetworkIngressEnableStickySessionOk() (*bool, bool)`

GetNetworkIngressEnableStickySessionOk returns a tuple with the NetworkIngressEnableStickySession field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressEnableStickySession

`func (o *HelmAdvancedSettings) SetNetworkIngressEnableStickySession(v bool)`

SetNetworkIngressEnableStickySession sets NetworkIngressEnableStickySession field to given value.

### HasNetworkIngressEnableStickySession

`func (o *HelmAdvancedSettings) HasNetworkIngressEnableStickySession() bool`

HasNetworkIngressEnableStickySession returns a boolean if a field has been set.

### GetNetworkIngressAddHeaders

`func (o *HelmAdvancedSettings) GetNetworkIngressAddHeaders() map[string]string`

GetNetworkIngressAddHeaders returns the NetworkIngressAddHeaders field if non-nil, zero value otherwise.

### GetNetworkIngressAddHeadersOk

`func (o *HelmAdvancedSettings) GetNetworkIngressAddHeadersOk() (*map[string]string, bool)`

GetNetworkIngressAddHeadersOk returns a tuple with the NetworkIngressAddHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressAddHeaders

`func (o *HelmAdvancedSettings) SetNetworkIngressAddHeaders(v map[string]string)`

SetNetworkIngressAddHeaders sets NetworkIngressAddHeaders field to given value.

### HasNetworkIngressAddHeaders

`func (o *HelmAdvancedSettings) HasNetworkIngressAddHeaders() bool`

HasNetworkIngressAddHeaders returns a boolean if a field has been set.

### GetNetworkIngressProxySetHeaders

`func (o *HelmAdvancedSettings) GetNetworkIngressProxySetHeaders() map[string]string`

GetNetworkIngressProxySetHeaders returns the NetworkIngressProxySetHeaders field if non-nil, zero value otherwise.

### GetNetworkIngressProxySetHeadersOk

`func (o *HelmAdvancedSettings) GetNetworkIngressProxySetHeadersOk() (*map[string]string, bool)`

GetNetworkIngressProxySetHeadersOk returns a tuple with the NetworkIngressProxySetHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressProxySetHeaders

`func (o *HelmAdvancedSettings) SetNetworkIngressProxySetHeaders(v map[string]string)`

SetNetworkIngressProxySetHeaders sets NetworkIngressProxySetHeaders field to given value.

### HasNetworkIngressProxySetHeaders

`func (o *HelmAdvancedSettings) HasNetworkIngressProxySetHeaders() bool`

HasNetworkIngressProxySetHeaders returns a boolean if a field has been set.

### GetNetworkIngressNginxLimitRpm

`func (o *HelmAdvancedSettings) GetNetworkIngressNginxLimitRpm() int32`

GetNetworkIngressNginxLimitRpm returns the NetworkIngressNginxLimitRpm field if non-nil, zero value otherwise.

### GetNetworkIngressNginxLimitRpmOk

`func (o *HelmAdvancedSettings) GetNetworkIngressNginxLimitRpmOk() (*int32, bool)`

GetNetworkIngressNginxLimitRpmOk returns a tuple with the NetworkIngressNginxLimitRpm field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressNginxLimitRpm

`func (o *HelmAdvancedSettings) SetNetworkIngressNginxLimitRpm(v int32)`

SetNetworkIngressNginxLimitRpm sets NetworkIngressNginxLimitRpm field to given value.

### HasNetworkIngressNginxLimitRpm

`func (o *HelmAdvancedSettings) HasNetworkIngressNginxLimitRpm() bool`

HasNetworkIngressNginxLimitRpm returns a boolean if a field has been set.

### SetNetworkIngressNginxLimitRpmNil

`func (o *HelmAdvancedSettings) SetNetworkIngressNginxLimitRpmNil(b bool)`

 SetNetworkIngressNginxLimitRpmNil sets the value for NetworkIngressNginxLimitRpm to be an explicit nil

### UnsetNetworkIngressNginxLimitRpm
`func (o *HelmAdvancedSettings) UnsetNetworkIngressNginxLimitRpm()`

UnsetNetworkIngressNginxLimitRpm ensures that no value is present for NetworkIngressNginxLimitRpm, not even an explicit nil
### GetNetworkIngressNginxLimitRps

`func (o *HelmAdvancedSettings) GetNetworkIngressNginxLimitRps() int32`

GetNetworkIngressNginxLimitRps returns the NetworkIngressNginxLimitRps field if non-nil, zero value otherwise.

### GetNetworkIngressNginxLimitRpsOk

`func (o *HelmAdvancedSettings) GetNetworkIngressNginxLimitRpsOk() (*int32, bool)`

GetNetworkIngressNginxLimitRpsOk returns a tuple with the NetworkIngressNginxLimitRps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressNginxLimitRps

`func (o *HelmAdvancedSettings) SetNetworkIngressNginxLimitRps(v int32)`

SetNetworkIngressNginxLimitRps sets NetworkIngressNginxLimitRps field to given value.

### HasNetworkIngressNginxLimitRps

`func (o *HelmAdvancedSettings) HasNetworkIngressNginxLimitRps() bool`

HasNetworkIngressNginxLimitRps returns a boolean if a field has been set.

### SetNetworkIngressNginxLimitRpsNil

`func (o *HelmAdvancedSettings) SetNetworkIngressNginxLimitRpsNil(b bool)`

 SetNetworkIngressNginxLimitRpsNil sets the value for NetworkIngressNginxLimitRps to be an explicit nil

### UnsetNetworkIngressNginxLimitRps
`func (o *HelmAdvancedSettings) UnsetNetworkIngressNginxLimitRps()`

UnsetNetworkIngressNginxLimitRps ensures that no value is present for NetworkIngressNginxLimitRps, not even an explicit nil
### GetNetworkIngressNginxLimitBurstMultiplier

`func (o *HelmAdvancedSettings) GetNetworkIngressNginxLimitBurstMultiplier() int32`

GetNetworkIngressNginxLimitBurstMultiplier returns the NetworkIngressNginxLimitBurstMultiplier field if non-nil, zero value otherwise.

### GetNetworkIngressNginxLimitBurstMultiplierOk

`func (o *HelmAdvancedSettings) GetNetworkIngressNginxLimitBurstMultiplierOk() (*int32, bool)`

GetNetworkIngressNginxLimitBurstMultiplierOk returns a tuple with the NetworkIngressNginxLimitBurstMultiplier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressNginxLimitBurstMultiplier

`func (o *HelmAdvancedSettings) SetNetworkIngressNginxLimitBurstMultiplier(v int32)`

SetNetworkIngressNginxLimitBurstMultiplier sets NetworkIngressNginxLimitBurstMultiplier field to given value.

### HasNetworkIngressNginxLimitBurstMultiplier

`func (o *HelmAdvancedSettings) HasNetworkIngressNginxLimitBurstMultiplier() bool`

HasNetworkIngressNginxLimitBurstMultiplier returns a boolean if a field has been set.

### SetNetworkIngressNginxLimitBurstMultiplierNil

`func (o *HelmAdvancedSettings) SetNetworkIngressNginxLimitBurstMultiplierNil(b bool)`

 SetNetworkIngressNginxLimitBurstMultiplierNil sets the value for NetworkIngressNginxLimitBurstMultiplier to be an explicit nil

### UnsetNetworkIngressNginxLimitBurstMultiplier
`func (o *HelmAdvancedSettings) UnsetNetworkIngressNginxLimitBurstMultiplier()`

UnsetNetworkIngressNginxLimitBurstMultiplier ensures that no value is present for NetworkIngressNginxLimitBurstMultiplier, not even an explicit nil
### GetNetworkIngressNginxLimitConnections

`func (o *HelmAdvancedSettings) GetNetworkIngressNginxLimitConnections() int32`

GetNetworkIngressNginxLimitConnections returns the NetworkIngressNginxLimitConnections field if non-nil, zero value otherwise.

### GetNetworkIngressNginxLimitConnectionsOk

`func (o *HelmAdvancedSettings) GetNetworkIngressNginxLimitConnectionsOk() (*int32, bool)`

GetNetworkIngressNginxLimitConnectionsOk returns a tuple with the NetworkIngressNginxLimitConnections field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressNginxLimitConnections

`func (o *HelmAdvancedSettings) SetNetworkIngressNginxLimitConnections(v int32)`

SetNetworkIngressNginxLimitConnections sets NetworkIngressNginxLimitConnections field to given value.

### HasNetworkIngressNginxLimitConnections

`func (o *HelmAdvancedSettings) HasNetworkIngressNginxLimitConnections() bool`

HasNetworkIngressNginxLimitConnections returns a boolean if a field has been set.

### SetNetworkIngressNginxLimitConnectionsNil

`func (o *HelmAdvancedSettings) SetNetworkIngressNginxLimitConnectionsNil(b bool)`

 SetNetworkIngressNginxLimitConnectionsNil sets the value for NetworkIngressNginxLimitConnections to be an explicit nil

### UnsetNetworkIngressNginxLimitConnections
`func (o *HelmAdvancedSettings) UnsetNetworkIngressNginxLimitConnections()`

UnsetNetworkIngressNginxLimitConnections ensures that no value is present for NetworkIngressNginxLimitConnections, not even an explicit nil
### GetNetworkIngressNginxControllerServerSnippet

`func (o *HelmAdvancedSettings) GetNetworkIngressNginxControllerServerSnippet() string`

GetNetworkIngressNginxControllerServerSnippet returns the NetworkIngressNginxControllerServerSnippet field if non-nil, zero value otherwise.

### GetNetworkIngressNginxControllerServerSnippetOk

`func (o *HelmAdvancedSettings) GetNetworkIngressNginxControllerServerSnippetOk() (*string, bool)`

GetNetworkIngressNginxControllerServerSnippetOk returns a tuple with the NetworkIngressNginxControllerServerSnippet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressNginxControllerServerSnippet

`func (o *HelmAdvancedSettings) SetNetworkIngressNginxControllerServerSnippet(v string)`

SetNetworkIngressNginxControllerServerSnippet sets NetworkIngressNginxControllerServerSnippet field to given value.

### HasNetworkIngressNginxControllerServerSnippet

`func (o *HelmAdvancedSettings) HasNetworkIngressNginxControllerServerSnippet() bool`

HasNetworkIngressNginxControllerServerSnippet returns a boolean if a field has been set.

### SetNetworkIngressNginxControllerServerSnippetNil

`func (o *HelmAdvancedSettings) SetNetworkIngressNginxControllerServerSnippetNil(b bool)`

 SetNetworkIngressNginxControllerServerSnippetNil sets the value for NetworkIngressNginxControllerServerSnippet to be an explicit nil

### UnsetNetworkIngressNginxControllerServerSnippet
`func (o *HelmAdvancedSettings) UnsetNetworkIngressNginxControllerServerSnippet()`

UnsetNetworkIngressNginxControllerServerSnippet ensures that no value is present for NetworkIngressNginxControllerServerSnippet, not even an explicit nil
### GetNetworkIngressNginxControllerConfigurationSnippet

`func (o *HelmAdvancedSettings) GetNetworkIngressNginxControllerConfigurationSnippet() string`

GetNetworkIngressNginxControllerConfigurationSnippet returns the NetworkIngressNginxControllerConfigurationSnippet field if non-nil, zero value otherwise.

### GetNetworkIngressNginxControllerConfigurationSnippetOk

`func (o *HelmAdvancedSettings) GetNetworkIngressNginxControllerConfigurationSnippetOk() (*string, bool)`

GetNetworkIngressNginxControllerConfigurationSnippetOk returns a tuple with the NetworkIngressNginxControllerConfigurationSnippet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressNginxControllerConfigurationSnippet

`func (o *HelmAdvancedSettings) SetNetworkIngressNginxControllerConfigurationSnippet(v string)`

SetNetworkIngressNginxControllerConfigurationSnippet sets NetworkIngressNginxControllerConfigurationSnippet field to given value.

### HasNetworkIngressNginxControllerConfigurationSnippet

`func (o *HelmAdvancedSettings) HasNetworkIngressNginxControllerConfigurationSnippet() bool`

HasNetworkIngressNginxControllerConfigurationSnippet returns a boolean if a field has been set.

### SetNetworkIngressNginxControllerConfigurationSnippetNil

`func (o *HelmAdvancedSettings) SetNetworkIngressNginxControllerConfigurationSnippetNil(b bool)`

 SetNetworkIngressNginxControllerConfigurationSnippetNil sets the value for NetworkIngressNginxControllerConfigurationSnippet to be an explicit nil

### UnsetNetworkIngressNginxControllerConfigurationSnippet
`func (o *HelmAdvancedSettings) UnsetNetworkIngressNginxControllerConfigurationSnippet()`

UnsetNetworkIngressNginxControllerConfigurationSnippet ensures that no value is present for NetworkIngressNginxControllerConfigurationSnippet, not even an explicit nil
### GetNetworkIngressNginxCustomHttpErrors

`func (o *HelmAdvancedSettings) GetNetworkIngressNginxCustomHttpErrors() string`

GetNetworkIngressNginxCustomHttpErrors returns the NetworkIngressNginxCustomHttpErrors field if non-nil, zero value otherwise.

### GetNetworkIngressNginxCustomHttpErrorsOk

`func (o *HelmAdvancedSettings) GetNetworkIngressNginxCustomHttpErrorsOk() (*string, bool)`

GetNetworkIngressNginxCustomHttpErrorsOk returns a tuple with the NetworkIngressNginxCustomHttpErrors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkIngressNginxCustomHttpErrors

`func (o *HelmAdvancedSettings) SetNetworkIngressNginxCustomHttpErrors(v string)`

SetNetworkIngressNginxCustomHttpErrors sets NetworkIngressNginxCustomHttpErrors field to given value.

### HasNetworkIngressNginxCustomHttpErrors

`func (o *HelmAdvancedSettings) HasNetworkIngressNginxCustomHttpErrors() bool`

HasNetworkIngressNginxCustomHttpErrors returns a boolean if a field has been set.

### SetNetworkIngressNginxCustomHttpErrorsNil

`func (o *HelmAdvancedSettings) SetNetworkIngressNginxCustomHttpErrorsNil(b bool)`

 SetNetworkIngressNginxCustomHttpErrorsNil sets the value for NetworkIngressNginxCustomHttpErrors to be an explicit nil

### UnsetNetworkIngressNginxCustomHttpErrors
`func (o *HelmAdvancedSettings) UnsetNetworkIngressNginxCustomHttpErrors()`

UnsetNetworkIngressNginxCustomHttpErrors ensures that no value is present for NetworkIngressNginxCustomHttpErrors, not even an explicit nil
### GetNetworkGatewayApiEnableStickySession

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiEnableStickySession() bool`

GetNetworkGatewayApiEnableStickySession returns the NetworkGatewayApiEnableStickySession field if non-nil, zero value otherwise.

### GetNetworkGatewayApiEnableStickySessionOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiEnableStickySessionOk() (*bool, bool)`

GetNetworkGatewayApiEnableStickySessionOk returns a tuple with the NetworkGatewayApiEnableStickySession field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiEnableStickySession

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiEnableStickySession(v bool)`

SetNetworkGatewayApiEnableStickySession sets NetworkGatewayApiEnableStickySession field to given value.

### HasNetworkGatewayApiEnableStickySession

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiEnableStickySession() bool`

HasNetworkGatewayApiEnableStickySession returns a boolean if a field has been set.

### GetNetworkGatewayApiStickySessionType

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiStickySessionType() string`

GetNetworkGatewayApiStickySessionType returns the NetworkGatewayApiStickySessionType field if non-nil, zero value otherwise.

### GetNetworkGatewayApiStickySessionTypeOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiStickySessionTypeOk() (*string, bool)`

GetNetworkGatewayApiStickySessionTypeOk returns a tuple with the NetworkGatewayApiStickySessionType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiStickySessionType

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiStickySessionType(v string)`

SetNetworkGatewayApiStickySessionType sets NetworkGatewayApiStickySessionType field to given value.

### HasNetworkGatewayApiStickySessionType

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiStickySessionType() bool`

HasNetworkGatewayApiStickySessionType returns a boolean if a field has been set.

### GetNetworkGatewayApiForceSslRedirect

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiForceSslRedirect() bool`

GetNetworkGatewayApiForceSslRedirect returns the NetworkGatewayApiForceSslRedirect field if non-nil, zero value otherwise.

### GetNetworkGatewayApiForceSslRedirectOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiForceSslRedirectOk() (*bool, bool)`

GetNetworkGatewayApiForceSslRedirectOk returns a tuple with the NetworkGatewayApiForceSslRedirect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiForceSslRedirect

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiForceSslRedirect(v bool)`

SetNetworkGatewayApiForceSslRedirect sets NetworkGatewayApiForceSslRedirect field to given value.

### HasNetworkGatewayApiForceSslRedirect

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiForceSslRedirect() bool`

HasNetworkGatewayApiForceSslRedirect returns a boolean if a field has been set.

### GetNetworkGatewayApiEnableCors

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiEnableCors() bool`

GetNetworkGatewayApiEnableCors returns the NetworkGatewayApiEnableCors field if non-nil, zero value otherwise.

### GetNetworkGatewayApiEnableCorsOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiEnableCorsOk() (*bool, bool)`

GetNetworkGatewayApiEnableCorsOk returns a tuple with the NetworkGatewayApiEnableCors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiEnableCors

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiEnableCors(v bool)`

SetNetworkGatewayApiEnableCors sets NetworkGatewayApiEnableCors field to given value.

### HasNetworkGatewayApiEnableCors

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiEnableCors() bool`

HasNetworkGatewayApiEnableCors returns a boolean if a field has been set.

### GetNetworkGatewayApiCorsAllowOrigin

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiCorsAllowOrigin() string`

GetNetworkGatewayApiCorsAllowOrigin returns the NetworkGatewayApiCorsAllowOrigin field if non-nil, zero value otherwise.

### GetNetworkGatewayApiCorsAllowOriginOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiCorsAllowOriginOk() (*string, bool)`

GetNetworkGatewayApiCorsAllowOriginOk returns a tuple with the NetworkGatewayApiCorsAllowOrigin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiCorsAllowOrigin

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiCorsAllowOrigin(v string)`

SetNetworkGatewayApiCorsAllowOrigin sets NetworkGatewayApiCorsAllowOrigin field to given value.

### HasNetworkGatewayApiCorsAllowOrigin

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiCorsAllowOrigin() bool`

HasNetworkGatewayApiCorsAllowOrigin returns a boolean if a field has been set.

### GetNetworkGatewayApiCorsAllowMethods

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiCorsAllowMethods() string`

GetNetworkGatewayApiCorsAllowMethods returns the NetworkGatewayApiCorsAllowMethods field if non-nil, zero value otherwise.

### GetNetworkGatewayApiCorsAllowMethodsOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiCorsAllowMethodsOk() (*string, bool)`

GetNetworkGatewayApiCorsAllowMethodsOk returns a tuple with the NetworkGatewayApiCorsAllowMethods field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiCorsAllowMethods

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiCorsAllowMethods(v string)`

SetNetworkGatewayApiCorsAllowMethods sets NetworkGatewayApiCorsAllowMethods field to given value.

### HasNetworkGatewayApiCorsAllowMethods

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiCorsAllowMethods() bool`

HasNetworkGatewayApiCorsAllowMethods returns a boolean if a field has been set.

### GetNetworkGatewayApiCorsAllowHeaders

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiCorsAllowHeaders() string`

GetNetworkGatewayApiCorsAllowHeaders returns the NetworkGatewayApiCorsAllowHeaders field if non-nil, zero value otherwise.

### GetNetworkGatewayApiCorsAllowHeadersOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiCorsAllowHeadersOk() (*string, bool)`

GetNetworkGatewayApiCorsAllowHeadersOk returns a tuple with the NetworkGatewayApiCorsAllowHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiCorsAllowHeaders

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiCorsAllowHeaders(v string)`

SetNetworkGatewayApiCorsAllowHeaders sets NetworkGatewayApiCorsAllowHeaders field to given value.

### HasNetworkGatewayApiCorsAllowHeaders

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiCorsAllowHeaders() bool`

HasNetworkGatewayApiCorsAllowHeaders returns a boolean if a field has been set.

### GetNetworkGatewayApiWhitelistSourceRange

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiWhitelistSourceRange() string`

GetNetworkGatewayApiWhitelistSourceRange returns the NetworkGatewayApiWhitelistSourceRange field if non-nil, zero value otherwise.

### GetNetworkGatewayApiWhitelistSourceRangeOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiWhitelistSourceRangeOk() (*string, bool)`

GetNetworkGatewayApiWhitelistSourceRangeOk returns a tuple with the NetworkGatewayApiWhitelistSourceRange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiWhitelistSourceRange

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiWhitelistSourceRange(v string)`

SetNetworkGatewayApiWhitelistSourceRange sets NetworkGatewayApiWhitelistSourceRange field to given value.

### HasNetworkGatewayApiWhitelistSourceRange

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiWhitelistSourceRange() bool`

HasNetworkGatewayApiWhitelistSourceRange returns a boolean if a field has been set.

### GetNetworkGatewayApiDenylistSourceRange

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiDenylistSourceRange() string`

GetNetworkGatewayApiDenylistSourceRange returns the NetworkGatewayApiDenylistSourceRange field if non-nil, zero value otherwise.

### GetNetworkGatewayApiDenylistSourceRangeOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiDenylistSourceRangeOk() (*string, bool)`

GetNetworkGatewayApiDenylistSourceRangeOk returns a tuple with the NetworkGatewayApiDenylistSourceRange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiDenylistSourceRange

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiDenylistSourceRange(v string)`

SetNetworkGatewayApiDenylistSourceRange sets NetworkGatewayApiDenylistSourceRange field to given value.

### HasNetworkGatewayApiDenylistSourceRange

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiDenylistSourceRange() bool`

HasNetworkGatewayApiDenylistSourceRange returns a boolean if a field has been set.

### GetNetworkGatewayApiBasicAuthEnvVar

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiBasicAuthEnvVar() string`

GetNetworkGatewayApiBasicAuthEnvVar returns the NetworkGatewayApiBasicAuthEnvVar field if non-nil, zero value otherwise.

### GetNetworkGatewayApiBasicAuthEnvVarOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiBasicAuthEnvVarOk() (*string, bool)`

GetNetworkGatewayApiBasicAuthEnvVarOk returns a tuple with the NetworkGatewayApiBasicAuthEnvVar field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiBasicAuthEnvVar

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiBasicAuthEnvVar(v string)`

SetNetworkGatewayApiBasicAuthEnvVar sets NetworkGatewayApiBasicAuthEnvVar field to given value.

### HasNetworkGatewayApiBasicAuthEnvVar

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiBasicAuthEnvVar() bool`

HasNetworkGatewayApiBasicAuthEnvVar returns a boolean if a field has been set.

### GetNetworkGatewayApiRouteLimitRpm

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiRouteLimitRpm() int32`

GetNetworkGatewayApiRouteLimitRpm returns the NetworkGatewayApiRouteLimitRpm field if non-nil, zero value otherwise.

### GetNetworkGatewayApiRouteLimitRpmOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiRouteLimitRpmOk() (*int32, bool)`

GetNetworkGatewayApiRouteLimitRpmOk returns a tuple with the NetworkGatewayApiRouteLimitRpm field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiRouteLimitRpm

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiRouteLimitRpm(v int32)`

SetNetworkGatewayApiRouteLimitRpm sets NetworkGatewayApiRouteLimitRpm field to given value.

### HasNetworkGatewayApiRouteLimitRpm

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiRouteLimitRpm() bool`

HasNetworkGatewayApiRouteLimitRpm returns a boolean if a field has been set.

### SetNetworkGatewayApiRouteLimitRpmNil

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiRouteLimitRpmNil(b bool)`

 SetNetworkGatewayApiRouteLimitRpmNil sets the value for NetworkGatewayApiRouteLimitRpm to be an explicit nil

### UnsetNetworkGatewayApiRouteLimitRpm
`func (o *HelmAdvancedSettings) UnsetNetworkGatewayApiRouteLimitRpm()`

UnsetNetworkGatewayApiRouteLimitRpm ensures that no value is present for NetworkGatewayApiRouteLimitRpm, not even an explicit nil
### GetNetworkGatewayApiRouteLimitRps

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiRouteLimitRps() int32`

GetNetworkGatewayApiRouteLimitRps returns the NetworkGatewayApiRouteLimitRps field if non-nil, zero value otherwise.

### GetNetworkGatewayApiRouteLimitRpsOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiRouteLimitRpsOk() (*int32, bool)`

GetNetworkGatewayApiRouteLimitRpsOk returns a tuple with the NetworkGatewayApiRouteLimitRps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiRouteLimitRps

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiRouteLimitRps(v int32)`

SetNetworkGatewayApiRouteLimitRps sets NetworkGatewayApiRouteLimitRps field to given value.

### HasNetworkGatewayApiRouteLimitRps

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiRouteLimitRps() bool`

HasNetworkGatewayApiRouteLimitRps returns a boolean if a field has been set.

### SetNetworkGatewayApiRouteLimitRpsNil

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiRouteLimitRpsNil(b bool)`

 SetNetworkGatewayApiRouteLimitRpsNil sets the value for NetworkGatewayApiRouteLimitRps to be an explicit nil

### UnsetNetworkGatewayApiRouteLimitRps
`func (o *HelmAdvancedSettings) UnsetNetworkGatewayApiRouteLimitRps()`

UnsetNetworkGatewayApiRouteLimitRps ensures that no value is present for NetworkGatewayApiRouteLimitRps, not even an explicit nil
### GetNetworkGatewayApiRouteLimitSourceCidrs

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiRouteLimitSourceCidrs() string`

GetNetworkGatewayApiRouteLimitSourceCidrs returns the NetworkGatewayApiRouteLimitSourceCidrs field if non-nil, zero value otherwise.

### GetNetworkGatewayApiRouteLimitSourceCidrsOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiRouteLimitSourceCidrsOk() (*string, bool)`

GetNetworkGatewayApiRouteLimitSourceCidrsOk returns a tuple with the NetworkGatewayApiRouteLimitSourceCidrs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiRouteLimitSourceCidrs

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiRouteLimitSourceCidrs(v string)`

SetNetworkGatewayApiRouteLimitSourceCidrs sets NetworkGatewayApiRouteLimitSourceCidrs field to given value.

### HasNetworkGatewayApiRouteLimitSourceCidrs

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiRouteLimitSourceCidrs() bool`

HasNetworkGatewayApiRouteLimitSourceCidrs returns a boolean if a field has been set.

### GetNetworkGatewayApiRouteLimitHeaders

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiRouteLimitHeaders() string`

GetNetworkGatewayApiRouteLimitHeaders returns the NetworkGatewayApiRouteLimitHeaders field if non-nil, zero value otherwise.

### GetNetworkGatewayApiRouteLimitHeadersOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiRouteLimitHeadersOk() (*string, bool)`

GetNetworkGatewayApiRouteLimitHeadersOk returns a tuple with the NetworkGatewayApiRouteLimitHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiRouteLimitHeaders

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiRouteLimitHeaders(v string)`

SetNetworkGatewayApiRouteLimitHeaders sets NetworkGatewayApiRouteLimitHeaders field to given value.

### HasNetworkGatewayApiRouteLimitHeaders

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiRouteLimitHeaders() bool`

HasNetworkGatewayApiRouteLimitHeaders returns a boolean if a field has been set.

### GetNetworkGatewayApiAddHeaders

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiAddHeaders() map[string]string`

GetNetworkGatewayApiAddHeaders returns the NetworkGatewayApiAddHeaders field if non-nil, zero value otherwise.

### GetNetworkGatewayApiAddHeadersOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiAddHeadersOk() (*map[string]string, bool)`

GetNetworkGatewayApiAddHeadersOk returns a tuple with the NetworkGatewayApiAddHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiAddHeaders

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiAddHeaders(v map[string]string)`

SetNetworkGatewayApiAddHeaders sets NetworkGatewayApiAddHeaders field to given value.

### HasNetworkGatewayApiAddHeaders

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiAddHeaders() bool`

HasNetworkGatewayApiAddHeaders returns a boolean if a field has been set.

### GetNetworkGatewayApiProxySetHeaders

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiProxySetHeaders() map[string]string`

GetNetworkGatewayApiProxySetHeaders returns the NetworkGatewayApiProxySetHeaders field if non-nil, zero value otherwise.

### GetNetworkGatewayApiProxySetHeadersOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiProxySetHeadersOk() (*map[string]string, bool)`

GetNetworkGatewayApiProxySetHeadersOk returns a tuple with the NetworkGatewayApiProxySetHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiProxySetHeaders

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiProxySetHeaders(v map[string]string)`

SetNetworkGatewayApiProxySetHeaders sets NetworkGatewayApiProxySetHeaders field to given value.

### HasNetworkGatewayApiProxySetHeaders

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiProxySetHeaders() bool`

HasNetworkGatewayApiProxySetHeaders returns a boolean if a field has been set.

### GetNetworkGatewayApiCustomHttpErrors

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiCustomHttpErrors() string`

GetNetworkGatewayApiCustomHttpErrors returns the NetworkGatewayApiCustomHttpErrors field if non-nil, zero value otherwise.

### GetNetworkGatewayApiCustomHttpErrorsOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiCustomHttpErrorsOk() (*string, bool)`

GetNetworkGatewayApiCustomHttpErrorsOk returns a tuple with the NetworkGatewayApiCustomHttpErrors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiCustomHttpErrors

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiCustomHttpErrors(v string)`

SetNetworkGatewayApiCustomHttpErrors sets NetworkGatewayApiCustomHttpErrors field to given value.

### HasNetworkGatewayApiCustomHttpErrors

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiCustomHttpErrors() bool`

HasNetworkGatewayApiCustomHttpErrors returns a boolean if a field has been set.

### SetNetworkGatewayApiCustomHttpErrorsNil

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiCustomHttpErrorsNil(b bool)`

 SetNetworkGatewayApiCustomHttpErrorsNil sets the value for NetworkGatewayApiCustomHttpErrors to be an explicit nil

### UnsetNetworkGatewayApiCustomHttpErrors
`func (o *HelmAdvancedSettings) UnsetNetworkGatewayApiCustomHttpErrors()`

UnsetNetworkGatewayApiCustomHttpErrors ensures that no value is present for NetworkGatewayApiCustomHttpErrors, not even an explicit nil
### GetNetworkGatewayApiCircuitBreakerMaxConnections

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiCircuitBreakerMaxConnections() int32`

GetNetworkGatewayApiCircuitBreakerMaxConnections returns the NetworkGatewayApiCircuitBreakerMaxConnections field if non-nil, zero value otherwise.

### GetNetworkGatewayApiCircuitBreakerMaxConnectionsOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiCircuitBreakerMaxConnectionsOk() (*int32, bool)`

GetNetworkGatewayApiCircuitBreakerMaxConnectionsOk returns a tuple with the NetworkGatewayApiCircuitBreakerMaxConnections field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiCircuitBreakerMaxConnections

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiCircuitBreakerMaxConnections(v int32)`

SetNetworkGatewayApiCircuitBreakerMaxConnections sets NetworkGatewayApiCircuitBreakerMaxConnections field to given value.

### HasNetworkGatewayApiCircuitBreakerMaxConnections

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiCircuitBreakerMaxConnections() bool`

HasNetworkGatewayApiCircuitBreakerMaxConnections returns a boolean if a field has been set.

### SetNetworkGatewayApiCircuitBreakerMaxConnectionsNil

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiCircuitBreakerMaxConnectionsNil(b bool)`

 SetNetworkGatewayApiCircuitBreakerMaxConnectionsNil sets the value for NetworkGatewayApiCircuitBreakerMaxConnections to be an explicit nil

### UnsetNetworkGatewayApiCircuitBreakerMaxConnections
`func (o *HelmAdvancedSettings) UnsetNetworkGatewayApiCircuitBreakerMaxConnections()`

UnsetNetworkGatewayApiCircuitBreakerMaxConnections ensures that no value is present for NetworkGatewayApiCircuitBreakerMaxConnections, not even an explicit nil
### GetNetworkGatewayApiCircuitBreakerMaxPendingRequests

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiCircuitBreakerMaxPendingRequests() int32`

GetNetworkGatewayApiCircuitBreakerMaxPendingRequests returns the NetworkGatewayApiCircuitBreakerMaxPendingRequests field if non-nil, zero value otherwise.

### GetNetworkGatewayApiCircuitBreakerMaxPendingRequestsOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiCircuitBreakerMaxPendingRequestsOk() (*int32, bool)`

GetNetworkGatewayApiCircuitBreakerMaxPendingRequestsOk returns a tuple with the NetworkGatewayApiCircuitBreakerMaxPendingRequests field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiCircuitBreakerMaxPendingRequests

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiCircuitBreakerMaxPendingRequests(v int32)`

SetNetworkGatewayApiCircuitBreakerMaxPendingRequests sets NetworkGatewayApiCircuitBreakerMaxPendingRequests field to given value.

### HasNetworkGatewayApiCircuitBreakerMaxPendingRequests

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiCircuitBreakerMaxPendingRequests() bool`

HasNetworkGatewayApiCircuitBreakerMaxPendingRequests returns a boolean if a field has been set.

### SetNetworkGatewayApiCircuitBreakerMaxPendingRequestsNil

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiCircuitBreakerMaxPendingRequestsNil(b bool)`

 SetNetworkGatewayApiCircuitBreakerMaxPendingRequestsNil sets the value for NetworkGatewayApiCircuitBreakerMaxPendingRequests to be an explicit nil

### UnsetNetworkGatewayApiCircuitBreakerMaxPendingRequests
`func (o *HelmAdvancedSettings) UnsetNetworkGatewayApiCircuitBreakerMaxPendingRequests()`

UnsetNetworkGatewayApiCircuitBreakerMaxPendingRequests ensures that no value is present for NetworkGatewayApiCircuitBreakerMaxPendingRequests, not even an explicit nil
### GetNetworkGatewayApiCircuitBreakerMaxParallelRequests

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiCircuitBreakerMaxParallelRequests() int32`

GetNetworkGatewayApiCircuitBreakerMaxParallelRequests returns the NetworkGatewayApiCircuitBreakerMaxParallelRequests field if non-nil, zero value otherwise.

### GetNetworkGatewayApiCircuitBreakerMaxParallelRequestsOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiCircuitBreakerMaxParallelRequestsOk() (*int32, bool)`

GetNetworkGatewayApiCircuitBreakerMaxParallelRequestsOk returns a tuple with the NetworkGatewayApiCircuitBreakerMaxParallelRequests field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiCircuitBreakerMaxParallelRequests

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiCircuitBreakerMaxParallelRequests(v int32)`

SetNetworkGatewayApiCircuitBreakerMaxParallelRequests sets NetworkGatewayApiCircuitBreakerMaxParallelRequests field to given value.

### HasNetworkGatewayApiCircuitBreakerMaxParallelRequests

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiCircuitBreakerMaxParallelRequests() bool`

HasNetworkGatewayApiCircuitBreakerMaxParallelRequests returns a boolean if a field has been set.

### SetNetworkGatewayApiCircuitBreakerMaxParallelRequestsNil

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiCircuitBreakerMaxParallelRequestsNil(b bool)`

 SetNetworkGatewayApiCircuitBreakerMaxParallelRequestsNil sets the value for NetworkGatewayApiCircuitBreakerMaxParallelRequests to be an explicit nil

### UnsetNetworkGatewayApiCircuitBreakerMaxParallelRequests
`func (o *HelmAdvancedSettings) UnsetNetworkGatewayApiCircuitBreakerMaxParallelRequests()`

UnsetNetworkGatewayApiCircuitBreakerMaxParallelRequests ensures that no value is present for NetworkGatewayApiCircuitBreakerMaxParallelRequests, not even an explicit nil
### GetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds() int32`

GetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds returns the NetworkGatewayApiTcpKeepaliveIdleTimeSeconds field if non-nil, zero value otherwise.

### GetNetworkGatewayApiTcpKeepaliveIdleTimeSecondsOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiTcpKeepaliveIdleTimeSecondsOk() (*int32, bool)`

GetNetworkGatewayApiTcpKeepaliveIdleTimeSecondsOk returns a tuple with the NetworkGatewayApiTcpKeepaliveIdleTimeSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds(v int32)`

SetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds sets NetworkGatewayApiTcpKeepaliveIdleTimeSeconds field to given value.

### HasNetworkGatewayApiTcpKeepaliveIdleTimeSeconds

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiTcpKeepaliveIdleTimeSeconds() bool`

HasNetworkGatewayApiTcpKeepaliveIdleTimeSeconds returns a boolean if a field has been set.

### SetNetworkGatewayApiTcpKeepaliveIdleTimeSecondsNil

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiTcpKeepaliveIdleTimeSecondsNil(b bool)`

 SetNetworkGatewayApiTcpKeepaliveIdleTimeSecondsNil sets the value for NetworkGatewayApiTcpKeepaliveIdleTimeSeconds to be an explicit nil

### UnsetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds
`func (o *HelmAdvancedSettings) UnsetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds()`

UnsetNetworkGatewayApiTcpKeepaliveIdleTimeSeconds ensures that no value is present for NetworkGatewayApiTcpKeepaliveIdleTimeSeconds, not even an explicit nil
### GetNetworkGatewayApiTcpKeepaliveIntervalSeconds

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiTcpKeepaliveIntervalSeconds() int32`

GetNetworkGatewayApiTcpKeepaliveIntervalSeconds returns the NetworkGatewayApiTcpKeepaliveIntervalSeconds field if non-nil, zero value otherwise.

### GetNetworkGatewayApiTcpKeepaliveIntervalSecondsOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiTcpKeepaliveIntervalSecondsOk() (*int32, bool)`

GetNetworkGatewayApiTcpKeepaliveIntervalSecondsOk returns a tuple with the NetworkGatewayApiTcpKeepaliveIntervalSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiTcpKeepaliveIntervalSeconds

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiTcpKeepaliveIntervalSeconds(v int32)`

SetNetworkGatewayApiTcpKeepaliveIntervalSeconds sets NetworkGatewayApiTcpKeepaliveIntervalSeconds field to given value.

### HasNetworkGatewayApiTcpKeepaliveIntervalSeconds

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiTcpKeepaliveIntervalSeconds() bool`

HasNetworkGatewayApiTcpKeepaliveIntervalSeconds returns a boolean if a field has been set.

### SetNetworkGatewayApiTcpKeepaliveIntervalSecondsNil

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiTcpKeepaliveIntervalSecondsNil(b bool)`

 SetNetworkGatewayApiTcpKeepaliveIntervalSecondsNil sets the value for NetworkGatewayApiTcpKeepaliveIntervalSeconds to be an explicit nil

### UnsetNetworkGatewayApiTcpKeepaliveIntervalSeconds
`func (o *HelmAdvancedSettings) UnsetNetworkGatewayApiTcpKeepaliveIntervalSeconds()`

UnsetNetworkGatewayApiTcpKeepaliveIntervalSeconds ensures that no value is present for NetworkGatewayApiTcpKeepaliveIntervalSeconds, not even an explicit nil
### GetNetworkGatewayApiHttpRequestTimeoutSeconds

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiHttpRequestTimeoutSeconds() int32`

GetNetworkGatewayApiHttpRequestTimeoutSeconds returns the NetworkGatewayApiHttpRequestTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkGatewayApiHttpRequestTimeoutSecondsOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiHttpRequestTimeoutSecondsOk() (*int32, bool)`

GetNetworkGatewayApiHttpRequestTimeoutSecondsOk returns a tuple with the NetworkGatewayApiHttpRequestTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiHttpRequestTimeoutSeconds

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiHttpRequestTimeoutSeconds(v int32)`

SetNetworkGatewayApiHttpRequestTimeoutSeconds sets NetworkGatewayApiHttpRequestTimeoutSeconds field to given value.

### HasNetworkGatewayApiHttpRequestTimeoutSeconds

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiHttpRequestTimeoutSeconds() bool`

HasNetworkGatewayApiHttpRequestTimeoutSeconds returns a boolean if a field has been set.

### SetNetworkGatewayApiHttpRequestTimeoutSecondsNil

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiHttpRequestTimeoutSecondsNil(b bool)`

 SetNetworkGatewayApiHttpRequestTimeoutSecondsNil sets the value for NetworkGatewayApiHttpRequestTimeoutSeconds to be an explicit nil

### UnsetNetworkGatewayApiHttpRequestTimeoutSeconds
`func (o *HelmAdvancedSettings) UnsetNetworkGatewayApiHttpRequestTimeoutSeconds()`

UnsetNetworkGatewayApiHttpRequestTimeoutSeconds ensures that no value is present for NetworkGatewayApiHttpRequestTimeoutSeconds, not even an explicit nil
### GetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds() int32`

GetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds returns the NetworkGatewayApiHttpConnectionIdleTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkGatewayApiHttpConnectionIdleTimeoutSecondsOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiHttpConnectionIdleTimeoutSecondsOk() (*int32, bool)`

GetNetworkGatewayApiHttpConnectionIdleTimeoutSecondsOk returns a tuple with the NetworkGatewayApiHttpConnectionIdleTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds(v int32)`

SetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds sets NetworkGatewayApiHttpConnectionIdleTimeoutSeconds field to given value.

### HasNetworkGatewayApiHttpConnectionIdleTimeoutSeconds

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiHttpConnectionIdleTimeoutSeconds() bool`

HasNetworkGatewayApiHttpConnectionIdleTimeoutSeconds returns a boolean if a field has been set.

### SetNetworkGatewayApiHttpConnectionIdleTimeoutSecondsNil

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiHttpConnectionIdleTimeoutSecondsNil(b bool)`

 SetNetworkGatewayApiHttpConnectionIdleTimeoutSecondsNil sets the value for NetworkGatewayApiHttpConnectionIdleTimeoutSeconds to be an explicit nil

### UnsetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds
`func (o *HelmAdvancedSettings) UnsetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds()`

UnsetNetworkGatewayApiHttpConnectionIdleTimeoutSeconds ensures that no value is present for NetworkGatewayApiHttpConnectionIdleTimeoutSeconds, not even an explicit nil
### GetNetworkGatewayApiHttpMaxStreamDurationSeconds

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiHttpMaxStreamDurationSeconds() int32`

GetNetworkGatewayApiHttpMaxStreamDurationSeconds returns the NetworkGatewayApiHttpMaxStreamDurationSeconds field if non-nil, zero value otherwise.

### GetNetworkGatewayApiHttpMaxStreamDurationSecondsOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiHttpMaxStreamDurationSecondsOk() (*int32, bool)`

GetNetworkGatewayApiHttpMaxStreamDurationSecondsOk returns a tuple with the NetworkGatewayApiHttpMaxStreamDurationSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiHttpMaxStreamDurationSeconds

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiHttpMaxStreamDurationSeconds(v int32)`

SetNetworkGatewayApiHttpMaxStreamDurationSeconds sets NetworkGatewayApiHttpMaxStreamDurationSeconds field to given value.

### HasNetworkGatewayApiHttpMaxStreamDurationSeconds

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiHttpMaxStreamDurationSeconds() bool`

HasNetworkGatewayApiHttpMaxStreamDurationSeconds returns a boolean if a field has been set.

### SetNetworkGatewayApiHttpMaxStreamDurationSecondsNil

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiHttpMaxStreamDurationSecondsNil(b bool)`

 SetNetworkGatewayApiHttpMaxStreamDurationSecondsNil sets the value for NetworkGatewayApiHttpMaxStreamDurationSeconds to be an explicit nil

### UnsetNetworkGatewayApiHttpMaxStreamDurationSeconds
`func (o *HelmAdvancedSettings) UnsetNetworkGatewayApiHttpMaxStreamDurationSeconds()`

UnsetNetworkGatewayApiHttpMaxStreamDurationSeconds ensures that no value is present for NetworkGatewayApiHttpMaxStreamDurationSeconds, not even an explicit nil
### GetNetworkGatewayApiRetryNumRetries

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiRetryNumRetries() int32`

GetNetworkGatewayApiRetryNumRetries returns the NetworkGatewayApiRetryNumRetries field if non-nil, zero value otherwise.

### GetNetworkGatewayApiRetryNumRetriesOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiRetryNumRetriesOk() (*int32, bool)`

GetNetworkGatewayApiRetryNumRetriesOk returns a tuple with the NetworkGatewayApiRetryNumRetries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiRetryNumRetries

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiRetryNumRetries(v int32)`

SetNetworkGatewayApiRetryNumRetries sets NetworkGatewayApiRetryNumRetries field to given value.

### HasNetworkGatewayApiRetryNumRetries

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiRetryNumRetries() bool`

HasNetworkGatewayApiRetryNumRetries returns a boolean if a field has been set.

### SetNetworkGatewayApiRetryNumRetriesNil

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiRetryNumRetriesNil(b bool)`

 SetNetworkGatewayApiRetryNumRetriesNil sets the value for NetworkGatewayApiRetryNumRetries to be an explicit nil

### UnsetNetworkGatewayApiRetryNumRetries
`func (o *HelmAdvancedSettings) UnsetNetworkGatewayApiRetryNumRetries()`

UnsetNetworkGatewayApiRetryNumRetries ensures that no value is present for NetworkGatewayApiRetryNumRetries, not even an explicit nil
### GetNetworkGatewayApiRetryRetryOn

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiRetryRetryOn() string`

GetNetworkGatewayApiRetryRetryOn returns the NetworkGatewayApiRetryRetryOn field if non-nil, zero value otherwise.

### GetNetworkGatewayApiRetryRetryOnOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiRetryRetryOnOk() (*string, bool)`

GetNetworkGatewayApiRetryRetryOnOk returns a tuple with the NetworkGatewayApiRetryRetryOn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiRetryRetryOn

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiRetryRetryOn(v string)`

SetNetworkGatewayApiRetryRetryOn sets NetworkGatewayApiRetryRetryOn field to given value.

### HasNetworkGatewayApiRetryRetryOn

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiRetryRetryOn() bool`

HasNetworkGatewayApiRetryRetryOn returns a boolean if a field has been set.

### SetNetworkGatewayApiRetryRetryOnNil

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiRetryRetryOnNil(b bool)`

 SetNetworkGatewayApiRetryRetryOnNil sets the value for NetworkGatewayApiRetryRetryOn to be an explicit nil

### UnsetNetworkGatewayApiRetryRetryOn
`func (o *HelmAdvancedSettings) UnsetNetworkGatewayApiRetryRetryOn()`

UnsetNetworkGatewayApiRetryRetryOn ensures that no value is present for NetworkGatewayApiRetryRetryOn, not even an explicit nil
### GetNetworkGatewayApiRetryHttpStatusCodes

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiRetryHttpStatusCodes() string`

GetNetworkGatewayApiRetryHttpStatusCodes returns the NetworkGatewayApiRetryHttpStatusCodes field if non-nil, zero value otherwise.

### GetNetworkGatewayApiRetryHttpStatusCodesOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiRetryHttpStatusCodesOk() (*string, bool)`

GetNetworkGatewayApiRetryHttpStatusCodesOk returns a tuple with the NetworkGatewayApiRetryHttpStatusCodes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiRetryHttpStatusCodes

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiRetryHttpStatusCodes(v string)`

SetNetworkGatewayApiRetryHttpStatusCodes sets NetworkGatewayApiRetryHttpStatusCodes field to given value.

### HasNetworkGatewayApiRetryHttpStatusCodes

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiRetryHttpStatusCodes() bool`

HasNetworkGatewayApiRetryHttpStatusCodes returns a boolean if a field has been set.

### SetNetworkGatewayApiRetryHttpStatusCodesNil

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiRetryHttpStatusCodesNil(b bool)`

 SetNetworkGatewayApiRetryHttpStatusCodesNil sets the value for NetworkGatewayApiRetryHttpStatusCodes to be an explicit nil

### UnsetNetworkGatewayApiRetryHttpStatusCodes
`func (o *HelmAdvancedSettings) UnsetNetworkGatewayApiRetryHttpStatusCodes()`

UnsetNetworkGatewayApiRetryHttpStatusCodes ensures that no value is present for NetworkGatewayApiRetryHttpStatusCodes, not even an explicit nil
### GetNetworkGatewayApiRetryPerTryTimeoutSeconds

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiRetryPerTryTimeoutSeconds() int32`

GetNetworkGatewayApiRetryPerTryTimeoutSeconds returns the NetworkGatewayApiRetryPerTryTimeoutSeconds field if non-nil, zero value otherwise.

### GetNetworkGatewayApiRetryPerTryTimeoutSecondsOk

`func (o *HelmAdvancedSettings) GetNetworkGatewayApiRetryPerTryTimeoutSecondsOk() (*int32, bool)`

GetNetworkGatewayApiRetryPerTryTimeoutSecondsOk returns a tuple with the NetworkGatewayApiRetryPerTryTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkGatewayApiRetryPerTryTimeoutSeconds

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiRetryPerTryTimeoutSeconds(v int32)`

SetNetworkGatewayApiRetryPerTryTimeoutSeconds sets NetworkGatewayApiRetryPerTryTimeoutSeconds field to given value.

### HasNetworkGatewayApiRetryPerTryTimeoutSeconds

`func (o *HelmAdvancedSettings) HasNetworkGatewayApiRetryPerTryTimeoutSeconds() bool`

HasNetworkGatewayApiRetryPerTryTimeoutSeconds returns a boolean if a field has been set.

### SetNetworkGatewayApiRetryPerTryTimeoutSecondsNil

`func (o *HelmAdvancedSettings) SetNetworkGatewayApiRetryPerTryTimeoutSecondsNil(b bool)`

 SetNetworkGatewayApiRetryPerTryTimeoutSecondsNil sets the value for NetworkGatewayApiRetryPerTryTimeoutSeconds to be an explicit nil

### UnsetNetworkGatewayApiRetryPerTryTimeoutSeconds
`func (o *HelmAdvancedSettings) UnsetNetworkGatewayApiRetryPerTryTimeoutSeconds()`

UnsetNetworkGatewayApiRetryPerTryTimeoutSeconds ensures that no value is present for NetworkGatewayApiRetryPerTryTimeoutSeconds, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


