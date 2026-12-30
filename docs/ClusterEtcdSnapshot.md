# ClusterEtcdSnapshot

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** | RKE2&#39;s name for the snapshot. One Qovery took before an upgrade run starts with &#x60;qovery-&#x60; and a UUID Qovery draws for that run, then RKE2 appends the node name and a Unix time: &#x60;qovery-&lt;uuid&gt;-&lt;node&gt;-&lt;unix time&gt;&#x60;. One of RKE2&#39;s scheduled snapshots is named &#x60;etcd-snapshot-&lt;node&gt;-&lt;unix time&gt;&#x60; by default. | [optional] 
**TakenAt** | Pointer to **NullableTime** | When etcd took the snapshot. Null when RKE2 recorded no time. | [optional] 
**Storage** | Pointer to **string** | Where RKE2 stored the snapshot. S3 for the S3 bucket set with etcd-s3 in the cluster&#39;s RKE2 configuration, LOCAL for the disk of the control plane node that took it. | [optional] 
**Ready** | Pointer to **bool** | True when RKE2 marks the snapshot ready to restore. | [optional] 
**Failed** | Pointer to **bool** | True when RKE2 recorded an error for the snapshot. The error text is not exposed. | [optional] 

## Methods

### NewClusterEtcdSnapshot

`func NewClusterEtcdSnapshot() *ClusterEtcdSnapshot`

NewClusterEtcdSnapshot instantiates a new ClusterEtcdSnapshot object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewClusterEtcdSnapshotWithDefaults

`func NewClusterEtcdSnapshotWithDefaults() *ClusterEtcdSnapshot`

NewClusterEtcdSnapshotWithDefaults instantiates a new ClusterEtcdSnapshot object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *ClusterEtcdSnapshot) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ClusterEtcdSnapshot) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ClusterEtcdSnapshot) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *ClusterEtcdSnapshot) HasName() bool`

HasName returns a boolean if a field has been set.

### GetTakenAt

`func (o *ClusterEtcdSnapshot) GetTakenAt() time.Time`

GetTakenAt returns the TakenAt field if non-nil, zero value otherwise.

### GetTakenAtOk

`func (o *ClusterEtcdSnapshot) GetTakenAtOk() (*time.Time, bool)`

GetTakenAtOk returns a tuple with the TakenAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTakenAt

`func (o *ClusterEtcdSnapshot) SetTakenAt(v time.Time)`

SetTakenAt sets TakenAt field to given value.

### HasTakenAt

`func (o *ClusterEtcdSnapshot) HasTakenAt() bool`

HasTakenAt returns a boolean if a field has been set.

### SetTakenAtNil

`func (o *ClusterEtcdSnapshot) SetTakenAtNil(b bool)`

 SetTakenAtNil sets the value for TakenAt to be an explicit nil

### UnsetTakenAt
`func (o *ClusterEtcdSnapshot) UnsetTakenAt()`

UnsetTakenAt ensures that no value is present for TakenAt, not even an explicit nil
### GetStorage

`func (o *ClusterEtcdSnapshot) GetStorage() string`

GetStorage returns the Storage field if non-nil, zero value otherwise.

### GetStorageOk

`func (o *ClusterEtcdSnapshot) GetStorageOk() (*string, bool)`

GetStorageOk returns a tuple with the Storage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStorage

`func (o *ClusterEtcdSnapshot) SetStorage(v string)`

SetStorage sets Storage field to given value.

### HasStorage

`func (o *ClusterEtcdSnapshot) HasStorage() bool`

HasStorage returns a boolean if a field has been set.

### GetReady

`func (o *ClusterEtcdSnapshot) GetReady() bool`

GetReady returns the Ready field if non-nil, zero value otherwise.

### GetReadyOk

`func (o *ClusterEtcdSnapshot) GetReadyOk() (*bool, bool)`

GetReadyOk returns a tuple with the Ready field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReady

`func (o *ClusterEtcdSnapshot) SetReady(v bool)`

SetReady sets Ready field to given value.

### HasReady

`func (o *ClusterEtcdSnapshot) HasReady() bool`

HasReady returns a boolean if a field has been set.

### GetFailed

`func (o *ClusterEtcdSnapshot) GetFailed() bool`

GetFailed returns the Failed field if non-nil, zero value otherwise.

### GetFailedOk

`func (o *ClusterEtcdSnapshot) GetFailedOk() (*bool, bool)`

GetFailedOk returns a tuple with the Failed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailed

`func (o *ClusterEtcdSnapshot) SetFailed(v bool)`

SetFailed sets Failed field to given value.

### HasFailed

`func (o *ClusterEtcdSnapshot) HasFailed() bool`

HasFailed returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


