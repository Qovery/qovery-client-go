# OrganizationAccessHistoryEntryCredential

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Kind** | [**AccessHistoryCredentialKind**](AccessHistoryCredentialKind.md) |  | 
**Id** | **string** | The member&#39;s id, as \&quot;List organization members\&quot; returns it, or the token&#39;s id. Empty for Qovery staff, and for a token Qovery could not identify. | 
**Name** | Pointer to **NullableString** | The member&#39;s or the token&#39;s name when the requests were recorded, as the organization&#39;s audit log shows it. A later rename doesn&#39;t change it. Null for Qovery staff, or when no name was recorded. | [optional] 
**Deleted** | Pointer to **NullableBool** | True when the token has been deleted since, false when it still exists. Null for members and Qovery staff, and for a token with an empty &#x60;id&#x60;. | [optional] 

## Methods

### NewOrganizationAccessHistoryEntryCredential

`func NewOrganizationAccessHistoryEntryCredential(kind AccessHistoryCredentialKind, id string, ) *OrganizationAccessHistoryEntryCredential`

NewOrganizationAccessHistoryEntryCredential instantiates a new OrganizationAccessHistoryEntryCredential object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOrganizationAccessHistoryEntryCredentialWithDefaults

`func NewOrganizationAccessHistoryEntryCredentialWithDefaults() *OrganizationAccessHistoryEntryCredential`

NewOrganizationAccessHistoryEntryCredentialWithDefaults instantiates a new OrganizationAccessHistoryEntryCredential object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKind

`func (o *OrganizationAccessHistoryEntryCredential) GetKind() AccessHistoryCredentialKind`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *OrganizationAccessHistoryEntryCredential) GetKindOk() (*AccessHistoryCredentialKind, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *OrganizationAccessHistoryEntryCredential) SetKind(v AccessHistoryCredentialKind)`

SetKind sets Kind field to given value.


### GetId

`func (o *OrganizationAccessHistoryEntryCredential) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *OrganizationAccessHistoryEntryCredential) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *OrganizationAccessHistoryEntryCredential) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *OrganizationAccessHistoryEntryCredential) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *OrganizationAccessHistoryEntryCredential) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *OrganizationAccessHistoryEntryCredential) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *OrganizationAccessHistoryEntryCredential) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *OrganizationAccessHistoryEntryCredential) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *OrganizationAccessHistoryEntryCredential) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetDeleted

`func (o *OrganizationAccessHistoryEntryCredential) GetDeleted() bool`

GetDeleted returns the Deleted field if non-nil, zero value otherwise.

### GetDeletedOk

`func (o *OrganizationAccessHistoryEntryCredential) GetDeletedOk() (*bool, bool)`

GetDeletedOk returns a tuple with the Deleted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeleted

`func (o *OrganizationAccessHistoryEntryCredential) SetDeleted(v bool)`

SetDeleted sets Deleted field to given value.

### HasDeleted

`func (o *OrganizationAccessHistoryEntryCredential) HasDeleted() bool`

HasDeleted returns a boolean if a field has been set.

### SetDeletedNil

`func (o *OrganizationAccessHistoryEntryCredential) SetDeletedNil(b bool)`

 SetDeletedNil sets the value for Deleted to be an explicit nil

### UnsetDeleted
`func (o *OrganizationAccessHistoryEntryCredential) UnsetDeleted()`

UnsetDeleted ensures that no value is present for Deleted, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


