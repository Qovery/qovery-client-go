# KubernetesUpgradeNode

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** | Kubernetes name of the node. | [optional] 
**Role** | Pointer to **string** | CONTROL_PLANE for a node that runs the control plane and etcd. Control plane nodes are upgraded first, one at a time, cordoned but not drained. WORKER for a node that runs neither. Workers are upgraded next, one at a time, drained first. | [optional] 
**VersionBefore** | Pointer to **NullableString** | Kubernetes version the node ran before the upgrade. Null when unknown. | [optional] 
**VersionNow** | Pointer to **NullableString** | Kubernetes version the node reported last. Null when unknown. | [optional] 
**State** | Pointer to [**KubernetesUpgradeNodeStateEnum**](KubernetesUpgradeNodeStateEnum.md) |  | [optional] 
**StartedAt** | Pointer to **NullableTime** | When Qovery started upgrading the node. Null while the node waits. | [optional] 
**FinishedAt** | Pointer to **NullableTime** | When the node&#39;s upgrade ended, back or stopped. Null until then. | [optional] 
**LastHeartbeatAt** | Pointer to **NullableTime** | Last time Qovery saw the node&#39;s heartbeat, its Lease in &#x60;kube-node-lease&#x60;, renewed during the upgrade. Null before Qovery checked it. | [optional] 

## Methods

### NewKubernetesUpgradeNode

`func NewKubernetesUpgradeNode() *KubernetesUpgradeNode`

NewKubernetesUpgradeNode instantiates a new KubernetesUpgradeNode object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKubernetesUpgradeNodeWithDefaults

`func NewKubernetesUpgradeNodeWithDefaults() *KubernetesUpgradeNode`

NewKubernetesUpgradeNodeWithDefaults instantiates a new KubernetesUpgradeNode object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *KubernetesUpgradeNode) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *KubernetesUpgradeNode) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *KubernetesUpgradeNode) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *KubernetesUpgradeNode) HasName() bool`

HasName returns a boolean if a field has been set.

### GetRole

`func (o *KubernetesUpgradeNode) GetRole() string`

GetRole returns the Role field if non-nil, zero value otherwise.

### GetRoleOk

`func (o *KubernetesUpgradeNode) GetRoleOk() (*string, bool)`

GetRoleOk returns a tuple with the Role field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRole

`func (o *KubernetesUpgradeNode) SetRole(v string)`

SetRole sets Role field to given value.

### HasRole

`func (o *KubernetesUpgradeNode) HasRole() bool`

HasRole returns a boolean if a field has been set.

### GetVersionBefore

`func (o *KubernetesUpgradeNode) GetVersionBefore() string`

GetVersionBefore returns the VersionBefore field if non-nil, zero value otherwise.

### GetVersionBeforeOk

`func (o *KubernetesUpgradeNode) GetVersionBeforeOk() (*string, bool)`

GetVersionBeforeOk returns a tuple with the VersionBefore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersionBefore

`func (o *KubernetesUpgradeNode) SetVersionBefore(v string)`

SetVersionBefore sets VersionBefore field to given value.

### HasVersionBefore

`func (o *KubernetesUpgradeNode) HasVersionBefore() bool`

HasVersionBefore returns a boolean if a field has been set.

### SetVersionBeforeNil

`func (o *KubernetesUpgradeNode) SetVersionBeforeNil(b bool)`

 SetVersionBeforeNil sets the value for VersionBefore to be an explicit nil

### UnsetVersionBefore
`func (o *KubernetesUpgradeNode) UnsetVersionBefore()`

UnsetVersionBefore ensures that no value is present for VersionBefore, not even an explicit nil
### GetVersionNow

`func (o *KubernetesUpgradeNode) GetVersionNow() string`

GetVersionNow returns the VersionNow field if non-nil, zero value otherwise.

### GetVersionNowOk

`func (o *KubernetesUpgradeNode) GetVersionNowOk() (*string, bool)`

GetVersionNowOk returns a tuple with the VersionNow field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersionNow

`func (o *KubernetesUpgradeNode) SetVersionNow(v string)`

SetVersionNow sets VersionNow field to given value.

### HasVersionNow

`func (o *KubernetesUpgradeNode) HasVersionNow() bool`

HasVersionNow returns a boolean if a field has been set.

### SetVersionNowNil

`func (o *KubernetesUpgradeNode) SetVersionNowNil(b bool)`

 SetVersionNowNil sets the value for VersionNow to be an explicit nil

### UnsetVersionNow
`func (o *KubernetesUpgradeNode) UnsetVersionNow()`

UnsetVersionNow ensures that no value is present for VersionNow, not even an explicit nil
### GetState

`func (o *KubernetesUpgradeNode) GetState() KubernetesUpgradeNodeStateEnum`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *KubernetesUpgradeNode) GetStateOk() (*KubernetesUpgradeNodeStateEnum, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *KubernetesUpgradeNode) SetState(v KubernetesUpgradeNodeStateEnum)`

