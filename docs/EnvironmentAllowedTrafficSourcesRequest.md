# EnvironmentAllowedTrafficSourcesRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Sources** | [**[]AllowedTrafficSourceRequest**](AllowedTrafficSourceRequest.md) | The whole list. It replaces the current one. &#x60;[]&#x60; clears it. Duplicates are removed. | 

## Methods

### NewEnvironmentAllowedTrafficSourcesRequest

`func NewEnvironmentAllowedTrafficSourcesRequest(sources []AllowedTrafficSourceRequest, ) *EnvironmentAllowedTrafficSourcesRequest`

NewEnvironmentAllowedTrafficSourcesRequest instantiates a new EnvironmentAllowedTrafficSourcesRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEnvironmentAllowedTrafficSourcesRequestWithDefaults

`func NewEnvironmentAllowedTrafficSourcesRequestWithDefaults() *EnvironmentAllowedTrafficSourcesRequest`

NewEnvironmentAllowedTrafficSourcesRequestWithDefaults instantiates a new EnvironmentAllowedTrafficSourcesRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSources

`func (o *EnvironmentAllowedTrafficSourcesRequest) GetSources() []AllowedTrafficSourceRequest`

GetSources returns the Sources field if non-nil, zero value otherwise.

### GetSourcesOk

`func (o *EnvironmentAllowedTrafficSourcesRequest) GetSourcesOk() (*[]AllowedTrafficSourceRequest, bool)`

GetSourcesOk returns a tuple with the Sources field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSources

`func (o *EnvironmentAllowedTrafficSourcesRequest) SetSources(v []AllowedTrafficSourceRequest)`

SetSources sets Sources field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


