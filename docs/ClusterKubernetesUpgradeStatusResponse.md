# ClusterKubernetesUpgradeStatusResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Distribution** | [**KubernetesDistributionEnum**](KubernetesDistributionEnum.md) |  | 
**ObservedVersion** | Pointer to **NullableString** | Kubernetes version the cluster&#39;s nodes report, the lowest one when they differ. Null until Qovery has a report of the cluster&#39;s nodes, or when &#x60;distribution&#x60; is &#x60;UNSUPPORTED&#x60;. | [optional] 
**ReportedAt** | Pointer to **NullableTime** | When Qovery last received the report of the cluster&#39;s nodes and etcd snapshots, refreshed about every 10 minutes. Null when it never did. | [optional] 
**LastSuccessfulS3Snapshot** | Pointer to [**NullableClusterEtcdSnapshot**](ClusterEtcdSnapshot.md) |  | [optional] 
**LastSnapshot** | Pointer to [**NullableClusterEtcdSnapshot**](ClusterEtcdSnapshot.md) |  | [optional] 
**Available** | **bool** | True when &#x60;POST /cluster/{clusterId}/upgrade&#x60; starts or resumes an upgrade of this cluster now, to &#x60;next_version&#x60;. | 
**Reason** | [**KubernetesUpgradeAvailabilityReasonEnum**](KubernetesUpgradeAvailabilityReasonEnum.md) |  | 
**ReasonMessage** | Pointer to **NullableString** | A message for people: what &#x60;reason&#x60; means for this cluster and what to do. May be null when &#x60;available&#x60; is true. | [optional] 
**NextVersion** | Pointer to **NullableString** | Full RKE2 version an upgrade goes to: the release Qovery offers for the next Kubernetes minor version or, when the call resumes &#x60;current_upgrade&#x60;, that upgrade&#39;s own &#x60;target_version&#x60;. Null when &#x60;available&#x60; is false. | [optional] 
**CurrentUpgrade** | Pointer to [**NullableKubernetesUpgrade**](KubernetesUpgrade.md) |  | [optional] 

## Methods

### NewClusterKubernetesUpgradeStatusResponse

`func NewClusterKubernetesUpgradeStatusResponse(distribution KubernetesDistributionEnum, available bool, reason KubernetesUpgradeAvailabilityReasonEnum, ) *ClusterKubernetesUpgradeStatusResponse`

NewClusterKubernetesUpgradeStatusResponse instantiates a new ClusterKubernetesUpgradeStatusResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewClusterKubernetesUpgradeStatusResponseWithDefaults

`func NewClusterKubernetesUpgradeStatusResponseWithDefaults() *ClusterKubernetesUpgradeStatusResponse`

NewClusterKubernetesUpgradeStatusResponseWithDefaults instantiates a new ClusterKubernetesUpgradeStatusResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDistribution

`func (o *ClusterKubernetesUpgradeStatusResponse) GetDistribution() KubernetesDistributionEnum`

GetDistribution returns the Distribution field if non-nil, zero value otherwise.

### GetDistributionOk

`func (o *ClusterKubernetesUpgradeStatusResponse) GetDistributionOk() (*KubernetesDistributionEnum, bool)`

GetDistributionOk returns a tuple with the Distribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDistribution

`func (o *ClusterKubernetesUpgradeStatusResponse) SetDistribution(v KubernetesDistributionEnum)`

SetDistribution sets Distribution field to given value.


### GetObservedVersion

`func (o *ClusterKubernetesUpgradeStatusResponse) GetObservedVersion() string`

GetObservedVersion returns the ObservedVersion field if non-nil, zero value otherwise.

### GetObservedVersionOk

`func (o *ClusterKubernetesUpgradeStatusResponse) GetObservedVersionOk() (*string, bool)`

GetObservedVersionOk returns a tuple with the ObservedVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObservedVersion

`func (o *ClusterKubernetesUpgradeStatusResponse) SetObservedVersion(v string)`

SetObservedVersion sets ObservedVersion field to given value.

### HasObservedVersion

`func (o *ClusterKubernetesUpgradeStatusResponse) HasObservedVersion() bool`

HasObservedVersion returns a boolean if a field has been set.

### SetObservedVersionNil

`func (o *ClusterKubernetesUpgradeStatusResponse) SetObservedVersionNil(b bool)`

 SetObservedVersionNil sets the value for ObservedVersion to be an explicit nil

### UnsetObservedVersion
`func (o *ClusterKubernetesUpgradeStatusResponse) UnsetObservedVersion()`

