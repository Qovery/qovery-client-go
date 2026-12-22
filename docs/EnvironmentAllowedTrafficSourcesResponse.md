# EnvironmentAllowedTrafficSourcesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClusterId** | **string** | The id of this environment&#39;s cluster. | 
**ClusterName** | **string** | The name of this environment&#39;s cluster. | 
**Isolation** | [**EnvironmentNetworkIsolationStatusResponse**](EnvironmentNetworkIsolationStatusResponse.md) | This environment&#39;s network isolation status, as &#x60;getEnvironmentNetworkIsolationStatus&#x60; returns it. The list is used only while the environment is isolated. When an edit changes the sources the list resolves to and isolation is on, the status becomes &#x60;PENDING_REDEPLOY&#x60; with &#x60;SETTINGS_CHANGED&#x60; until the next deploy or restart, when the status precedence allows it: &#x60;CLUSTER_NOT_SUPPORTED&#x60;, &#x60;ARGOCD_DISCOVERED&#x60;, &#x60;KILL_SWITCH_ON&#x60;, &#x60;NEVER_DEPLOYED&#x60;, &#x60;LAST_DEPLOYMENT_FAILED&#x60;, then &#x60;ENGINE_OUTDATED&#x60; or &#x60;ENGINE_VERSION_UNKNOWN&#x60; while the sources are held back from the engine, still win, in that order. An edit that resolves to the same sources, such as adding a project with no eligible environment on the cluster, changes nothing. | 
**Sources** | [**[]AllowedTrafficSourceResponse**](AllowedTrafficSourceResponse.md) | This environment&#39;s own entries. Order is not significant. | 
**RemovedSinceLastDeploy** | [**[]AllowedTrafficSourceRemovedResponse**](AllowedTrafficSourceRemovedResponse.md) | Sources that the list, as it resolves now, no longer holds, and that a deploy or restart that carried this environment&#39;s rules sent: the last one that succeeded on an engine that applies them, or any later one. With no such success yet, all of them count. A failed deploy or restart can apply its rules before it fails, so a source any of them sent may still connect: it is listed until the next deploy or restart that carried this environment&#39;s rules without it and succeeded on an engine that applies them. Listed whenever an isolation policy may still be in place, &#x60;ARGOCD_DISCOVERED&#x60; included. Empty while the status is &#x60;NOT_APPLIED&#x60; with &#x60;ISOLATION_OFF&#x60;, &#x60;KILL_SWITCH_ON&#x60; or &#x60;CLUSTER_NOT_SUPPORTED&#x60;, where no policy is left. | 

## Methods

### NewEnvironmentAllowedTrafficSourcesResponse

`func NewEnvironmentAllowedTrafficSourcesResponse(clusterId string, clusterName string, isolation EnvironmentNetworkIsolationStatusResponse, sources []AllowedTrafficSourceResponse, removedSinceLastDeploy []AllowedTrafficSourceRemovedResponse, ) *EnvironmentAllowedTrafficSourcesResponse`

NewEnvironmentAllowedTrafficSourcesResponse instantiates a new EnvironmentAllowedTrafficSourcesResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEnvironmentAllowedTrafficSourcesResponseWithDefaults

`func NewEnvironmentAllowedTrafficSourcesResponseWithDefaults() *EnvironmentAllowedTrafficSourcesResponse`

NewEnvironmentAllowedTrafficSourcesResponseWithDefaults instantiates a new EnvironmentAllowedTrafficSourcesResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClusterId

`func (o *EnvironmentAllowedTrafficSourcesResponse) GetClusterId() string`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *EnvironmentAllowedTrafficSourcesResponse) GetClusterIdOk() (*string, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *EnvironmentAllowedTrafficSourcesResponse) SetClusterId(v string)`

SetClusterId sets ClusterId field to given value.


### GetClusterName

`func (o *EnvironmentAllowedTrafficSourcesResponse) GetClusterName() string`

GetClusterName returns the ClusterName field if non-nil, zero value otherwise.

### GetClusterNameOk

`func (o *EnvironmentAllowedTrafficSourcesResponse) GetClusterNameOk() (*string, bool)`

GetClusterNameOk returns a tuple with the ClusterName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterName

`func (o *EnvironmentAllowedTrafficSourcesResponse) SetClusterName(v string)`

SetClusterName sets ClusterName field to given value.


### GetIsolation

`func (o *EnvironmentAllowedTrafficSourcesResponse) GetIsolation() EnvironmentNetworkIsolationStatusResponse`

GetIsolation returns the Isolation field if non-nil, zero value otherwise.

### GetIsolationOk

`func (o *EnvironmentAllowedTrafficSourcesResponse) GetIsolationOk() (*EnvironmentNetworkIsolationStatusResponse, bool)`

GetIsolationOk returns a tuple with the Isolation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsolation

`func (o *EnvironmentAllowedTrafficSourcesResponse) SetIsolation(v EnvironmentNetworkIsolationStatusResponse)`

SetIsolation sets Isolation field to given value.


### GetSources

`func (o *EnvironmentAllowedTrafficSourcesResponse) GetSources() []AllowedTrafficSourceResponse`

GetSources returns the Sources field if non-nil, zero value otherwise.

### GetSourcesOk

`func (o *EnvironmentAllowedTrafficSourcesResponse) GetSourcesOk() (*[]AllowedTrafficSourceResponse, bool)`

GetSourcesOk returns a tuple with the Sources field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSources

`func (o *EnvironmentAllowedTrafficSourcesResponse) SetSources(v []AllowedTrafficSourceResponse)`

SetSources sets Sources field to given value.


### GetRemovedSinceLastDeploy

`func (o *EnvironmentAllowedTrafficSourcesResponse) GetRemovedSinceLastDeploy() []AllowedTrafficSourceRemovedResponse`

GetRemovedSinceLastDeploy returns the RemovedSinceLastDeploy field if non-nil, zero value otherwise.

### GetRemovedSinceLastDeployOk

`func (o *EnvironmentAllowedTrafficSourcesResponse) GetRemovedSinceLastDeployOk() (*[]AllowedTrafficSourceRemovedResponse, bool)`

GetRemovedSinceLastDeployOk returns a tuple with the RemovedSinceLastDeploy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemovedSinceLastDeploy

`func (o *EnvironmentAllowedTrafficSourcesResponse) SetRemovedSinceLastDeploy(v []AllowedTrafficSourceRemovedResponse)`

SetRemovedSinceLastDeploy sets RemovedSinceLastDeploy field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


