# OrganizationAnomalyResponseCredential

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Kind** | [**OrganizationAnomalyCredentialKind**](OrganizationAnomalyCredentialKind.md) |  | 
**Id** | **string** | Id of the token. The &#x60;credentialId&#x60; filter of &#x60;listOrganizationAnomalies&#x60; matches it. | 
**Name** | **string** | The token&#39;s name when the anomaly was recorded. It is kept after the token is deleted. | 
**Revocable** | **bool** | &#x60;true&#x60; only when the token still exists and the organization can revoke it with &#x60;deleteOrganizationApiToken&#x60; or &#x60;deleteOrganizationPolicyApiToken&#x60;. &#x60;false&#x60; once the token is deleted. | 

## Methods

### NewOrganizationAnomalyResponseCredential

`func NewOrganizationAnomalyResponseCredential(kind OrganizationAnomalyCredentialKind, id string, name string, revocable bool, ) *OrganizationAnomalyResponseCredential`

NewOrganizationAnomalyResponseCredential instantiates a new OrganizationAnomalyResponseCredential object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOrganizationAnomalyResponseCredentialWithDefaults

`func NewOrganizationAnomalyResponseCredentialWithDefaults() *OrganizationAnomalyResponseCredential`

NewOrganizationAnomalyResponseCredentialWithDefaults instantiates a new OrganizationAnomalyResponseCredential object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKind

`func (o *OrganizationAnomalyResponseCredential) GetKind() OrganizationAnomalyCredentialKind`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *OrganizationAnomalyResponseCredential) GetKindOk() (*OrganizationAnomalyCredentialKind, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *OrganizationAnomalyResponseCredential) SetKind(v OrganizationAnomalyCredentialKind)`

SetKind sets Kind field to given value.


### GetId

`func (o *OrganizationAnomalyResponseCredential) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *OrganizationAnomalyResponseCredential) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *OrganizationAnomalyResponseCredential) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *OrganizationAnomalyResponseCredential) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *OrganizationAnomalyResponseCredential) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *OrganizationAnomalyResponseCredential) SetName(v string)`

SetName sets Name field to given value.


### GetRevocable

`func (o *OrganizationAnomalyResponseCredential) GetRevocable() bool`

GetRevocable returns the Revocable field if non-nil, zero value otherwise.

### GetRevocableOk

`func (o *OrganizationAnomalyResponseCredential) GetRevocableOk() (*bool, bool)`

GetRevocableOk returns a tuple with the Revocable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevocable

`func (o *OrganizationAnomalyResponseCredential) SetRevocable(v bool)`

SetRevocable sets Revocable field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