UnsetObservedVersion ensures that no value is present for ObservedVersion, not even an explicit nil
### GetReportedAt

`func (o *ClusterKubernetesUpgradeStatusResponse) GetReportedAt() time.Time`

GetReportedAt returns the ReportedAt field if non-nil, zero value otherwise.

### GetReportedAtOk

`func (o *ClusterKubernetesUpgradeStatusResponse) GetReportedAtOk() (*time.Time, bool)`

GetReportedAtOk returns a tuple with the ReportedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReportedAt

`func (o *ClusterKubernetesUpgradeStatusResponse) SetReportedAt(v time.Time)`

SetReportedAt sets ReportedAt field to given value.

### HasReportedAt

`func (o *ClusterKubernetesUpgradeStatusResponse) HasReportedAt() bool`

HasReportedAt returns a boolean if a field has been set.

### SetReportedAtNil

`func (o *ClusterKubernetesUpgradeStatusResponse) SetReportedAtNil(b bool)`

 SetReportedAtNil sets the value for ReportedAt to be an explicit nil

### UnsetReportedAt
`func (o *ClusterKubernetesUpgradeStatusResponse) UnsetReportedAt()`

UnsetReportedAt ensures that no value is present for ReportedAt, not even an explicit nil
### GetLastSuccessfulS3Snapshot

`func (o *ClusterKubernetesUpgradeStatusResponse) GetLastSuccessfulS3Snapshot() ClusterEtcdSnapshot`

GetLastSuccessfulS3Snapshot returns the LastSuccessfulS3Snapshot field if non-nil, zero value otherwise.

### GetLastSuccessfulS3SnapshotOk

`func (o *ClusterKubernetesUpgradeStatusResponse) GetLastSuccessfulS3SnapshotOk() (*ClusterEtcdSnapshot, bool)`

GetLastSuccessfulS3SnapshotOk returns a tuple with the LastSuccessfulS3Snapshot field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastSuccessfulS3Snapshot

`func (o *ClusterKubernetesUpgradeStatusResponse) SetLastSuccessfulS3Snapshot(v ClusterEtcdSnapshot)`

SetLastSuccessfulS3Snapshot sets LastSuccessfulS3Snapshot field to given value.

### HasLastSuccessfulS3Snapshot

`func (o *ClusterKubernetesUpgradeStatusResponse) HasLastSuccessfulS3Snapshot() bool`

HasLastSuccessfulS3Snapshot returns a boolean if a field has been set.

### SetLastSuccessfulS3SnapshotNil

`func (o *ClusterKubernetesUpgradeStatusResponse) SetLastSuccessfulS3SnapshotNil(b bool)`

 SetLastSuccessfulS3SnapshotNil sets the value for LastSuccessfulS3Snapshot to be an explicit nil

### UnsetLastSuccessfulS3Snapshot
`func (o *ClusterKubernetesUpgradeStatusResponse) UnsetLastSuccessfulS3Snapshot()`

UnsetLastSuccessfulS3Snapshot ensures that no value is present for LastSuccessfulS3Snapshot, not even an explicit nil
### GetLastSnapshot

`func (o *ClusterKubernetesUpgradeStatusResponse) GetLastSnapshot() ClusterEtcdSnapshot`

GetLastSnapshot returns the LastSnapshot field if non-nil, zero value otherwise.

### GetLastSnapshotOk

`func (o *ClusterKubernetesUpgradeStatusResponse) GetLastSnapshotOk() (*ClusterEtcdSnapshot, bool)`

GetLastSnapshotOk returns a tuple with the LastSnapshot field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastSnapshot

`func (o *ClusterKubernetesUpgradeStatusResponse) SetLastSnapshot(v ClusterEtcdSnapshot)`

SetLastSnapshot sets LastSnapshot field to given value.

### HasLastSnapshot

`func (o *ClusterKubernetesUpgradeStatusResponse) HasLastSnapshot() bool`

HasLastSnapshot returns a boolean if a field has been set.

### SetLastSnapshotNil

`func (o *ClusterKubernetesUpgradeStatusResponse) SetLastSnapshotNil(b bool)`

 SetLastSnapshotNil sets the value for LastSnapshot to be an explicit nil

### UnsetLastSnapshot
`func (o *ClusterKubernetesUpgradeStatusResponse) UnsetLastSnapshot()`

UnsetLastSnapshot ensures that no value is present for LastSnapshot, not even an explicit nil
### GetAvailable

`func (o *ClusterKubernetesUpgradeStatusResponse) GetAvailable() bool`

GetAvailable returns the Available field if non-nil, zero value otherwise.

