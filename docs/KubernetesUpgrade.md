# KubernetesUpgrade

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | Identifier of the upgrade, the same across all its runs. | [optional] 
**State** | Pointer to [**KubernetesUpgradeStateEnum**](KubernetesUpgradeStateEnum.md) |  | [optional] 
**SourceVersion** | Pointer to **string** | Kubernetes version every node ran when the upgrade started. | [optional] 
**TargetVersion** | Pointer to **string** | Kubernetes version the upgrade installs. A resume always goes to this version. | [optional] 
**StartedAt** | Pointer to **time.Time** | When the upgrade&#39;s first run started. | [optional] 
**FinishedAt** | Pointer to **NullableTime** | When the upgrade&#39;s last run ended. Null while a run is in progress. | [optional] 
**StopReason** | Pointer to [**NullableKubernetesUpgradeStopReasonEnum**](KubernetesUpgradeStopReasonEnum.md) | Why the upgrade stopped, or why Qovery no longer continues it by itself. Null otherwise. An upgrade finished outside Qovery and closed (see &#x60;can_resume&#x60;) keeps its last run&#39;s reason, which may be null. | [optional] 
**StopMessage** | Pointer to **NullableString** | A message for people, Qovery&#39;s own text: what stopped the upgrade and what to do. Never a pod or Job log, or an error text from RKE2. Null when &#x60;stop_reason&#x60; is null, except for an upgrade finished outside Qovery and closed (see &#x60;can_resume&#x60;). For such an upgrade, the message replaces the last run&#39;s: it says why Qovery closed the upgrade, whatever &#x60;stop_reason&#x60; is, and that the nodes Qovery cordoned stay cordoned until a person uncordons them. Qovery lifts no cordon when it closes an upgrade. | [optional] 
**StoppedNode** | Pointer to **NullableString** | Name of the node the last run stopped at. It stays cordoned when the run cordoned it or when it was already cordoned: Qovery uncordons only a node it cordoned itself. When a check refused to release it, or when the add-ons didn&#39;t settle after it came back, Qovery left it as it was. Null unless &#x60;state&#x60; is &#x60;STOPPED_AT_NODE&#x60;. | [optional] 
**PreUpgradeSnapshot** | Pointer to [**NullableClusterEtcdSnapshot**](ClusterEtcdSnapshot.md) |  | [optional] 
**Nodes** | Pointer to [**[]KubernetesUpgradeNode**](KubernetesUpgradeNode.md) | The cluster&#39;s nodes, in upgrade order, control plane nodes first, then workers. | [optional] 
**CanResume** | Pointer to **bool** | True when the upgrade can be resumed: it is stopped or paused, or Qovery lost contact with its run. &#x60;POST /cluster/{clusterId}/upgrade&#x60; then resumes it to its own &#x60;target_version&#x60;, when &#x60;available&#x60; is true. False once the upgrade is closed: it succeeded, it is &#x60;STOPPED_BEFORE_NODES&#x60; with every node still on &#x60;source_version&#x60; (&#x60;ENGINE_TOO_OLD&#x60; included), or it was finished outside Qovery. A &#x60;PAUSED&#x60;, &#x60;STOPPED_AT_NODE&#x60;, &#x60;STOPPED_BEFORE_NODES&#x60; or &#x60;DRIVER_LOST&#x60; upgrade was finished outside Qovery when the cluster&#39;s latest report of its nodes, received after the upgrade&#39;s last run ended (&#x60;reported_at&#x60; later than &#x60;finished_at&#x60;), shows every node on the minor version of &#x60;target_version&#x60; and at least one on another release of it: a person finished it by hand, for example on another patch. Qovery judges on that report, not on the upgrade&#39;s own &#x60;nodes&#x60;. When every node runs exactly &#x60;target_version&#x60;, the upgrade isn&#39;t closed: a resume does the final checks and cleanup. Once the upgrade is closed, &#x60;reason&#x60; and &#x60;next_version&#x60; follow the normal rules again: the same call starts a new upgrade, to the next minor version, unless &#x60;reason&#x60; says why not, such as &#x60;LATEST&#x60;. | [optional] 
**AutoContinues** | Pointer to **int32** | How many times Qovery resumed this upgrade by itself after a paused run, at most 10. Qovery doesn&#39;t continue an upgrade by itself after a stop, after it lost contact with a run, after a paused run that made no progress (&#x60;NO_PROGRESS&#x60;), or once the upgrade is closed (see &#x60;can_resume&#x60;). | [optional] 

## Methods

### NewKubernetesUpgrade

`func NewKubernetesUpgrade() *KubernetesUpgrade`

NewKubernetesUpgrade instantiates a new KubernetesUpgrade object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKubernetesUpgradeWithDefaults

`func NewKubernetesUpgradeWithDefaults() *KubernetesUpgrade`

NewKubernetesUpgradeWithDefaults instantiates a new KubernetesUpgrade object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *KubernetesUpgrade) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *KubernetesUpgrade) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *KubernetesUpgrade) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *KubernetesUpgrade) HasId() bool`

HasId returns a boolean if a field has been set.

### GetState

`func (o *KubernetesUpgrade) GetState() KubernetesUpgradeStateEnum`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *KubernetesUpgrade) GetStateOk() (*KubernetesUpgradeStateEnum, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *KubernetesUpgrade) SetState(v KubernetesUpgradeStateEnum)`

