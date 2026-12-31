# OrganizationAnomalyResponseTargetsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | [**OrganizationEventTargetType**](OrganizationEventTargetType.md) |  | 
**Id** | **string** | Id of the resource. The &#x60;targetId&#x60; filter of &#x60;listOrganizationAnomalies&#x60; matches it. | 

## Methods

### NewOrganizationAnomalyResponseTargetsInner

`func NewOrganizationAnomalyResponseTargetsInner(type_ OrganizationEventTargetType, id string, ) *OrganizationAnomalyResponseTargetsInner`

NewOrganizationAnomalyResponseTargetsInner instantiates a new OrganizationAnomalyResponseTargetsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOrganizationAnomalyResponseTargetsInnerWithDefaults

`func NewOrganizationAnomalyResponseTargetsInnerWithDefaults() *OrganizationAnomalyResponseTargetsInner`

NewOrganizationAnomalyResponseTargetsInnerWithDefaults instantiates a new OrganizationAnomalyResponseTargetsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *OrganizationAnomalyResponseTargetsInner) GetType() OrganizationEventTargetType`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *OrganizationAnomalyResponseTargetsInner) GetTypeOk() (*OrganizationEventTargetType, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *OrganizationAnomalyResponseTargetsInner) SetType(v OrganizationEventTargetType)`

SetType sets Type field to given value.


### GetId

`func (o *OrganizationAnomalyResponseTargetsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *OrganizationAnomalyResponseTargetsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *OrganizationAnomalyResponseTargetsInner) SetId(v string)`

SetId sets Id field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


