# OrganizationAccessHistoryCredentialResponseList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**From** | **time.Time** | Start of the period used, after the default and the clamping to the retention. With a &#x60;continueToken&#x60;, the first page&#39;s &#x60;from&#x60;. | 
**To** | **time.Time** | End of the period used, after the default and the clamping to the retention. With a &#x60;continueToken&#x60;, the first page&#39;s &#x60;to&#x60;. Equal to &#x60;from&#x60; when clamping left the period empty. | 
**RetentionDays** | **int32** | How many days of history are kept, 30. Older hours are deleted and never returned. | 
**LimitReached** | **bool** | True when the period holds at least one overflow row: some requests past the hourly limits are counted without their IP address and client. | 
**NextPageToken** | Pointer to **NullableString** | Pass it as &#x60;continueToken&#x60; for the next page, with older results. Null on the last page. | [optional] 
**PreviousPageToken** | Pointer to **NullableString** | Pass it as &#x60;continueToken&#x60; for the previous page, with more recent results. Null on the first page. | [optional] 
**Results** | [**[]AccessHistoryCredential**](AccessHistoryCredential.md) |  | 

## Methods

### NewOrganizationAccessHistoryCredentialResponseList

`func NewOrganizationAccessHistoryCredentialResponseList(from time.Time, to time.Time, retentionDays int32, limitReached bool, results []AccessHistoryCredential, ) *OrganizationAccessHistoryCredentialResponseList`

NewOrganizationAccessHistoryCredentialResponseList instantiates a new OrganizationAccessHistoryCredentialResponseList object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOrganizationAccessHistoryCredentialResponseListWithDefaults

`func NewOrganizationAccessHistoryCredentialResponseListWithDefaults() *OrganizationAccessHistoryCredentialResponseList`

NewOrganizationAccessHistoryCredentialResponseListWithDefaults instantiates a new OrganizationAccessHistoryCredentialResponseList object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFrom

`func (o *OrganizationAccessHistoryCredentialResponseList) GetFrom() time.Time`

GetFrom returns the From field if non-nil, zero value otherwise.

### GetFromOk

`func (o *OrganizationAccessHistoryCredentialResponseList) GetFromOk() (*time.Time, bool)`

GetFromOk returns a tuple with the From field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFrom

`func (o *OrganizationAccessHistoryCredentialResponseList) SetFrom(v time.Time)`

SetFrom sets From field to given value.


### GetTo

`func (o *OrganizationAccessHistoryCredentialResponseList) GetTo() time.Time`

GetTo returns the To field if non-nil, zero value otherwise.

### GetToOk

`func (o *OrganizationAccessHistoryCredentialResponseList) GetToOk() (*time.Time, bool)`

GetToOk returns a tuple with the To field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTo

`func (o *OrganizationAccessHistoryCredentialResponseList) SetTo(v time.Time)`

SetTo sets To field to given value.


### GetRetentionDays

`func (o *OrganizationAccessHistoryCredentialResponseList) GetRetentionDays() int32`

GetRetentionDays returns the RetentionDays field if non-nil, zero value otherwise.

### GetRetentionDaysOk

`func (o *OrganizationAccessHistoryCredentialResponseList) GetRetentionDaysOk() (*int32, bool)`

GetRetentionDaysOk returns a tuple with the RetentionDays field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetentionDays

`func (o *OrganizationAccessHistoryCredentialResponseList) SetRetentionDays(v int32)`

SetRetentionDays sets RetentionDays field to given value.


### GetLimitReached

`func (o *OrganizationAccessHistoryCredentialResponseList) GetLimitReached() bool`

GetLimitReached returns the LimitReached field if non-nil, zero value otherwise.

### GetLimitReachedOk

`func (o *OrganizationAccessHistoryCredentialResponseList) GetLimitReachedOk() (*bool, bool)`

GetLimitReachedOk returns a tuple with the LimitReached field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLimitReached

`func (o *OrganizationAccessHistoryCredentialResponseList) SetLimitReached(v bool)`

SetLimitReached sets LimitReached field to given value.


### GetNextPageToken

`func (o *OrganizationAccessHistoryCredentialResponseList) GetNextPageToken() string`

GetNextPageToken returns the NextPageToken field if non-nil, zero value otherwise.

### GetNextPageTokenOk

`func (o *OrganizationAccessHistoryCredentialResponseList) GetNextPageTokenOk() (*string, bool)`

GetNextPageTokenOk returns a tuple with the NextPageToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextPageToken

`func (o *OrganizationAccessHistoryCredentialResponseList) SetNextPageToken(v string)`

SetNextPageToken sets NextPageToken field to given value.

### HasNextPageToken

`func (o *OrganizationAccessHistoryCredentialResponseList) HasNextPageToken() bool`

HasNextPageToken returns a boolean if a field has been set.

### SetNextPageTokenNil

`func (o *OrganizationAccessHistoryCredentialResponseList) SetNextPageTokenNil(b bool)`

 SetNextPageTokenNil sets the value for NextPageToken to be an explicit nil

### UnsetNextPageToken
`func (o *OrganizationAccessHistoryCredentialResponseList) UnsetNextPageToken()`

UnsetNextPageToken ensures that no value is present for NextPageToken, not even an explicit nil
### GetPreviousPageToken

`func (o *OrganizationAccessHistoryCredentialResponseList) GetPreviousPageToken() string`

GetPreviousPageToken returns the PreviousPageToken field if non-nil, zero value otherwise.

### GetPreviousPageTokenOk

`func (o *OrganizationAccessHistoryCredentialResponseList) GetPreviousPageTokenOk() (*string, bool)`

GetPreviousPageTokenOk returns a tuple with the PreviousPageToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreviousPageToken

`func (o *OrganizationAccessHistoryCredentialResponseList) SetPreviousPageToken(v string)`

SetPreviousPageToken sets PreviousPageToken field to given value.

### HasPreviousPageToken

`func (o *OrganizationAccessHistoryCredentialResponseList) HasPreviousPageToken() bool`

HasPreviousPageToken returns a boolean if a field has been set.

### SetPreviousPageTokenNil

`func (o *OrganizationAccessHistoryCredentialResponseList) SetPreviousPageTokenNil(b bool)`

 SetPreviousPageTokenNil sets the value for PreviousPageToken to be an explicit nil

### UnsetPreviousPageToken
`func (o *OrganizationAccessHistoryCredentialResponseList) UnsetPreviousPageToken()`

UnsetPreviousPageToken ensures that no value is present for PreviousPageToken, not even an explicit nil
### GetResults

`func (o *OrganizationAccessHistoryCredentialResponseList) GetResults() []AccessHistoryCredential`

GetResults returns the Results field if non-nil, zero value otherwise.

### GetResultsOk

`func (o *OrganizationAccessHistoryCredentialResponseList) GetResultsOk() (*[]AccessHistoryCredential, bool)`

GetResultsOk returns a tuple with the Results field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResults

`func (o *OrganizationAccessHistoryCredentialResponseList) SetResults(v []AccessHistoryCredential)`

SetResults sets Results field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


