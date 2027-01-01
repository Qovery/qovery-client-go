# OrganizationEventReadCredential

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Kind** | Pointer to [**OrganizationEventReadCredentialKind**](OrganizationEventReadCredentialKind.md) |  | [optional] 
**Id** | Pointer to **NullableString** | The token&#39;s id for a token, the person&#39;s sign-in subject for a person. Null when Qovery holds no id for the credential. | [optional] 
**Name** | Pointer to **string** | The token&#39;s or the person&#39;s name when the row was written. A later rename does not change it. | [optional] 

## Methods

### NewOrganizationEventReadCredential

`func NewOrganizationEventReadCredential() *OrganizationEventReadCredential`

NewOrganizationEventReadCredential instantiates a new OrganizationEventReadCredential object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOrganizationEventReadCredentialWithDefaults

`func NewOrganizationEventReadCredentialWithDefaults() *OrganizationEventReadCredential`

NewOrganizationEventReadCredentialWithDefaults instantiates a new OrganizationEventReadCredential object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKind

`func (o *OrganizationEventReadCredential) GetKind() OrganizationEventReadCredentialKind`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *OrganizationEventReadCredential) GetKindOk() (*OrganizationEventReadCredentialKind, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *OrganizationEventReadCredential) SetKind(v OrganizationEventReadCredentialKind)`

SetKind sets Kind field to given value.

### HasKind

`func (o *OrganizationEventReadCredential) HasKind() bool`

HasKind returns a boolean if a field has been set.

### GetId

`func (o *OrganizationEventReadCredential) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *OrganizationEventReadCredential) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *OrganizationEventReadCredential) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *OrganizationEventReadCredential) HasId() bool`

HasId returns a boolean if a field has been set.

### SetIdNil

`func (o *OrganizationEventReadCredential) SetIdNil(b bool)`

 SetIdNil sets the value for Id to be an explicit nil

### UnsetId
`func (o *OrganizationEventReadCredential) UnsetId()`

UnsetId ensures that no value is present for Id, not even an explicit nil
### GetName

`func (o *OrganizationEventReadCredential) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *OrganizationEventReadCredential) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *OrganizationEventReadCredential) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *OrganizationEventReadCredential) HasName() bool`

HasName returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