SetState sets State field to given value.

### HasState

`func (o *KubernetesUpgradeNode) HasState() bool`

HasState returns a boolean if a field has been set.

### GetStartedAt

`func (o *KubernetesUpgradeNode) GetStartedAt() time.Time`

GetStartedAt returns the StartedAt field if non-nil, zero value otherwise.

### GetStartedAtOk

`func (o *KubernetesUpgradeNode) GetStartedAtOk() (*time.Time, bool)`

GetStartedAtOk returns a tuple with the StartedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAt

`func (o *KubernetesUpgradeNode) SetStartedAt(v time.Time)`

SetStartedAt sets StartedAt field to given value.

### HasStartedAt

`func (o *KubernetesUpgradeNode) HasStartedAt() bool`

HasStartedAt returns a boolean if a field has been set.

### SetStartedAtNil

`func (o *KubernetesUpgradeNode) SetStartedAtNil(b bool)`

 SetStartedAtNil sets the value for StartedAt to be an explicit nil

### UnsetStartedAt
`func (o *KubernetesUpgradeNode) UnsetStartedAt()`

UnsetStartedAt ensures that no value is present for StartedAt, not even an explicit nil
### GetFinishedAt

`func (o *KubernetesUpgradeNode) GetFinishedAt() time.Time`

GetFinishedAt returns the FinishedAt field if non-nil, zero value otherwise.

### GetFinishedAtOk

`func (o *KubernetesUpgradeNode) GetFinishedAtOk() (*time.Time, bool)`

GetFinishedAtOk returns a tuple with the FinishedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFinishedAt

`func (o *KubernetesUpgradeNode) SetFinishedAt(v time.Time)`

SetFinishedAt sets FinishedAt field to given value.

### HasFinishedAt

`func (o *KubernetesUpgradeNode) HasFinishedAt() bool`

HasFinishedAt returns a boolean if a field has been set.

### SetFinishedAtNil

`func (o *KubernetesUpgradeNode) SetFinishedAtNil(b bool)`

 SetFinishedAtNil sets the value for FinishedAt to be an explicit nil

### UnsetFinishedAt
`func (o *KubernetesUpgradeNode) UnsetFinishedAt()`

UnsetFinishedAt ensures that no value is present for FinishedAt, not even an explicit nil
### GetLastHeartbeatAt

`func (o *KubernetesUpgradeNode) GetLastHeartbeatAt() time.Time`

GetLastHeartbeatAt returns the LastHeartbeatAt field if non-nil, zero value otherwise.

### GetLastHeartbeatAtOk

`func (o *KubernetesUpgradeNode) GetLastHeartbeatAtOk() (*time.Time, bool)`

GetLastHeartbeatAtOk returns a tuple with the LastHeartbeatAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastHeartbeatAt

`func (o *KubernetesUpgradeNode) SetLastHeartbeatAt(v time.Time)`

SetLastHeartbeatAt sets LastHeartbeatAt field to given value.

### HasLastHeartbeatAt

`func (o *KubernetesUpgradeNode) HasLastHeartbeatAt() bool`

HasLastHeartbeatAt returns a boolean if a field has been set.

### SetLastHeartbeatAtNil

`func (o *KubernetesUpgradeNode) SetLastHeartbeatAtNil(b bool)`

 SetLastHeartbeatAtNil sets the value for LastHeartbeatAt to be an explicit nil

### UnsetLastHeartbeatAt
`func (o *KubernetesUpgradeNode) UnsetLastHeartbeatAt()`

UnsetLastHeartbeatAt ensures that no value is present for LastHeartbeatAt, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