### GetAvailableOk

`func (o *ClusterKubernetesUpgradeStatusResponse) GetAvailableOk() (*bool, bool)`

GetAvailableOk returns a tuple with the Available field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailable

`func (o *ClusterKubernetesUpgradeStatusResponse) SetAvailable(v bool)`

SetAvailable sets Available field to given value.


### GetReason

`func (o *ClusterKubernetesUpgradeStatusResponse) GetReason() KubernetesUpgradeAvailabilityReasonEnum`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *ClusterKubernetesUpgradeStatusResponse) GetReasonOk() (*KubernetesUpgradeAvailabilityReasonEnum, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *ClusterKubernetesUpgradeStatusResponse) SetReason(v KubernetesUpgradeAvailabilityReasonEnum)`

SetReason sets Reason field to given value.


### GetReasonMessage

`func (o *ClusterKubernetesUpgradeStatusResponse) GetReasonMessage() string`

GetReasonMessage returns the ReasonMessage field if non-nil, zero value otherwise.

### GetReasonMessageOk

`func (o *ClusterKubernetesUpgradeStatusResponse) GetReasonMessageOk() (*string, bool)`

GetReasonMessageOk returns a tuple with the ReasonMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReasonMessage

`func (o *ClusterKubernetesUpgradeStatusResponse) SetReasonMessage(v string)`

SetReasonMessage sets ReasonMessage field to given value.

### HasReasonMessage

`func (o *ClusterKubernetesUpgradeStatusResponse) HasReasonMessage() bool`

HasReasonMessage returns a boolean if a field has been set.

### SetReasonMessageNil

`func (o *ClusterKubernetesUpgradeStatusResponse) SetReasonMessageNil(b bool)`

 SetReasonMessageNil sets the value for ReasonMessage to be an explicit nil

### UnsetReasonMessage
`func (o *ClusterKubernetesUpgradeStatusResponse) UnsetReasonMessage()`

UnsetReasonMessage ensures that no value is present for ReasonMessage, not even an explicit nil
### GetNextVersion

`func (o *ClusterKubernetesUpgradeStatusResponse) GetNextVersion() string`

GetNextVersion returns the NextVersion field if non-nil, zero value otherwise.

### GetNextVersionOk

`func (o *ClusterKubernetesUpgradeStatusResponse) GetNextVersionOk() (*string, bool)`

GetNextVersionOk returns a tuple with the NextVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextVersion

`func (o *ClusterKubernetesUpgradeStatusResponse) SetNextVersion(v string)`

SetNextVersion sets NextVersion field to given value.

### HasNextVersion

`func (o *ClusterKubernetesUpgradeStatusResponse) HasNextVersion() bool`

HasNextVersion returns a boolean if a field has been set.

### SetNextVersionNil

`func (o *ClusterKubernetesUpgradeStatusResponse) SetNextVersionNil(b bool)`

 SetNextVersionNil sets the value for NextVersion to be an explicit nil

### UnsetNextVersion
`func (o *ClusterKubernetesUpgradeStatusResponse) UnsetNextVersion()`

UnsetNextVersion ensures that no value is present for NextVersion, not even an explicit nil
### GetCurrentUpgrade

`func (o *ClusterKubernetesUpgradeStatusResponse) GetCurrentUpgrade() KubernetesUpgrade`

GetCurrentUpgrade returns the CurrentUpgrade field if non-nil, zero value otherwise.

### GetCurrentUpgradeOk

`func (o *ClusterKubernetesUpgradeStatusResponse) GetCurrentUpgradeOk() (*KubernetesUpgrade, bool)`

GetCurrentUpgradeOk returns a tuple with the CurrentUpgrade field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentUpgrade

`func (o *ClusterKubernetesUpgradeStatusResponse) SetCurrentUpgrade(v KubernetesUpgrade)`

SetCurrentUpgrade sets CurrentUpgrade field to given value.

### HasCurrentUpgrade

`func (o *ClusterKubernetesUpgradeStatusResponse) HasCurrentUpgrade() bool`

HasCurrentUpgrade returns a boolean if a field has been set.

### SetCurrentUpgradeNil

`func (o *ClusterKubernetesUpgradeStatusResponse) SetCurrentUpgradeNil(b bool)`

 SetCurrentUpgradeNil sets the value for CurrentUpgrade to be an explicit nil

### UnsetCurrentUpgrade
`func (o *ClusterKubernetesUpgradeStatusResponse) UnsetCurrentUpgrade()`

UnsetCurrentUpgrade ensures that no value is present for CurrentUpgrade, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