SetState sets State field to given value.

### HasState

`func (o *KubernetesUpgrade) HasState() bool`

HasState returns a boolean if a field has been set.

### GetSourceVersion

`func (o *KubernetesUpgrade) GetSourceVersion() string`

GetSourceVersion returns the SourceVersion field if non-nil, zero value otherwise.

### GetSourceVersionOk

`func (o *KubernetesUpgrade) GetSourceVersionOk() (*string, bool)`

GetSourceVersionOk returns a tuple with the SourceVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceVersion

`func (o *KubernetesUpgrade) SetSourceVersion(v string)`

SetSourceVersion sets SourceVersion field to given value.

### HasSourceVersion

`func (o *KubernetesUpgrade) HasSourceVersion() bool`

HasSourceVersion returns a boolean if a field has been set.

### GetTargetVersion

`func (o *KubernetesUpgrade) GetTargetVersion() string`

GetTargetVersion returns the TargetVersion field if non-nil, zero value otherwise.

### GetTargetVersionOk

`func (o *KubernetesUpgrade) GetTargetVersionOk() (*string, bool)`

GetTargetVersionOk returns a tuple with the TargetVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetVersion

`func (o *KubernetesUpgrade) SetTargetVersion(v string)`

SetTargetVersion sets TargetVersion field to given value.

### HasTargetVersion

`func (o *KubernetesUpgrade) HasTargetVersion() bool`

HasTargetVersion returns a boolean if a field has been set.

### GetStartedAt

`func (o *KubernetesUpgrade) GetStartedAt() time.Time`

GetStartedAt returns the StartedAt field if non-nil, zero value otherwise.

### GetStartedAtOk

`func (o *KubernetesUpgrade) GetStartedAtOk() (*time.Time, bool)`

GetStartedAtOk returns a tuple with the StartedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAt

`func (o *KubernetesUpgrade) SetStartedAt(v time.Time)`

SetStartedAt sets StartedAt field to given value.

### HasStartedAt

`func (o *KubernetesUpgrade) HasStartedAt() bool`

HasStartedAt returns a boolean if a field has been set.

### GetFinishedAt

`func (o *KubernetesUpgrade) GetFinishedAt() time.Time`

GetFinishedAt returns the FinishedAt field if non-nil, zero value otherwise.

### GetFinishedAtOk

`func (o *KubernetesUpgrade) GetFinishedAtOk() (*time.Time, bool)`

GetFinishedAtOk returns a tuple with the FinishedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFinishedAt

`func (o *KubernetesUpgrade) SetFinishedAt(v time.Time)`

SetFinishedAt sets FinishedAt field to given value.

### HasFinishedAt

`func (o *KubernetesUpgrade) HasFinishedAt() bool`

HasFinishedAt returns a boolean if a field has been set.

### SetFinishedAtNil

`func (o *KubernetesUpgrade) SetFinishedAtNil(b bool)`

 SetFinishedAtNil sets the value for FinishedAt to be an explicit nil

### UnsetFinishedAt
`func (o *KubernetesUpgrade) UnsetFinishedAt()`

UnsetFinishedAt ensures that no value is present for FinishedAt, not even an explicit nil
### GetStopReason

`func (o *KubernetesUpgrade) GetStopReason() KubernetesUpgradeStopReasonEnum`

GetStopReason returns the StopReason field if non-nil, zero value otherwise.

### GetStopReasonOk

`func (o *KubernetesUpgrade) GetStopReasonOk() (*KubernetesUpgradeStopReasonEnum, bool)`

GetStopReasonOk returns a tuple with the StopReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStopReason

`func (o *KubernetesUpgrade) SetStopReason(v KubernetesUpgradeStopReasonEnum)`

SetStopReason sets StopReason field to given value.

### HasStopReason

`func (o *KubernetesUpgrade) HasStopReason() bool`

HasStopReason returns a boolean if a field has been set.

### SetStopReasonNil

`func (o *KubernetesUpgrade) SetStopReasonNil(b bool)`

 SetStopReasonNil sets the value for StopReason to be an explicit nil

### UnsetStopReason
`func (o *KubernetesUpgrade) UnsetStopReason()`

UnsetStopReason ensures that no value is present for StopReason, not even an explicit nil
### GetStopMessage

`func (o *KubernetesUpgrade) GetStopMessage() string`

GetStopMessage returns the StopMessage field if non-nil, zero value otherwise.

### GetStopMessageOk

`func (o *KubernetesUpgrade) GetStopMessageOk() (*string, bool)`

GetStopMessageOk returns a tuple with the StopMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStopMessage

`func (o *KubernetesUpgrade) SetStopMessage(v string)`

