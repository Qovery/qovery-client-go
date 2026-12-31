# OrganizationAnomalyResponseReviewFilter

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FromTimestamp** | Pointer to **string** | Start of the activity, in Unix time in nanoseconds, as a decimal string. | [optional] 
**ToTimestamp** | Pointer to **string** | End of the activity, in Unix time in nanoseconds, as a decimal string. | [optional] 
**EventType** | Pointer to [**OrganizationEventType**](OrganizationEventType.md) |  | [optional] 
**TargetType** | Pointer to [**OrganizationEventTargetType**](OrganizationEventTargetType.md) |  | [optional] 
**TargetId** | Pointer to **string** | Id of the resource the activity is about. Set with &#x60;targetType&#x60;. | [optional] 
**TriggeredBy** | Pointer to **string** | Who triggered the activity, as the events show it (user name or API token). | [optional] 

## Methods

### NewOrganizationAnomalyResponseReviewFilter

`func NewOrganizationAnomalyResponseReviewFilter() *OrganizationAnomalyResponseReviewFilter`

NewOrganizationAnomalyResponseReviewFilter instantiates a new OrganizationAnomalyResponseReviewFilter object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOrganizationAnomalyResponseReviewFilterWithDefaults

`func NewOrganizationAnomalyResponseReviewFilterWithDefaults() *OrganizationAnomalyResponseReviewFilter`

NewOrganizationAnomalyResponseReviewFilterWithDefaults instantiates a new OrganizationAnomalyResponseReviewFilter object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFromTimestamp

`func (o *OrganizationAnomalyResponseReviewFilter) GetFromTimestamp() string`

GetFromTimestamp returns the FromTimestamp field if non-nil, zero value otherwise.

### GetFromTimestampOk

`func (o *OrganizationAnomalyResponseReviewFilter) GetFromTimestampOk() (*string, bool)`

GetFromTimestampOk returns a tuple with the FromTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFromTimestamp

`func (o *OrganizationAnomalyResponseReviewFilter) SetFromTimestamp(v string)`

SetFromTimestamp sets FromTimestamp field to given value.

### HasFromTimestamp

`func (o *OrganizationAnomalyResponseReviewFilter) HasFromTimestamp() bool`

HasFromTimestamp returns a boolean if a field has been set.

### GetToTimestamp

`func (o *OrganizationAnomalyResponseReviewFilter) GetToTimestamp() string`

GetToTimestamp returns the ToTimestamp field if non-nil, zero value otherwise.

### GetToTimestampOk

`func (o *OrganizationAnomalyResponseReviewFilter) GetToTimestampOk() (*string, bool)`

GetToTimestampOk returns a tuple with the ToTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToTimestamp

`func (o *OrganizationAnomalyResponseReviewFilter) SetToTimestamp(v string)`

SetToTimestamp sets ToTimestamp field to given value.

### HasToTimestamp

`func (o *OrganizationAnomalyResponseReviewFilter) HasToTimestamp() bool`

HasToTimestamp returns a boolean if a field has been set.

### GetEventType

`func (o *OrganizationAnomalyResponseReviewFilter) GetEventType() OrganizationEventType`

GetEventType returns the EventType field if non-nil, zero value otherwise.

### GetEventTypeOk

`func (o *OrganizationAnomalyResponseReviewFilter) GetEventTypeOk() (*OrganizationEventType, bool)`

GetEventTypeOk returns a tuple with the EventType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEventType

`func (o *OrganizationAnomalyResponseReviewFilter) SetEventType(v OrganizationEventType)`

SetEventType sets EventType field to given value.

### HasEventType

`func (o *OrganizationAnomalyResponseReviewFilter) HasEventType() bool`

HasEventType returns a boolean if a field has been set.

### GetTargetType

`func (o *OrganizationAnomalyResponseReviewFilter) GetTargetType() OrganizationEventTargetType`

GetTargetType returns the TargetType field if non-nil, zero value otherwise.

### GetTargetTypeOk

`func (o *OrganizationAnomalyResponseReviewFilter) GetTargetTypeOk() (*OrganizationEventTargetType, bool)`

GetTargetTypeOk returns a tuple with the TargetType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetType

`func (o *OrganizationAnomalyResponseReviewFilter) SetTargetType(v OrganizationEventTargetType)`

SetTargetType sets TargetType field to given value.

### HasTargetType

`func (o *OrganizationAnomalyResponseReviewFilter) HasTargetType() bool`

HasTargetType returns a boolean if a field has been set.

### GetTargetId

`func (o *OrganizationAnomalyResponseReviewFilter) GetTargetId() string`

GetTargetId returns the TargetId field if non-nil, zero value otherwise.

### GetTargetIdOk

`func (o *OrganizationAnomalyResponseReviewFilter) GetTargetIdOk() (*string, bool)`

GetTargetIdOk returns a tuple with the TargetId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetId

`func (o *OrganizationAnomalyResponseReviewFilter) SetTargetId(v string)`

SetTargetId sets TargetId field to given value.

### HasTargetId

`func (o *OrganizationAnomalyResponseReviewFilter) HasTargetId() bool`

HasTargetId returns a boolean if a field has been set.

### GetTriggeredBy

`func (o *OrganizationAnomalyResponseReviewFilter) GetTriggeredBy() string`

GetTriggeredBy returns the TriggeredBy field if non-nil, zero value otherwise.

### GetTriggeredByOk

`func (o *OrganizationAnomalyResponseReviewFilter) GetTriggeredByOk() (*string, bool)`

GetTriggeredByOk returns a tuple with the TriggeredBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTriggeredBy

`func (o *OrganizationAnomalyResponseReviewFilter) SetTriggeredBy(v string)`

SetTriggeredBy sets TriggeredBy field to given value.

### HasTriggeredBy

`func (o *OrganizationAnomalyResponseReviewFilter) HasTriggeredBy() bool`

HasTriggeredBy returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


