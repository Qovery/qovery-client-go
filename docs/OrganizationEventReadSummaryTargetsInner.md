# OrganizationEventReadSummaryTargetsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TargetType** | Pointer to [**OrganizationEventTargetType**](OrganizationEventTargetType.md) |  | [optional] 
**TargetIds** | Pointer to **[]string** | Ids of the targets of this type read past the cap. | [optional] 
**Truncated** | Pointer to **bool** | True when &#x60;target_ids&#x60; lists only part of the targets; &#x60;total&#x60; gives the full number. | [optional] 
**Total** | Pointer to **int32** | The number of targets of this type read past the cap in the window. | [optional] 

## Methods

### NewOrganizationEventReadSummaryTargetsInner

`func NewOrganizationEventReadSummaryTargetsInner() *OrganizationEventReadSummaryTargetsInner`

NewOrganizationEventReadSummaryTargetsInner instantiates a new OrganizationEventReadSummaryTargetsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOrganizationEventReadSummaryTargetsInnerWithDefaults

`func NewOrganizationEventReadSummaryTargetsInnerWithDefaults() *OrganizationEventReadSummaryTargetsInner`

NewOrganizationEventReadSummaryTargetsInnerWithDefaults instantiates a new OrganizationEventReadSummaryTargetsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTargetType

`func (o *OrganizationEventReadSummaryTargetsInner) GetTargetType() OrganizationEventTargetType`

GetTargetType returns the TargetType field if non-nil, zero value otherwise.

### GetTargetTypeOk

`func (o *OrganizationEventReadSummaryTargetsInner) GetTargetTypeOk() (*OrganizationEventTargetType, bool)`

GetTargetTypeOk returns a tuple with the TargetType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetType

`func (o *OrganizationEventReadSummaryTargetsInner) SetTargetType(v OrganizationEventTargetType)`

SetTargetType sets TargetType field to given value.

### HasTargetType

`func (o *OrganizationEventReadSummaryTargetsInner) HasTargetType() bool`

HasTargetType returns a boolean if a field has been set.

### GetTargetIds

`func (o *OrganizationEventReadSummaryTargetsInner) GetTargetIds() []string`

GetTargetIds returns the TargetIds field if non-nil, zero value otherwise.

### GetTargetIdsOk

`func (o *OrganizationEventReadSummaryTargetsInner) GetTargetIdsOk() (*[]string, bool)`

GetTargetIdsOk returns a tuple with the TargetIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetIds

`func (o *OrganizationEventReadSummaryTargetsInner) SetTargetIds(v []string)`

SetTargetIds sets TargetIds field to given value.

### HasTargetIds

`func (o *OrganizationEventReadSummaryTargetsInner) HasTargetIds() bool`

HasTargetIds returns a boolean if a field has been set.

### GetTruncated

`func (o *OrganizationEventReadSummaryTargetsInner) GetTruncated() bool`

GetTruncated returns the Truncated field if non-nil, zero value otherwise.

### GetTruncatedOk

`func (o *OrganizationEventReadSummaryTargetsInner) GetTruncatedOk() (*bool, bool)`

GetTruncatedOk returns a tuple with the Truncated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTruncated

`func (o *OrganizationEventReadSummaryTargetsInner) SetTruncated(v bool)`

SetTruncated sets Truncated field to given value.

### HasTruncated

`func (o *OrganizationEventReadSummaryTargetsInner) HasTruncated() bool`

HasTruncated returns a boolean if a field has been set.

### GetTotal

`func (o *OrganizationEventReadSummaryTargetsInner) GetTotal() int32`

GetTotal returns the Total field if non-nil, zero value otherwise.

### GetTotalOk

`func (o *OrganizationEventReadSummaryTargetsInner) GetTotalOk() (*int32, bool)`

GetTotalOk returns a tuple with the Total field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotal

`func (o *OrganizationEventReadSummaryTargetsInner) SetTotal(v int32)`

SetTotal sets Total field to given value.

### HasTotal

`func (o *OrganizationEventReadSummaryTargetsInner) HasTotal() bool`

HasTotal returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


