# ClusterNodePoolTaint

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | **string** | A Kubernetes qualified name, outside the reserved domains of the pool&#39;s label keys, and not &#x60;nvidia.com/gpu&#x60; or under &#x60;node.kubernetes.io/&#x60; or &#x60;node.cloudprovider.kubernetes.io/&#x60;. | 
**Value** | Pointer to **string** | A Kubernetes label value: empty, or at most 63 characters, starting and ending with a letter or a digit, with only letters, digits, &#x60;-&#x60;, &#x60;_&#x60; and &#x60;.&#x60; in between. Absent means a taint with no value. | [optional] 
**Effect** | **string** | &#x60;NoSchedule&#x60;: only pods that tolerate the taint run on the pool&#39;s nodes. &#x60;PreferNoSchedule&#x60;: other pods go there only when no other node fits. | 

## Methods

### NewClusterNodePoolTaint

`func NewClusterNodePoolTaint(key string, effect string, ) *ClusterNodePoolTaint`

NewClusterNodePoolTaint instantiates a new ClusterNodePoolTaint object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewClusterNodePoolTaintWithDefaults

`func NewClusterNodePoolTaintWithDefaults() *ClusterNodePoolTaint`

NewClusterNodePoolTaintWithDefaults instantiates a new ClusterNodePoolTaint object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *ClusterNodePoolTaint) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *ClusterNodePoolTaint) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *ClusterNodePoolTaint) SetKey(v string)`

SetKey sets Key field to given value.


### GetValue

`func (o *ClusterNodePoolTaint) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *ClusterNodePoolTaint) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *ClusterNodePoolTaint) SetValue(v string)`

SetValue sets Value field to given value.

### HasValue

`func (o *ClusterNodePoolTaint) HasValue() bool`

HasValue returns a boolean if a field has been set.

### GetEffect

`func (o *ClusterNodePoolTaint) GetEffect() string`

GetEffect returns the Effect field if non-nil, zero value otherwise.

### GetEffectOk

`func (o *ClusterNodePoolTaint) GetEffectOk() (*string, bool)`

GetEffectOk returns a tuple with the Effect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEffect

`func (o *ClusterNodePoolTaint) SetEffect(v string)`

SetEffect sets Effect field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


