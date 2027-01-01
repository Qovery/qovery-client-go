# OrganizationEventReadItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Kind** | Pointer to [**OrganizationEventReadItemKind**](OrganizationEventReadItemKind.md) |  | [optional] 
**Id** | Pointer to **NullableString** | The item&#39;s id. Null for an external secret, which Qovery holds no id for. | [optional] 
**Name** | Pointer to **string** | The item&#39;s name when the row was written. | [optional] 

## Methods

### NewOrganizationEventReadItem

`func NewOrganizationEventReadItem() *OrganizationEventReadItem`

NewOrganizationEventReadItem instantiates a new OrganizationEventReadItem object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOrganizationEventReadItemWithDefaults

`func NewOrganizationEventReadItemWithDefaults() *OrganizationEventReadItem`

NewOrganizationEventReadItemWithDefaults instantiates a new OrganizationEventReadItem object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKind

`func (o *OrganizationEventReadItem) GetKind() OrganizationEventReadItemKind`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *OrganizationEventReadItem) GetKindOk() (*OrganizationEventReadItemKind, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *OrganizationEventReadItem) SetKind(v OrganizationEventReadItemKind)`

SetKind sets Kind field to given value.

### HasKind

`func (o *OrganizationEventReadItem) HasKind() bool`

HasKind returns a boolean if a field has been set.

### GetId

`func (o *OrganizationEventReadItem) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *OrganizationEventReadItem) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *OrganizationEventReadItem) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *OrganizationEventReadItem) HasId() bool`

HasId returns a boolean if a field has been set.

### SetIdNil

`func (o *OrganizationEventReadItem) SetIdNil(b bool)`

 SetIdNil sets the value for Id to be an explicit nil

### UnsetId
`func (o *OrganizationEventReadItem) UnsetId()`

UnsetId ensures that no value is present for Id, not even an explicit nil
### GetName

`func (o *OrganizationEventReadItem) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *OrganizationEventReadItem) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *OrganizationEventReadItem) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *OrganizationEventReadItem) HasName() bool`

HasName returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


