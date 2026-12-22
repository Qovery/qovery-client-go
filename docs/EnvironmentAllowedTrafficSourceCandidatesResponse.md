# EnvironmentAllowedTrafficSourceCandidatesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Environments** | [**[]AllowedTrafficSourceEnvironmentCandidateResponse**](AllowedTrafficSourceEnvironmentCandidateResponse.md) | Environments on this environment&#39;s cluster that the caller can view, this one excluded. | 
**Projects** | [**[]AllowedTrafficSourceProjectCandidateResponse**](AllowedTrafficSourceProjectCandidateResponse.md) | Projects of the organization that the caller can view. | 

## Methods

### NewEnvironmentAllowedTrafficSourceCandidatesResponse

`func NewEnvironmentAllowedTrafficSourceCandidatesResponse(environments []AllowedTrafficSourceEnvironmentCandidateResponse, projects []AllowedTrafficSourceProjectCandidateResponse, ) *EnvironmentAllowedTrafficSourceCandidatesResponse`

NewEnvironmentAllowedTrafficSourceCandidatesResponse instantiates a new EnvironmentAllowedTrafficSourceCandidatesResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEnvironmentAllowedTrafficSourceCandidatesResponseWithDefaults

`func NewEnvironmentAllowedTrafficSourceCandidatesResponseWithDefaults() *EnvironmentAllowedTrafficSourceCandidatesResponse`

NewEnvironmentAllowedTrafficSourceCandidatesResponseWithDefaults instantiates a new EnvironmentAllowedTrafficSourceCandidatesResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnvironments

`func (o *EnvironmentAllowedTrafficSourceCandidatesResponse) GetEnvironments() []AllowedTrafficSourceEnvironmentCandidateResponse`

GetEnvironments returns the Environments field if non-nil, zero value otherwise.

### GetEnvironmentsOk

`func (o *EnvironmentAllowedTrafficSourceCandidatesResponse) GetEnvironmentsOk() (*[]AllowedTrafficSourceEnvironmentCandidateResponse, bool)`

GetEnvironmentsOk returns a tuple with the Environments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironments

`func (o *EnvironmentAllowedTrafficSourceCandidatesResponse) SetEnvironments(v []AllowedTrafficSourceEnvironmentCandidateResponse)`

SetEnvironments sets Environments field to given value.


### GetProjects

`func (o *EnvironmentAllowedTrafficSourceCandidatesResponse) GetProjects() []AllowedTrafficSourceProjectCandidateResponse`

GetProjects returns the Projects field if non-nil, zero value otherwise.

### GetProjectsOk

`func (o *EnvironmentAllowedTrafficSourceCandidatesResponse) GetProjectsOk() (*[]AllowedTrafficSourceProjectCandidateResponse, bool)`

GetProjectsOk returns a tuple with the Projects field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjects

`func (o *EnvironmentAllowedTrafficSourceCandidatesResponse) SetProjects(v []AllowedTrafficSourceProjectCandidateResponse)`

SetProjects sets Projects field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


