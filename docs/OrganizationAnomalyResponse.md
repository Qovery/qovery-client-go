# OrganizationAnomalyResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Id of the anomaly. | 
**Kind** | [**OrganizationAnomalyKind**](OrganizationAnomalyKind.md) |  | 
**Tone** | [**OrganizationAnomalyTone**](OrganizationAnomalyTone.md) |  | 
**CreatedAt** | **time.Time** | When Qovery recorded the anomaly. The &#x60;fromTimestamp&#x60; and &#x60;toTimestamp&#x60; filters of &#x60;listOrganizationAnomalies&#x60; apply to it. | 
**Summary** | **string** | One sentence in English that says what was observed, written by Qovery from the observed values. Display it as plain text; it holds no markup. | 
**Credential** | Pointer to [**NullableOrganizationAnomalyResponseCredential**](OrganizationAnomalyResponseCredential.md) |  | [optional] 
**Window** | [**OrganizationAnomalyResponseWindow**](OrganizationAnomalyResponseWindow.md) |  | 
**Facts** | Pointer to [**OrganizationAnomalyResponseFacts**](OrganizationAnomalyResponseFacts.md) |  | [optional] 
**Targets** | [**[]OrganizationAnomalyResponseTargetsInner**](OrganizationAnomalyResponseTargetsInner.md) | The resources the anomaly names, by type and id only; read their names with their own routes. Can be empty. | 
**ReviewFilter** | [**OrganizationAnomalyResponseReviewFilter**](OrganizationAnomalyResponseReviewFilter.md) |  | 
**PartialCoverage** | **bool** | &#x60;true&#x60; when part of the activity in &#x60;window&#x60; may not have been recorded, so the counts can be lower than what happened. | 

## Methods

### NewOrganizationAnomalyResponse

`func NewOrganizationAnomalyResponse(id string, kind OrganizationAnomalyKind, tone OrganizationAnomalyTone, createdAt time.Time, summary string, window OrganizationAnomalyResponseWindow, targets []OrganizationAnomalyResponseTargetsInner, reviewFilter OrganizationAnomalyResponseReviewFilter, partialCoverage bool, ) *OrganizationAnomalyResponse`

NewOrganizationAnomalyResponse instantiates a new OrganizationAnomalyResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOrganizationAnomalyResponseWithDefaults

`func NewOrganizationAnomalyResponseWithDefaults() *OrganizationAnomalyResponse`

NewOrganizationAnomalyResponseWithDefaults instantiates a new OrganizationAnomalyResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *OrganizationAnomalyResponse) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *OrganizationAnomalyResponse) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *OrganizationAnomalyResponse) SetId(v string)`

SetId sets Id field to given value.


### GetKind

`func (o *OrganizationAnomalyResponse) GetKind() OrganizationAnomalyKind`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *OrganizationAnomalyResponse) GetKindOk() (*OrganizationAnomalyKind, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *OrganizationAnomalyResponse) SetKind(v OrganizationAnomalyKind)`

SetKind sets Kind field to given value.


### GetTone

`func (o *OrganizationAnomalyResponse) GetTone() OrganizationAnomalyTone`

GetTone returns the Tone field if non-nil, zero value otherwise.

### GetToneOk

`func (o *OrganizationAnomalyResponse) GetToneOk() (*OrganizationAnomalyTone, bool)`

GetToneOk returns a tuple with the Tone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTone

`func (o *OrganizationAnomalyResponse) SetTone(v OrganizationAnomalyTone)`

SetTone sets Tone field to given value.


### GetCreatedAt

