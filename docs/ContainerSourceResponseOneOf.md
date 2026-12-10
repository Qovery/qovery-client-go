# ContainerSourceResponseOneOf

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Image** | [**ContainerSource**](ContainerSource.md) |  | 
**Build** | Pointer to [**BuildSource**](BuildSource.md) | The Build and the tag the service follows, when its source is a Build. Absent otherwise. | [optional] 

## Methods

### NewContainerSourceResponseOneOf

`func NewContainerSourceResponseOneOf(image ContainerSource, ) *ContainerSourceResponseOneOf`

NewContainerSourceResponseOneOf instantiates a new ContainerSourceResponseOneOf object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewContainerSourceResponseOneOfWithDefaults

`func NewContainerSourceResponseOneOfWithDefaults() *ContainerSourceResponseOneOf`

NewContainerSourceResponseOneOfWithDefaults instantiates a new ContainerSourceResponseOneOf object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetImage

`func (o *ContainerSourceResponseOneOf) GetImage() ContainerSource`

GetImage returns the Image field if non-nil, zero value otherwise.

### GetImageOk

`func (o *ContainerSourceResponseOneOf) GetImageOk() (*ContainerSource, bool)`

GetImageOk returns a tuple with the Image field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImage

`func (o *ContainerSourceResponseOneOf) SetImage(v ContainerSource)`

SetImage sets Image field to given value.


### GetBuild

`func (o *ContainerSourceResponseOneOf) GetBuild() BuildSource`

GetBuild returns the Build field if non-nil, zero value otherwise.

### GetBuildOk

`func (o *ContainerSourceResponseOneOf) GetBuildOk() (*BuildSource, bool)`

GetBuildOk returns a tuple with the Build field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuild

`func (o *ContainerSourceResponseOneOf) SetBuild(v BuildSource)`

SetBuild sets Build field to given value.

### HasBuild

`func (o *ContainerSourceResponseOneOf) HasBuild() bool`

HasBuild returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