SetStopMessage sets StopMessage field to given value.

### HasStopMessage

`func (o *KubernetesUpgrade) HasStopMessage() bool`

HasStopMessage returns a boolean if a field has been set.

### SetStopMessageNil

`func (o *KubernetesUpgrade) SetStopMessageNil(b bool)`

 SetStopMessageNil sets the value for StopMessage to be an explicit nil

### UnsetStopMessage
`func (o *KubernetesUpgrade) UnsetStopMessage()`

UnsetStopMessage ensures that no value is present for StopMessage, not even an explicit nil
### GetStoppedNode

`func (o *KubernetesUpgrade) GetStoppedNode() string`

GetStoppedNode returns the StoppedNode field if non-nil, zero value otherwise.

### GetStoppedNodeOk

`func (o *KubernetesUpgrade) GetStoppedNodeOk() (*string, bool)`

GetStoppedNodeOk returns a tuple with the StoppedNode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStoppedNode

`func (o *KubernetesUpgrade) SetStoppedNode(v string)`

SetStoppedNode sets StoppedNode field to given value.

### HasStoppedNode

`func (o *KubernetesUpgrade) HasStoppedNode() bool`

HasStoppedNode returns a boolean if a field has been set.

### SetStoppedNodeNil

`func (o *KubernetesUpgrade) SetStoppedNodeNil(b bool)`

 SetStoppedNodeNil sets the value for StoppedNode to be an explicit nil

### UnsetStoppedNode
`func (o *KubernetesUpgrade) UnsetStoppedNode()`

UnsetStoppedNode ensures that no value is present for StoppedNode, not even an explicit nil
### GetPreUpgradeSnapshot

`func (o *KubernetesUpgrade) GetPreUpgradeSnapshot() ClusterEtcdSnapshot`

GetPreUpgradeSnapshot returns the PreUpgradeSnapshot field if non-nil, zero value otherwise.

### GetPreUpgradeSnapshotOk

`func (o *KubernetesUpgrade) GetPreUpgradeSnapshotOk() (*ClusterEtcdSnapshot, bool)`

GetPreUpgradeSnapshotOk returns a tuple with the PreUpgradeSnapshot field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreUpgradeSnapshot

`func (o *KubernetesUpgrade) SetPreUpgradeSnapshot(v ClusterEtcdSnapshot)`

SetPreUpgradeSnapshot sets PreUpgradeSnapshot field to given value.

### HasPreUpgradeSnapshot

`func (o *KubernetesUpgrade) HasPreUpgradeSnapshot() bool`

HasPreUpgradeSnapshot returns a boolean if a field has been set.

### SetPreUpgradeSnapshotNil

`func (o *KubernetesUpgrade) SetPreUpgradeSnapshotNil(b bool)`

 SetPreUpgradeSnapshotNil sets the value for PreUpgradeSnapshot to be an explicit nil

### UnsetPreUpgradeSnapshot
`func (o *KubernetesUpgrade) UnsetPreUpgradeSnapshot()`

UnsetPreUpgradeSnapshot ensures that no value is present for PreUpgradeSnapshot, not even an explicit nil
### GetNodes

`func (o *KubernetesUpgrade) GetNodes() []KubernetesUpgradeNode`

GetNodes returns the Nodes field if non-nil, zero value otherwise.

### GetNodesOk

`func (o *KubernetesUpgrade) GetNodesOk() (*[]KubernetesUpgradeNode, bool)`

GetNodesOk returns a tuple with the Nodes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNodes

`func (o *KubernetesUpgrade) SetNodes(v []KubernetesUpgradeNode)`

SetNodes sets Nodes field to given value.

### HasNodes

`func (o *KubernetesUpgrade) HasNodes() bool`

HasNodes returns a boolean if a field has been set.

### GetCanResume

`func (o *KubernetesUpgrade) GetCanResume() bool`

GetCanResume returns the CanResume field if non-nil, zero value otherwise.

### GetCanResumeOk

`func (o *KubernetesUpgrade) GetCanResumeOk() (*bool, bool)`

GetCanResumeOk returns a tuple with the CanResume field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCanResume

`func (o *KubernetesUpgrade) SetCanResume(v bool)`

SetCanResume sets CanResume field to given value.

### HasCanResume

`func (o *KubernetesUpgrade) HasCanResume() bool`

HasCanResume returns a boolean if a field has been set.

### GetAutoContinues

`func (o *KubernetesUpgrade) GetAutoContinues() int32`

GetAutoContinues returns the AutoContinues field if non-nil, zero value otherwise.

### GetAutoContinuesOk

`func (o *KubernetesUpgrade) GetAutoContinuesOk() (*int32, bool)`

GetAutoContinuesOk returns a tuple with the AutoContinues field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoContinues

`func (o *KubernetesUpgrade) SetAutoContinues(v int32)`

SetAutoContinues sets AutoContinues field to given value.

### HasAutoContinues

`func (o *KubernetesUpgrade) HasAutoContinues() bool`

HasAutoContinues returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


