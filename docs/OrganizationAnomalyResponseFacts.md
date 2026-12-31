# OrganizationAnomalyResponseFacts

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RequestCount** | Pointer to **int64** | The number of requests observed in &#x60;window&#x60;. | [optional] 
**Network** | Pointer to **string** | The network the requests came from, as a CIDR block. Never a single address. | [optional] 
**PreviousUseAt** | Pointer to **time.Time** | When the token was used before this use. Absent when no earlier use was recorded. | [optional] 

## Methods

### NewOrganizationAnomalyResponseFacts

`func NewOrganizationAnomalyResponseFacts() *OrganizationAnomalyResponseFacts`

NewOrganizationAnomalyResponseFacts instantiates a new OrganizationAnomalyResponseFacts object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOrganizationAnomalyResponseFactsWithDefaults

`func NewOrganizationAnomalyResponseFactsWithDefaults() *OrganizationAnomalyResponseFacts`

NewOrganizationAnomalyResponseFactsWithDefaults instantiates a new OrganizationAnomalyResponseFacts object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRequestCount

`func (o *OrganizationAnomalyResponseFacts) GetRequestCount() int64`

GetRequestCount returns the RequestCount field if non-nil, zero value otherwise.

### GetRequestCountOk

`func (o *OrganizationAnomalyResponseFacts) GetRequestCountOk() (*int64, bool)`

GetRequestCountOk returns a tuple with the RequestCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestCount

`func (o *OrganizationAnomalyResponseFacts) SetRequestCount(v int64)`

SetRequestCount sets RequestCount field to given value.

### HasRequestCount

`func (o *OrganizationAnomalyResponseFacts) HasRequestCount() bool`

HasRequestCount returns a boolean if a field has been set.

### GetNetwork

`func (o *OrganizationAnomalyResponseFacts) GetNetwork() string`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *OrganizationAnomalyResponseFacts) GetNetworkOk() (*string, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *OrganizationAnomalyResponseFacts) SetNetwork(v string)`

SetNetwork sets Network field to given value.

### HasNetwork

`func (o *OrganizationAnomalyResponseFacts) HasNetwork() bool`

HasNetwork returns a boolean if a field has been set.

### GetPreviousUseAt

`func (o *OrganizationAnomalyResponseFacts) GetPreviousUseAt() time.Time`

GetPreviousUseAt returns the PreviousUseAt field if non-nil, zero value otherwise.

### GetPreviousUseAtOk

`func (o *OrganizationAnomalyResponseFacts) GetPreviousUseAtOk() (*time.Time, bool)`

GetPreviousUseAtOk returns a tuple with the PreviousUseAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreviousUseAt

`func (o *OrganizationAnomalyResponseFacts) SetPreviousUseAt(v time.Time)`

SetPreviousUseAt sets PreviousUseAt field to given value.

### HasPreviousUseAt

`func (o *OrganizationAnomalyResponseFacts) HasPreviousUseAt() bool`

HasPreviousUseAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


