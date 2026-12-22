# AllowedTrafficSourceRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Kind** | [**AllowedTrafficSourceKind**](AllowedTrafficSourceKind.md) |  | 
**Id** | **string** | The environment&#39;s or the project&#39;s id. | 

## Methods

### NewAllowedTrafficSourceRequest

`func NewAllowedTrafficSourceRequest(kind AllowedTrafficSourceKind, id string, ) *AllowedTrafficSourceRequest`

NewAllowedTrafficSourceRequest instantiates a new AllowedTrafficSourceRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAllowedTrafficSourceRequestWithDefaults

`func NewAllowedTrafficSourceRequestWithDefaults() *AllowedTrafficSourceRequest`

NewAllowedTrafficSourceRequestWithDefaults instantiates a new AllowedTrafficSourceRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKind

`func (o *AllowedTrafficSourceRequest) GetKind() AllowedTrafficSourceKind`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *AllowedTrafficSourceRequest) GetKindOk() (*AllowedTrafficSourceKind, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *AllowedTrafficSourceRequest) SetKind(v AllowedTrafficSourceKind)`

SetKind sets Kind field to given value.


### GetId

`func (o *AllowedTrafficSourceRequest) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AllowedTrafficSourceRequest) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AllowedTrafficSourceRequest) SetId(v string)`

SetId sets Id field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


