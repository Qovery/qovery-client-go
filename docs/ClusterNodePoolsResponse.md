# ClusterNodePoolsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Results** | [**[]ClusterNodePool**](ClusterNodePool.md) |  | 

## Methods

### NewClusterNodePoolsResponse

`func NewClusterNodePoolsResponse(results []ClusterNodePool, ) *ClusterNodePoolsResponse`

NewClusterNodePoolsResponse instantiates a new ClusterNodePoolsResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewClusterNodePoolsResponseWithDefaults

`func NewClusterNodePoolsResponseWithDefaults() *ClusterNodePoolsResponse`

NewClusterNodePoolsResponseWithDefaults instantiates a new ClusterNodePoolsResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetResults

`func (o *ClusterNodePoolsResponse) GetResults() []ClusterNodePool`

GetResults returns the Results field if non-nil, zero value otherwise.

### GetResultsOk

`func (o *ClusterNodePoolsResponse) GetResultsOk() (*[]ClusterNodePool, bool)`

GetResultsOk returns a tuple with the Results field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResults

`func (o *ClusterNodePoolsResponse) SetResults(v []ClusterNodePool)`

SetResults sets Results field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


