# AllowedTrafficSourceRemovedResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Kind** | [**AllowedTrafficSourceKind**](AllowedTrafficSourceKind.md) |  | 
**Id** | **string** | The environment&#39;s or the project&#39;s id. | 
**Name** | **NullableString** | The environment&#39;s or the project&#39;s name. Null when the caller can&#39;t view the source. | 
**Visible** | **bool** | Whether the caller can view the source. When false, &#x60;name&#x60; is still sent, as &#x60;null&#x60;. | 

## Methods

### NewAllowedTrafficSourceRemovedResponse

`func NewAllowedTrafficSourceRemovedResponse(kind AllowedTrafficSourceKind, id string, name NullableString, visible bool, ) *AllowedTrafficSourceRemovedResponse`

NewAllowedTrafficSourceRemovedResponse instantiates a new AllowedTrafficSourceRemovedResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAllowedTrafficSourceRemovedResponseWithDefaults

`func NewAllowedTrafficSourceRemovedResponseWithDefaults() *AllowedTrafficSourceRemovedResponse`

NewAllowedTrafficSourceRemovedResponseWithDefaults instantiates a new AllowedTrafficSourceRemovedResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKind

`func (o *AllowedTrafficSourceRemovedResponse) GetKind() AllowedTrafficSourceKind`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *AllowedTrafficSourceRemovedResponse) GetKindOk() (*AllowedTrafficSourceKind, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *AllowedTrafficSourceRemovedResponse) SetKind(v AllowedTrafficSourceKind)`

SetKind sets Kind field to given value.


### GetId

`func (o *AllowedTrafficSourceRemovedResponse) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AllowedTrafficSourceRemovedResponse) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AllowedTrafficSourceRemovedResponse) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *AllowedTrafficSourceRemovedResponse) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AllowedTrafficSourceRemovedResponse) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AllowedTrafficSourceRemovedResponse) SetName(v string)`

SetName sets Name field to given value.


### SetNameNil

`func (o *AllowedTrafficSourceRemovedResponse) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *AllowedTrafficSourceRemovedResponse) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetVisible

`func (o *AllowedTrafficSourceRemovedResponse) GetVisible() bool`

GetVisible returns the Visible field if non-nil, zero value otherwise.

### GetVisibleOk

`func (o *AllowedTrafficSourceRemovedResponse) GetVisibleOk() (*bool, bool)`

GetVisibleOk returns a tuple with the Visible field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisible

`func (o *AllowedTrafficSourceRemovedResponse) SetVisible(v bool)`

SetVisible sets Visible field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


