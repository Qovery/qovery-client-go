# OrganizationEventReadVariable

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **NullableString** | The variable&#39;s id. Null for a blueprint input, which has no id. | [optional] 
**Key** | Pointer to **string** | The variable&#39;s key. | [optional] 
**IsSecret** | Pointer to **bool** | True when the variable is a secret. | [optional] 
**Scope** | Pointer to [**APIVariableScopeEnum**](APIVariableScopeEnum.md) |  | [optional] 

## Methods

### NewOrganizationEventReadVariable

`func NewOrganizationEventReadVariable() *OrganizationEventReadVariable`

NewOrganizationEventReadVariable instantiates a new OrganizationEventReadVariable object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOrganizationEventReadVariableWithDefaults

`func NewOrganizationEventReadVariableWithDefaults() *OrganizationEventReadVariable`

NewOrganizationEventReadVariableWithDefaults instantiates a new OrganizationEventReadVariable object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *OrganizationEventReadVariable) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *OrganizationEventReadVariable) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *OrganizationEventReadVariable) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *OrganizationEventReadVariable) HasId() bool`

HasId returns a boolean if a field has been set.

### SetIdNil

`func (o *OrganizationEventReadVariable) SetIdNil(b bool)`

 SetIdNil sets the value for Id to be an explicit nil

### UnsetId
`func (o *OrganizationEventReadVariable) UnsetId()`

UnsetId ensures that no value is present for Id, not even an explicit nil
### GetKey

`func (o *OrganizationEventReadVariable) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *OrganizationEventReadVariable) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *OrganizationEventReadVariable) SetKey(v string)`

SetKey sets Key field to given value.

### HasKey

`func (o *OrganizationEventReadVariable) HasKey() bool`

HasKey returns a boolean if a field has been set.

### GetIsSecret

`func (o *OrganizationEventReadVariable) GetIsSecret() bool`

GetIsSecret returns the IsSecret field if non-nil, zero value otherwise.

### GetIsSecretOk

`func (o *OrganizationEventReadVariable) GetIsSecretOk() (*bool, bool)`

GetIsSecretOk returns a tuple with the IsSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsSecret

`func (o *OrganizationEventReadVariable) SetIsSecret(v bool)`

SetIsSecret sets IsSecret field to given value.

### HasIsSecret

`func (o *OrganizationEventReadVariable) HasIsSecret() bool`

HasIsSecret returns a boolean if a field has been set.

### GetScope

`func (o *OrganizationEventReadVariable) GetScope() APIVariableScopeEnum`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *OrganizationEventReadVariable) GetScopeOk() (*APIVariableScopeEnum, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *OrganizationEventReadVariable) SetScope(v APIVariableScopeEnum)`

SetScope sets Scope field to given value.

### HasScope

`func (o *OrganizationEventReadVariable) HasScope() bool`

HasScope returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


