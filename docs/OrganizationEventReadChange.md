# OrganizationEventReadChange

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Kind** | [**OrganizationEventReadKind**](OrganizationEventReadKind.md) |  | 
**Credential** | [**OrganizationEventReadCredential**](OrganizationEventReadCredential.md) |  | 
**FirstReadAt** | **time.Time** | When the credential first read this data in the window. Later reads of the same data in the window are not recorded. | 
**WindowStart** | **time.Time** | Start of the window, on a clock boundary. | 
**WindowSeconds** | **int32** | Length of the window, in seconds. 900 (15 minutes) by default. | 
**Variables** | Pointer to [**[]OrganizationEventReadVariable**](OrganizationEventReadVariable.md) | The variables the read returned. Present when &#x60;kind&#x60; is &#x60;VARIABLES&#x60;. | [optional] 
**Items** | Pointer to [**[]OrganizationEventReadItem**](OrganizationEventReadItem.md) | The credentials or tokens the read returned. Present when &#x60;kind&#x60; is &#x60;CREDENTIALS&#x60; or &#x60;TOKENS&#x60;. | [optional] 
**Count** | Pointer to **int32** | The number of entries the read returned, including those left out of a truncated list. Present with &#x60;variables&#x60; or &#x60;items&#x60;. | [optional] 
**Truncated** | Pointer to **bool** | True when &#x60;variables&#x60; or &#x60;items&#x60; holds only the first 1,000 entries; &#x60;count&#x60; gives the full number. Present with &#x60;variables&#x60; or &#x60;items&#x60;. | [optional] 
**Summary** | Pointer to [**OrganizationEventReadSummary**](OrganizationEventReadSummary.md) |  | [optional] 

## Methods

### NewOrganizationEventReadChange

`func NewOrganizationEventReadChange(kind OrganizationEventReadKind, credential OrganizationEventReadCredential, firstReadAt time.Time, windowStart time.Time, windowSeconds int32, ) *OrganizationEventReadChange`

NewOrganizationEventReadChange instantiates a new OrganizationEventReadChange object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOrganizationEventReadChangeWithDefaults

`func NewOrganizationEventReadChangeWithDefaults() *OrganizationEventReadChange`

NewOrganizationEventReadChangeWithDefaults instantiates a new OrganizationEventReadChange object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKind

`func (o *OrganizationEventReadChange) GetKind() OrganizationEventReadKind`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *OrganizationEventReadChange) GetKindOk() (*OrganizationEventReadKind, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *OrganizationEventReadChange) SetKind(v OrganizationEventReadKind)`

SetKind sets Kind field to given value.


### GetCredential

`func (o *OrganizationEventReadChange) GetCredential() OrganizationEventReadCredential`

GetCredential returns the Credential field if non-nil, zero value otherwise.

### GetCredentialOk

`func (o *OrganizationEventReadChange) GetCredentialOk() (*OrganizationEventReadCredential, bool)`

GetCredentialOk returns a tuple with the Credential field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCredential

`func (o *OrganizationEventReadChange) SetCredential(v OrganizationEventReadCredential)`

SetCredential sets Credential field to given value.


### GetFirstReadAt

`func (o *OrganizationEventReadChange) GetFirstReadAt() time.Time`

GetFirstReadAt returns the FirstReadAt field if non-nil, zero value otherwise.

### GetFirstReadAtOk

`func (o *OrganizationEventReadChange) GetFirstReadAtOk() (*time.Time, bool)`

GetFirstReadAtOk returns a tuple with the FirstReadAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstReadAt

`func (o *OrganizationEventReadChange) SetFirstReadAt(v time.Time)`

SetFirstReadAt sets FirstReadAt field to given value.


### GetWindowStart

`func (o *OrganizationEventReadChange) GetWindowStart() time.Time`

GetWindowStart returns the WindowStart field if non-nil, zero value otherwise.

### GetWindowStartOk

`func (o *OrganizationEventReadChange) GetWindowStartOk() (*time.Time, bool)`

GetWindowStartOk returns a tuple with the WindowStart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWindowStart

`func (o *OrganizationEventReadChange) SetWindowStart(v time.Time)`

SetWindowStart sets WindowStart field to given value.


### GetWindowSeconds

`func (o *OrganizationEventReadChange) GetWindowSeconds() int32`

GetWindowSeconds returns the WindowSeconds field if non-nil, zero value otherwise.

### GetWindowSecondsOk

`func (o *OrganizationEventReadChange) GetWindowSecondsOk() (*int32, bool)`

GetWindowSecondsOk returns a tuple with the WindowSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWindowSeconds

`func (o *OrganizationEventReadChange) SetWindowSeconds(v int32)`

SetWindowSeconds sets WindowSeconds field to given value.


### GetVariables

`func (o *OrganizationEventReadChange) GetVariables() []OrganizationEventReadVariable`

GetVariables returns the Variables field if non-nil, zero value otherwise.

### GetVariablesOk

`func (o *OrganizationEventReadChange) GetVariablesOk() (*[]OrganizationEventReadVariable, bool)`

GetVariablesOk returns a tuple with the Variables field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVariables

`func (o *OrganizationEventReadChange) SetVariables(v []OrganizationEventReadVariable)`

SetVariables sets Variables field to given value.

### HasVariables

`func (o *OrganizationEventReadChange) HasVariables() bool`

HasVariables returns a boolean if a field has been set.

### GetItems

`func (o *OrganizationEventReadChange) GetItems() []OrganizationEventReadItem`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *OrganizationEventReadChange) GetItemsOk() (*[]OrganizationEventReadItem, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *OrganizationEventReadChange) SetItems(v []OrganizationEventReadItem)`

SetItems sets Items field to given value.

### HasItems

`func (o *OrganizationEventReadChange) HasItems() bool`

HasItems returns a boolean if a field has been set.

### GetCount

`func (o *OrganizationEventReadChange) GetCount() int32`

GetCount returns the Count field if non-nil, zero value otherwise.

### GetCountOk

`func (o *OrganizationEventReadChange) GetCountOk() (*int32, bool)`

GetCountOk returns a tuple with the Count field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCount

`func (o *OrganizationEventReadChange) SetCount(v int32)`

SetCount sets Count field to given value.

### HasCount

`func (o *OrganizationEventReadChange) HasCount() bool`

HasCount returns a boolean if a field has been set.

### GetTruncated

`func (o *OrganizationEventReadChange) GetTruncated() bool`

GetTruncated returns the Truncated field if non-nil, zero value otherwise.

### GetTruncatedOk

`func (o *OrganizationEventReadChange) GetTruncatedOk() (*bool, bool)`

GetTruncatedOk returns a tuple with the Truncated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTruncated

`func (o *OrganizationEventReadChange) SetTruncated(v bool)`

SetTruncated sets Truncated field to given value.

### HasTruncated

`func (o *OrganizationEventReadChange) HasTruncated() bool`

HasTruncated returns a boolean if a field has been set.

### GetSummary

`func (o *OrganizationEventReadChange) GetSummary() OrganizationEventReadSummary`

GetSummary returns the Summary field if non-nil, zero value otherwise.

### GetSummaryOk

`func (o *OrganizationEventReadChange) GetSummaryOk() (*OrganizationEventReadSummary, bool)`

GetSummaryOk returns a tuple with the Summary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSummary

`func (o *OrganizationEventReadChange) SetSummary(v OrganizationEventReadSummary)`

SetSummary sets Summary field to given value.

### HasSummary

`func (o *OrganizationEventReadChange) HasSummary() bool`

HasSummary returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


