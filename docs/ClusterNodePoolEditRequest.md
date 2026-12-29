# ClusterNodePoolEditRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | Pointer to **string** | Free text shown to the cluster&#39;s users. Absent means no description. | [optional] 
**Requirements** | [**[]KarpenterNodePoolRequirement**](KarpenterNodePoolRequirement.md) | Which instances the pool&#39;s nodes may use. Keys &#x60;InstanceFamily&#x60;, &#x60;InstanceSize&#x60; and &#x60;Arch&#x60; only. At least one instance type of the cluster&#39;s region must match, and none of the matching ones may have a GPU. | 
**Limits** | [**KarpenterNodePoolLimits**](KarpenterNodePoolLimits.md) | Total resources the pool&#39;s nodes may add up to. &#x60;enabled&#x60; must be true, with &#x60;max_cpu_in_vcpu&#x60; at least 6 and &#x60;max_memory_in_gibibytes&#x60; at least 6. | 
**Consolidation** | Pointer to [**KarpenterNodePoolConsolidation**](KarpenterNodePoolConsolidation.md) | Consolidation window of the pool, with the same rules as on the built-in node pools. | [optional] 
**ConsolidateAfter** | Pointer to **string** | Time to wait before consolidating empty or underutilized nodes (e.g., 1m, 10m, 1h). Maximum: 24h, the same rule as on the built-in node pools. | [optional] 
**SpotEnabled** | **bool** | Whether the pool runs on spot instances. Set per pool: it never follows the cluster&#39;s deprecated top-level &#x60;spot_enabled&#x60;. | 
**Labels** | Pointer to **map[string]string** | Kubernetes labels set on every node of the pool, at most 20. A service selects the pool by its name (&#x60;karpenter.sh/nodepool&#x60;) or by one of these labels. Keys are Kubernetes qualified names (an optional DNS prefix, then &#x60;/&#x60; and a name of at most 63 characters), outside the reserved domains &#x60;kubernetes.io&#x60;, &#x60;k8s.io&#x60;, &#x60;karpenter.sh&#x60;, &#x60;karpenter.k8s.aws&#x60; and &#x60;qovery.com&#x60; (and their subdomains) and the &#x60;nodepool/&#x60; prefix. Values are Kubernetes label values: empty, or at most 63 characters, starting and ending with a letter or a digit, with only letters, digits, &#x60;-&#x60;, &#x60;_&#x60; and &#x60;.&#x60; in between. | [optional] 
**Taints** | Pointer to [**[]ClusterNodePoolTaint**](ClusterNodePoolTaint.md) | Kubernetes taints set on every node of the pool, at most 10. | [optional] 
**DiskSizeInGib** | Pointer to **NullableInt32** | Disk size of each node of the pool, in GiB, from the cluster&#39;s minimum disk size up to 16384. &#x60;null&#x60; or absent means the cluster&#39;s disk size. | [optional] 

## Methods

### NewClusterNodePoolEditRequest

`func NewClusterNodePoolEditRequest(requirements []KarpenterNodePoolRequirement, limits KarpenterNodePoolLimits, spotEnabled bool, ) *ClusterNodePoolEditRequest`

NewClusterNodePoolEditRequest instantiates a new ClusterNodePoolEditRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewClusterNodePoolEditRequestWithDefaults

`func NewClusterNodePoolEditRequestWithDefaults() *ClusterNodePoolEditRequest`

NewClusterNodePoolEditRequestWithDefaults instantiates a new ClusterNodePoolEditRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDescription

`func (o *ClusterNodePoolEditRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ClusterNodePoolEditRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ClusterNodePoolEditRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *ClusterNodePoolEditRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetRequirements

`func (o *ClusterNodePoolEditRequest) GetRequirements() []KarpenterNodePoolRequirement`

GetRequirements returns the Requirements field if non-nil, zero value otherwise.

### GetRequirementsOk

`func (o *ClusterNodePoolEditRequest) GetRequirementsOk() (*[]KarpenterNodePoolRequirement, bool)`

GetRequirementsOk returns a tuple with the Requirements field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequirements

`func (o *ClusterNodePoolEditRequest) SetRequirements(v []KarpenterNodePoolRequirement)`

SetRequirements sets Requirements field to given value.


### GetLimits

`func (o *ClusterNodePoolEditRequest) GetLimits() KarpenterNodePoolLimits`

GetLimits returns the Limits field if non-nil, zero value otherwise.

### GetLimitsOk

`func (o *ClusterNodePoolEditRequest) GetLimitsOk() (*KarpenterNodePoolLimits, bool)`

GetLimitsOk returns a tuple with the Limits field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLimits

`func (o *ClusterNodePoolEditRequest) SetLimits(v KarpenterNodePoolLimits)`

SetLimits sets Limits field to given value.


### GetConsolidation

`func (o *ClusterNodePoolEditRequest) GetConsolidation() KarpenterNodePoolConsolidation`

GetConsolidation returns the Consolidation field if non-nil, zero value otherwise.

### GetConsolidationOk

`func (o *ClusterNodePoolEditRequest) GetConsolidationOk() (*KarpenterNodePoolConsolidation, bool)`

GetConsolidationOk returns a tuple with the Consolidation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConsolidation

`func (o *ClusterNodePoolEditRequest) SetConsolidation(v KarpenterNodePoolConsolidation)`

SetConsolidation sets Consolidation field to given value.

### HasConsolidation

`func (o *ClusterNodePoolEditRequest) HasConsolidation() bool`

HasConsolidation returns a boolean if a field has been set.

### GetConsolidateAfter

`func (o *ClusterNodePoolEditRequest) GetConsolidateAfter() string`

GetConsolidateAfter returns the ConsolidateAfter field if non-nil, zero value otherwise.

### GetConsolidateAfterOk

`func (o *ClusterNodePoolEditRequest) GetConsolidateAfterOk() (*string, bool)`

GetConsolidateAfterOk returns a tuple with the ConsolidateAfter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConsolidateAfter

`func (o *ClusterNodePoolEditRequest) SetConsolidateAfter(v string)`

SetConsolidateAfter sets ConsolidateAfter field to given value.

### HasConsolidateAfter

`func (o *ClusterNodePoolEditRequest) HasConsolidateAfter() bool`

HasConsolidateAfter returns a boolean if a field has been set.

### GetSpotEnabled

`func (o *ClusterNodePoolEditRequest) GetSpotEnabled() bool`

GetSpotEnabled returns the SpotEnabled field if non-nil, zero value otherwise.

### GetSpotEnabledOk

`func (o *ClusterNodePoolEditRequest) GetSpotEnabledOk() (*bool, bool)`

GetSpotEnabledOk returns a tuple with the SpotEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSpotEnabled

`func (o *ClusterNodePoolEditRequest) SetSpotEnabled(v bool)`

SetSpotEnabled sets SpotEnabled field to given value.


### GetLabels

`func (o *ClusterNodePoolEditRequest) GetLabels() map[string]string`

GetLabels returns the Labels field if non-nil, zero value otherwise.

### GetLabelsOk

`func (o *ClusterNodePoolEditRequest) GetLabelsOk() (*map[string]string, bool)`

GetLabelsOk returns a tuple with the Labels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabels

`func (o *ClusterNodePoolEditRequest) SetLabels(v map[string]string)`

SetLabels sets Labels field to given value.

### HasLabels

`func (o *ClusterNodePoolEditRequest) HasLabels() bool`

HasLabels returns a boolean if a field has been set.

### GetTaints

`func (o *ClusterNodePoolEditRequest) GetTaints() []ClusterNodePoolTaint`

GetTaints returns the Taints field if non-nil, zero value otherwise.

### GetTaintsOk

`func (o *ClusterNodePoolEditRequest) GetTaintsOk() (*[]ClusterNodePoolTaint, bool)`

GetTaintsOk returns a tuple with the Taints field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTaints

`func (o *ClusterNodePoolEditRequest) SetTaints(v []ClusterNodePoolTaint)`

SetTaints sets Taints field to given value.

### HasTaints

`func (o *ClusterNodePoolEditRequest) HasTaints() bool`

HasTaints returns a boolean if a field has been set.

### GetDiskSizeInGib

`func (o *ClusterNodePoolEditRequest) GetDiskSizeInGib() int32`

GetDiskSizeInGib returns the DiskSizeInGib field if non-nil, zero value otherwise.

### GetDiskSizeInGibOk

`func (o *ClusterNodePoolEditRequest) GetDiskSizeInGibOk() (*int32, bool)`

GetDiskSizeInGibOk returns a tuple with the DiskSizeInGib field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiskSizeInGib

`func (o *ClusterNodePoolEditRequest) SetDiskSizeInGib(v int32)`

SetDiskSizeInGib sets DiskSizeInGib field to given value.

### HasDiskSizeInGib

`func (o *ClusterNodePoolEditRequest) HasDiskSizeInGib() bool`

HasDiskSizeInGib returns a boolean if a field has been set.

### SetDiskSizeInGibNil

`func (o *ClusterNodePoolEditRequest) SetDiskSizeInGibNil(b bool)`

 SetDiskSizeInGibNil sets the value for DiskSizeInGib to be an explicit nil

### UnsetDiskSizeInGib
`func (o *ClusterNodePoolEditRequest) UnsetDiskSizeInGib()`

UnsetDiskSizeInGib ensures that no value is present for DiskSizeInGib, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


