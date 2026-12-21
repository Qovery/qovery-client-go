# EnvironmentEditRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** |  | [optional] 
**Mode** | Pointer to [**CreateEnvironmentModeEnum**](CreateEnvironmentModeEnum.md) |  | [optional] 
**Isolated** | Pointer to **bool** | When true, Qovery applies an ingress NetworkPolicy to the environment&#39;s namespace that blocks new connections from other environments. Its own services and Qovery&#39;s gateway and metrics still reach it. When absent, the current value is kept. A change takes effect at the next deploy or restart. Turning it on (&#x60;true&#x60; while the environment isn&#39;t isolated) answers 400 while the cluster&#39;s engine doesn&#39;t apply isolation yet, and on an environment with apps discovered by ArgoCD. Sending &#x60;true&#x60; again on an isolated environment is accepted, so a client can send its full state on every edit. On an environment with apps discovered by ArgoCD, the status never says &#x60;APPLIED&#x60;: see the reason &#x60;ARGOCD_DISCOVERED&#x60;.  | [optional] 
**IsolationOpenPorts** | Pointer to [**[]EnvironmentNetworkIsolationOpenPort**](EnvironmentNetworkIsolationOpenPort.md) | Ports of this environment&#39;s services that take new connections from outside the environment while it is isolated, at most 10. When absent, the current list is kept; &#x60;[]&#x60; clears it. Each entry opens one port of one service of this environment to every source that can reach that service&#39;s pods: other pods of the cluster and any address that can reach the pods. The other services of the environment don&#39;t get it. A service&#39;s public TCP and UDP ports are already open: list only the ports that must take connections from outside the environment without being public. For an agent that runs on the cluster, such as a monitoring or logging agent, add its namespace to the cluster&#39;s advanced setting &#x60;network.isolation.allowed_namespaces&#x60; instead. Used only while the environment is isolated. A change takes effect at the next deploy or restart. Answers 400 on a port outside 1-65535, a protocol other than TCP or UDP, more than 10 entries, or a &#x60;service_id&#x60; that isn&#39;t a service of this environment. A repeated entry is kept once. A service whose public and listed ports reach more than 24 port and protocol pairs fails its isolated deploy.  | [optional] 

## Methods

### NewEnvironmentEditRequest

`func NewEnvironmentEditRequest() *EnvironmentEditRequest`

NewEnvironmentEditRequest instantiates a new EnvironmentEditRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEnvironmentEditRequestWithDefaults

`func NewEnvironmentEditRequestWithDefaults() *EnvironmentEditRequest`

NewEnvironmentEditRequestWithDefaults instantiates a new EnvironmentEditRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *EnvironmentEditRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *EnvironmentEditRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *EnvironmentEditRequest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *EnvironmentEditRequest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetMode

`func (o *EnvironmentEditRequest) GetMode() CreateEnvironmentModeEnum`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *EnvironmentEditRequest) GetModeOk() (*CreateEnvironmentModeEnum, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *EnvironmentEditRequest) SetMode(v CreateEnvironmentModeEnum)`

SetMode sets Mode field to given value.

### HasMode

`func (o *EnvironmentEditRequest) HasMode() bool`

HasMode returns a boolean if a field has been set.

### GetIsolated

`func (o *EnvironmentEditRequest) GetIsolated() bool`

GetIsolated returns the Isolated field if non-nil, zero value otherwise.

### GetIsolatedOk

`func (o *EnvironmentEditRequest) GetIsolatedOk() (*bool, bool)`

GetIsolatedOk returns a tuple with the Isolated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsolated

`func (o *EnvironmentEditRequest) SetIsolated(v bool)`

SetIsolated sets Isolated field to given value.

### HasIsolated

`func (o *EnvironmentEditRequest) HasIsolated() bool`

HasIsolated returns a boolean if a field has been set.

### GetIsolationOpenPorts

`func (o *EnvironmentEditRequest) GetIsolationOpenPorts() []EnvironmentNetworkIsolationOpenPort`

GetIsolationOpenPorts returns the IsolationOpenPorts field if non-nil, zero value otherwise.

### GetIsolationOpenPortsOk

`func (o *EnvironmentEditRequest) GetIsolationOpenPortsOk() (*[]EnvironmentNetworkIsolationOpenPort, bool)`

GetIsolationOpenPortsOk returns a tuple with the IsolationOpenPorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsolationOpenPorts

`func (o *EnvironmentEditRequest) SetIsolationOpenPorts(v []EnvironmentNetworkIsolationOpenPort)`

SetIsolationOpenPorts sets IsolationOpenPorts field to given value.

### HasIsolationOpenPorts

`func (o *EnvironmentEditRequest) HasIsolationOpenPorts() bool`

HasIsolationOpenPorts returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