`func (o *OrganizationAnomalyResponse) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *OrganizationAnomalyResponse) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *OrganizationAnomalyResponse) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetSummary

`func (o *OrganizationAnomalyResponse) GetSummary() string`

GetSummary returns the Summary field if non-nil, zero value otherwise.

### GetSummaryOk

`func (o *OrganizationAnomalyResponse) GetSummaryOk() (*string, bool)`

GetSummaryOk returns a tuple with the Summary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSummary

`func (o *OrganizationAnomalyResponse) SetSummary(v string)`

SetSummary sets Summary field to given value.


### GetCredential

`func (o *OrganizationAnomalyResponse) GetCredential() OrganizationAnomalyResponseCredential`

GetCredential returns the Credential field if non-nil, zero value otherwise.

### GetCredentialOk

`func (o *OrganizationAnomalyResponse) GetCredentialOk() (*OrganizationAnomalyResponseCredential, bool)`

GetCredentialOk returns a tuple with the Credential field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCredential

`func (o *OrganizationAnomalyResponse) SetCredential(v OrganizationAnomalyResponseCredential)`

SetCredential sets Credential field to given value.

### HasCredential

`func (o *OrganizationAnomalyResponse) HasCredential() bool`

HasCredential returns a boolean if a field has been set.

### SetCredentialNil

`func (o *OrganizationAnomalyResponse) SetCredentialNil(b bool)`

 SetCredentialNil sets the value for Credential to be an explicit nil

### UnsetCredential
`func (o *OrganizationAnomalyResponse) UnsetCredential()`

UnsetCredential ensures that no value is present for Credential, not even an explicit nil
### GetWindow

`func (o *OrganizationAnomalyResponse) GetWindow() OrganizationAnomalyResponseWindow`

GetWindow returns the Window field if non-nil, zero value otherwise.

### GetWindowOk

`func (o *OrganizationAnomalyResponse) GetWindowOk() (*OrganizationAnomalyResponseWindow, bool)`

GetWindowOk returns a tuple with the Window field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWindow

`func (o *OrganizationAnomalyResponse) SetWindow(v OrganizationAnomalyResponseWindow)`

SetWindow sets Window field to given value.


### GetFacts

`func (o *OrganizationAnomalyResponse) GetFacts() OrganizationAnomalyResponseFacts`

GetFacts returns the Facts field if non-nil, zero value otherwise.

### GetFactsOk

`func (o *OrganizationAnomalyResponse) GetFactsOk() (*OrganizationAnomalyResponseFacts, bool)`

GetFactsOk returns a tuple with the Facts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFacts

`func (o *OrganizationAnomalyResponse) SetFacts(v OrganizationAnomalyResponseFacts)`

SetFacts sets Facts field to given value.

### HasFacts

`func (o *OrganizationAnomalyResponse) HasFacts() bool`

HasFacts returns a boolean if a field has been set.

### GetTargets

`func (o *OrganizationAnomalyResponse) GetTargets() []OrganizationAnomalyResponseTargetsInner`

GetTargets returns the Targets field if non-nil, zero value otherwise.

### GetTargetsOk

`func (o *OrganizationAnomalyResponse) GetTargetsOk() (*[]OrganizationAnomalyResponseTargetsInner, bool)`

GetTargetsOk returns a tuple with the Targets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargets

`func (o *OrganizationAnomalyResponse) SetTargets(v []OrganizationAnomalyResponseTargetsInner)`

SetTargets sets Targets field to given value.


### GetReviewFilter

`func (o *OrganizationAnomalyResponse) GetReviewFilter() OrganizationAnomalyResponseReviewFilter`

GetReviewFilter returns the ReviewFilter field if non-nil, zero value otherwise.

### GetReviewFilterOk

`func (o *OrganizationAnomalyResponse) GetReviewFilterOk() (*OrganizationAnomalyResponseReviewFilter, bool)`

GetReviewFilterOk returns a tuple with the ReviewFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviewFilter

`func (o *OrganizationAnomalyResponse) SetReviewFilter(v OrganizationAnomalyResponseReviewFilter)`

SetReviewFilter sets ReviewFilter field to given value.


### GetPartialCoverage

`func (o *OrganizationAnomalyResponse) GetPartialCoverage() bool`

GetPartialCoverage returns the PartialCoverage field if non-nil, zero value otherwise.

### GetPartialCoverageOk

`func (o *OrganizationAnomalyResponse) GetPartialCoverageOk() (*bool, bool)`

GetPartialCoverageOk returns a tuple with the PartialCoverage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPartialCoverage

`func (o *OrganizationAnomalyResponse) SetPartialCoverage(v bool)`

SetPartialCoverage sets PartialCoverage field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


