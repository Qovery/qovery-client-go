# ClusterNodePool

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Name of the pool, the value to send as a service&#39;s &#x60;node_pool&#x60;. | 
**IsGpu** | **bool** | True for the &#x60;gpu&#x60; pool. Only a service that requests a GPU can use it, and such a service can use no other pool. | 

## Methods

### NewClusterNodePool

`func NewClusterNodePool(name string, isGpu bool, ) *ClusterNodePool`

NewClusterNodePool instantiates a new ClusterNodePool object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewClusterNodePoolWithDefaults

`func NewClusterNodePoolWithDefaults() *ClusterNodePool`

NewClusterNodePoolWithDefaults instantiates a new ClusterNodePool object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *ClusterNodePool) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ClusterNodePool) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ClusterNodePool) SetName(v string)`

SetName sets Name field to given value.


### GetIsGpu

`func (o *ClusterNodePool) GetIsGpu() bool`

GetIsGpu returns the IsGpu field if non-nil, zero value otherwise.

### GetIsGpuOk

`func (o *ClusterNodePool) GetIsGpuOk() (*bool, bool)`

GetIsGpuOk returns a tuple with the IsGpu field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsGpu

`func (o *ClusterNodePool) SetIsGpu(v bool)`

SetIsGpu sets IsGpu field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


