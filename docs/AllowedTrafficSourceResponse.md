# AllowedTrafficSourceResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Kind** | [**AllowedTrafficSourceKind**](AllowedTrafficSourceKind.md) |  | 
**Id** | **string** | The environment&#39;s or the project&#39;s id. | 
**Name** | **NullableString** | The environment&#39;s or the project&#39;s name. Null when the caller can&#39;t view the source. | 
**Visible** | **bool** | Whether the caller can view the source. When false, &#x60;name&#x60;, &#x60;project_id&#x60;, &#x60;project_name&#x60;, &#x60;cluster_id&#x60;, &#x60;cluster_name&#x60; and &#x60;environment_count_on_cluster&#x60; are still sent, as &#x60;null&#x60;; &#x60;kind&#x60;, &#x60;id&#x60;, &#x60;state&#x60; and &#x60;reason&#x60; keep their meaning. | 
**ProjectId** | **NullableString** | For an environment source the caller can view, the id of its project. Null otherwise. | 
**ProjectName** | **NullableString** | For an environment source the caller can view, the name of its project. Null otherwise. | 
**ClusterId** | **NullableString** | For an environment source the caller can view, the id of its cluster, which differs from this environment&#39;s when &#x60;reason&#x60; is &#x60;NOT_ON_CLUSTER&#x60;. Null otherwise. | 
**ClusterName** | **NullableString** | For an environment source the caller can view, the name of its cluster. Null otherwise. | 
**EnvironmentCountOnCluster** | **NullableInt32** | For a project source the caller can view, the number of its environments on this environment&#39;s cluster now, preview environments and this environment excluded. Null otherwise. | 
**State** | [**EnvironmentNetworkIsolationStateEnum**](EnvironmentNetworkIsolationStateEnum.md) | Whether the entry is applied. The first rule that applies wins: 1. &#x60;NOT_APPLIED&#x60; with &#x60;NOT_ON_CLUSTER&#x60;: the source resolves to no namespace on this environment&#39;s cluster. 2. &#x60;NOT_APPLIED&#x60; with &#x60;ENVIRONMENT_STATUS&#x60;: the environment&#39;s status is &#x60;NOT_APPLIED&#x60; (isolation off, the cluster&#39;s off switch, a cluster kind that doesn&#39;t support isolation, apps discovered by ArgoCD). 3. &#x60;PENDING_REDEPLOY&#x60; with &#x60;CHANGED_SINCE_LAST_DEPLOY&#x60;, except while the sources are held back from the engine (the environment&#39;s reason is then &#x60;ENGINE_OUTDATED&#x60; or &#x60;ENGINE_VERSION_UNKNOWN&#x60;): every deploy or restart leaves them out, so rule 5 applies. 4. &#x60;APPLIED&#x60;, with a null &#x60;reason&#x60;: the environment&#39;s status is &#x60;APPLIED&#x60; (&#x60;BASE_POLICY_ONLY&#x60; included), so the last successful deploy or restart applied rules that hold this entry as it resolves now. 5. Otherwise the environment&#39;s state (&#x60;PENDING_REDEPLOY&#x60; or &#x60;UNKNOWN&#x60;), with &#x60;ENVIRONMENT_STATUS&#x60;.  The states under-report, never over-report: an entry says &#x60;APPLIED&#x60; only when the applied rules hold it.  | 
**Reason** | [**NullableAllowedTrafficSourceReasonEnum**](AllowedTrafficSourceReasonEnum.md) | Why the state is what it is. Null only with &#x60;APPLIED&#x60;. | 

## Methods

### NewAllowedTrafficSourceResponse

`func NewAllowedTrafficSourceResponse(kind AllowedTrafficSourceKind, id string, name NullableString, visible bool, projectId NullableString, projectName NullableString, clusterId NullableString, clusterName NullableString, environmentCountOnCluster NullableInt32, state EnvironmentNetworkIsolationStateEnum, reason NullableAllowedTrafficSourceReasonEnum, ) *AllowedTrafficSourceResponse`

NewAllowedTrafficSourceResponse instantiates a new AllowedTrafficSourceResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAllowedTrafficSourceResponseWithDefaults

`func NewAllowedTrafficSourceResponseWithDefaults() *AllowedTrafficSourceResponse`

NewAllowedTrafficSourceResponseWithDefaults instantiates a new AllowedTrafficSourceResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKind

`func (o *AllowedTrafficSourceResponse) GetKind() AllowedTrafficSourceKind`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *AllowedTrafficSourceResponse) GetKindOk() (*AllowedTrafficSourceKind, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *AllowedTrafficSourceResponse) SetKind(v AllowedTrafficSourceKind)`

SetKind sets Kind field to given value.


### GetId

`func (o *AllowedTrafficSourceResponse) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AllowedTrafficSourceResponse) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AllowedTrafficSourceResponse) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *AllowedTrafficSourceResponse) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AllowedTrafficSourceResponse) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AllowedTrafficSourceResponse) SetName(v string)`

SetName sets Name field to given value.


### SetNameNil

`func (o *AllowedTrafficSourceResponse) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *AllowedTrafficSourceResponse) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetVisible

`func (o *AllowedTrafficSourceResponse) GetVisible() bool`

GetVisible returns the Visible field if non-nil, zero value otherwise.

### GetVisibleOk

`func (o *AllowedTrafficSourceResponse) GetVisibleOk() (*bool, bool)`

GetVisibleOk returns a tuple with the Visible field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisible

`func (o *AllowedTrafficSourceResponse) SetVisible(v bool)`

SetVisible sets Visible field to given value.


### GetProjectId

`func (o *AllowedTrafficSourceResponse) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *AllowedTrafficSourceResponse) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *AllowedTrafficSourceResponse) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### SetProjectIdNil

`func (o *AllowedTrafficSourceResponse) SetProjectIdNil(b bool)`

 SetProjectIdNil sets the value for ProjectId to be an explicit nil

### UnsetProjectId
`func (o *AllowedTrafficSourceResponse) UnsetProjectId()`

UnsetProjectId ensures that no value is present for ProjectId, not even an explicit nil
### GetProjectName

`func (o *AllowedTrafficSourceResponse) GetProjectName() string`

GetProjectName returns the ProjectName field if non-nil, zero value otherwise.

### GetProjectNameOk

`func (o *AllowedTrafficSourceResponse) GetProjectNameOk() (*string, bool)`

GetProjectNameOk returns a tuple with the ProjectName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectName

`func (o *AllowedTrafficSourceResponse) SetProjectName(v string)`

SetProjectName sets ProjectName field to given value.


### SetProjectNameNil

`func (o *AllowedTrafficSourceResponse) SetProjectNameNil(b bool)`

 SetProjectNameNil sets the value for ProjectName to be an explicit nil

### UnsetProjectName
`func (o *AllowedTrafficSourceResponse) UnsetProjectName()`

UnsetProjectName ensures that no value is present for ProjectName, not even an explicit nil
### GetClusterId

`func (o *AllowedTrafficSourceResponse) GetClusterId() string`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *AllowedTrafficSourceResponse) GetClusterIdOk() (*string, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *AllowedTrafficSourceResponse) SetClusterId(v string)`

SetClusterId sets ClusterId field to given value.


### SetClusterIdNil

`func (o *AllowedTrafficSourceResponse) SetClusterIdNil(b bool)`

 SetClusterIdNil sets the value for ClusterId to be an explicit nil

### UnsetClusterId
`func (o *AllowedTrafficSourceResponse) UnsetClusterId()`

UnsetClusterId ensures that no value is present for ClusterId, not even an explicit nil
### GetClusterName

`func (o *AllowedTrafficSourceResponse) GetClusterName() string`

GetClusterName returns the ClusterName field if non-nil, zero value otherwise.

### GetClusterNameOk

`func (o *AllowedTrafficSourceResponse) GetClusterNameOk() (*string, bool)`

GetClusterNameOk returns a tuple with the ClusterName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterName

`func (o *AllowedTrafficSourceResponse) SetClusterName(v string)`

SetClusterName sets ClusterName field to given value.


### SetClusterNameNil

`func (o *AllowedTrafficSourceResponse) SetClusterNameNil(b bool)`

 SetClusterNameNil sets the value for ClusterName to be an explicit nil

### UnsetClusterName
`func (o *AllowedTrafficSourceResponse) UnsetClusterName()`

UnsetClusterName ensures that no value is present for ClusterName, not even an explicit nil
### GetEnvironmentCountOnCluster

`func (o *AllowedTrafficSourceResponse) GetEnvironmentCountOnCluster() int32`

GetEnvironmentCountOnCluster returns the EnvironmentCountOnCluster field if non-nil, zero value otherwise.

### GetEnvironmentCountOnClusterOk

`func (o *AllowedTrafficSourceResponse) GetEnvironmentCountOnClusterOk() (*int32, bool)`

GetEnvironmentCountOnClusterOk returns a tuple with the EnvironmentCountOnCluster field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironmentCountOnCluster

`func (o *AllowedTrafficSourceResponse) SetEnvironmentCountOnCluster(v int32)`

SetEnvironmentCountOnCluster sets EnvironmentCountOnCluster field to given value.


### SetEnvironmentCountOnClusterNil

`func (o *AllowedTrafficSourceResponse) SetEnvironmentCountOnClusterNil(b bool)`

 SetEnvironmentCountOnClusterNil sets the value for EnvironmentCountOnCluster to be an explicit nil

### UnsetEnvironmentCountOnCluster
`func (o *AllowedTrafficSourceResponse) UnsetEnvironmentCountOnCluster()`

UnsetEnvironmentCountOnCluster ensures that no value is present for EnvironmentCountOnCluster, not even an explicit nil
### GetState

`func (o *AllowedTrafficSourceResponse) GetState() EnvironmentNetworkIsolationStateEnum`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *AllowedTrafficSourceResponse) GetStateOk() (*EnvironmentNetworkIsolationStateEnum, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *AllowedTrafficSourceResponse) SetState(v EnvironmentNetworkIsolationStateEnum)`

SetState sets State field to given value.


### GetReason

`func (o *AllowedTrafficSourceResponse) GetReason() AllowedTrafficSourceReasonEnum`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *AllowedTrafficSourceResponse) GetReasonOk() (*AllowedTrafficSourceReasonEnum, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *AllowedTrafficSourceResponse) SetReason(v AllowedTrafficSourceReasonEnum)`

SetReason sets Reason field to given value.


### SetReasonNil

`func (o *AllowedTrafficSourceResponse) SetReasonNil(b bool)`

 SetReasonNil sets the value for Reason to be an explicit nil

### UnsetReason
`func (o *AllowedTrafficSourceResponse) UnsetReason()`

UnsetReason ensures that no value is present for Reason, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


