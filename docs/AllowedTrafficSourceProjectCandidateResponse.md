# AllowedTrafficSourceProjectCandidateResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The project&#39;s id. | 
**Name** | **string** | The project&#39;s name. | 
**EnvironmentCountOnCluster** | **int32** | The number of the project&#39;s environments on this environment&#39;s cluster now, preview environments and this environment excluded, as on &#x60;AllowedTrafficSourceResponse&#x60;. 0 is a valid candidate that allows nothing yet. | 

## Methods

### NewAllowedTrafficSourceProjectCandidateResponse

`func NewAllowedTrafficSourceProjectCandidateResponse(id string, name string, environmentCountOnCluster int32, ) *AllowedTrafficSourceProjectCandidateResponse`

NewAllowedTrafficSourceProjectCandidateResponse instantiates a new AllowedTrafficSourceProjectCandidateResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAllowedTrafficSourceProjectCandidateResponseWithDefaults

`func NewAllowedTrafficSourceProjectCandidateResponseWithDefaults() *AllowedTrafficSourceProjectCandidateResponse`

NewAllowedTrafficSourceProjectCandidateResponseWithDefaults instantiates a new AllowedTrafficSourceProjectCandidateResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *AllowedTrafficSourceProjectCandidateResponse) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AllowedTrafficSourceProjectCandidateResponse) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AllowedTrafficSourceProjectCandidateResponse) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *AllowedTrafficSourceProjectCandidateResponse) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AllowedTrafficSourceProjectCandidateResponse) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AllowedTrafficSourceProjectCandidateResponse) SetName(v string)`

SetName sets Name field to given value.


### GetEnvironmentCountOnCluster

`func (o *AllowedTrafficSourceProjectCandidateResponse) GetEnvironmentCountOnCluster() int32`

GetEnvironmentCountOnCluster returns the EnvironmentCountOnCluster field if non-nil, zero value otherwise.

### GetEnvironmentCountOnClusterOk

`func (o *AllowedTrafficSourceProjectCandidateResponse) GetEnvironmentCountOnClusterOk() (*int32, bool)`

GetEnvironmentCountOnClusterOk returns a tuple with the EnvironmentCountOnCluster field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironmentCountOnCluster

`func (o *AllowedTrafficSourceProjectCandidateResponse) SetEnvironmentCountOnCluster(v int32)`

SetEnvironmentCountOnCluster sets EnvironmentCountOnCluster field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


