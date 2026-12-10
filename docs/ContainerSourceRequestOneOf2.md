# ContainerSourceRequestOneOf2

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Build** | [**BuildSource**](BuildSource.md) | The Build whose image the service runs, and the tag it follows. | 

## Methods

### NewContainerSourceRequestOneOf2

`func NewContainerSourceRequestOneOf2(build BuildSource, ) *ContainerSourceRequestOneOf2`

NewContainerSourceRequestOneOf2 instantiates a new ContainerSourceRequestOneOf2 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewContainerSourceRequestOneOf2WithDefaults

`func NewContainerSourceRequestOneOf2WithDefaults() *ContainerSourceRequestOneOf2`

NewContainerSourceRequestOneOf2WithDefaults instantiates a new ContainerSourceRequestOneOf2 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBuild

`func (o *ContainerSourceRequestOneOf2) GetBuild() BuildSource`

GetBuild returns the Build field if non-nil, zero value otherwise.

### GetBuildOk

`func (o *ContainerSourceRequestOneOf2) GetBuildOk() (*BuildSource, bool)`

GetBuildOk returns a tuple with the Build field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuild

`func (o *ContainerSourceRequestOneOf2) SetBuild(v BuildSource)`

SetBuild sets Build field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


