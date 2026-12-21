# BlueprintResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**CatalogUrl** | **string** | URL to the blueprint catalog entry | 
**Tag** | **string** |  | 
**EnvironmentId** | **string** |  | 
**Kind** | Pointer to **string** | The kind the blueprint&#39;s manifest declares. Absent on API servers older than stacks: read it as &#x60;ServiceBlueprint&#x60;. | [optional] 

## Methods

### NewBlueprintResponse

`func NewBlueprintResponse(id string, catalogUrl string, tag string, environmentId string, ) *BlueprintResponse`

NewBlueprintResponse instantiates a new BlueprintResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBlueprintResponseWithDefaults

`func NewBlueprintResponseWithDefaults() *BlueprintResponse`

NewBlueprintResponseWithDefaults instantiates a new BlueprintResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *BlueprintResponse) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BlueprintResponse) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BlueprintResponse) SetId(v string)`

SetId sets Id field to given value.


### GetCatalogUrl

`func (o *BlueprintResponse) GetCatalogUrl() string`

GetCatalogUrl returns the CatalogUrl field if non-nil, zero value otherwise.

### GetCatalogUrlOk

`func (o *BlueprintResponse) GetCatalogUrlOk() (*string, bool)`

GetCatalogUrlOk returns a tuple with the CatalogUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCatalogUrl

`func (o *BlueprintResponse) SetCatalogUrl(v string)`

SetCatalogUrl sets CatalogUrl field to given value.


### GetTag

`func (o *BlueprintResponse) GetTag() string`

GetTag returns the Tag field if non-nil, zero value otherwise.

### GetTagOk

`func (o *BlueprintResponse) GetTagOk() (*string, bool)`

GetTagOk returns a tuple with the Tag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTag

`func (o *BlueprintResponse) SetTag(v string)`

SetTag sets Tag field to given value.


### GetEnvironmentId

`func (o *BlueprintResponse) GetEnvironmentId() string`

GetEnvironmentId returns the EnvironmentId field if non-nil, zero value otherwise.

### GetEnvironmentIdOk

`func (o *BlueprintResponse) GetEnvironmentIdOk() (*string, bool)`

GetEnvironmentIdOk returns a tuple with the EnvironmentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironmentId

`func (o *BlueprintResponse) SetEnvironmentId(v string)`

SetEnvironmentId sets EnvironmentId field to given value.


### GetKind

`func (o *BlueprintResponse) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *BlueprintResponse) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *BlueprintResponse) SetKind(v string)`

SetKind sets Kind field to given value.

### HasKind

`func (o *BlueprintResponse) HasKind() bool`

HasKind returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


