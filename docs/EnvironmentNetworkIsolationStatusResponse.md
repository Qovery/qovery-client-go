# EnvironmentNetworkIsolationStatusResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Isolated** | **bool** | Whether the environment asks for network isolation, the requested value of the environment&#39;s &#x60;isolated&#x60;. | 
**State** | [**EnvironmentNetworkIsolationStateEnum**](EnvironmentNetworkIsolationStateEnum.md) |  | 
**Reason** | [**NullableEnvironmentNetworkIsolationReasonEnum**](EnvironmentNetworkIsolationReasonEnum.md) | Why the state is what it is. Null only with &#x60;APPLIED&#x60; when every rule is applied. | 

## Methods

### NewEnvironmentNetworkIsolationStatusResponse

`func NewEnvironmentNetworkIsolationStatusResponse(isolated bool, state EnvironmentNetworkIsolationStateEnum, reason NullableEnvironmentNetworkIsolationReasonEnum, ) *EnvironmentNetworkIsolationStatusResponse`

NewEnvironmentNetworkIsolationStatusResponse instantiates a new EnvironmentNetworkIsolationStatusResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEnvironmentNetworkIsolationStatusResponseWithDefaults

`func NewEnvironmentNetworkIsolationStatusResponseWithDefaults() *EnvironmentNetworkIsolationStatusResponse`

NewEnvironmentNetworkIsolationStatusResponseWithDefaults instantiates a new EnvironmentNetworkIsolationStatusResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetIsolated

`func (o *EnvironmentNetworkIsolationStatusResponse) GetIsolated() bool`

GetIsolated returns the Isolated field if non-nil, zero value otherwise.

### GetIsolatedOk

`func (o *EnvironmentNetworkIsolationStatusResponse) GetIsolatedOk() (*bool, bool)`

GetIsolatedOk returns a tuple with the Isolated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsolated

`func (o *EnvironmentNetworkIsolationStatusResponse) SetIsolated(v bool)`

SetIsolated sets Isolated field to given value.


### GetState

`func (o *EnvironmentNetworkIsolationStatusResponse) GetState() EnvironmentNetworkIsolationStateEnum`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *EnvironmentNetworkIsolationStatusResponse) GetStateOk() (*EnvironmentNetworkIsolationStateEnum, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *EnvironmentNetworkIsolationStatusResponse) SetState(v EnvironmentNetworkIsolationStateEnum)`

SetState sets State field to given value.


### GetReason

`func (o *EnvironmentNetworkIsolationStatusResponse) GetReason() EnvironmentNetworkIsolationReasonEnum`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *EnvironmentNetworkIsolationStatusResponse) GetReasonOk() (*EnvironmentNetworkIsolationReasonEnum, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *EnvironmentNetworkIsolationStatusResponse) SetReason(v EnvironmentNetworkIsolationReasonEnum)`

SetReason sets Reason field to given value.


### SetReasonNil

`func (o *EnvironmentNetworkIsolationStatusResponse) SetReasonNil(b bool)`

 SetReasonNil sets the value for Reason to be an explicit nil

### UnsetReason
`func (o *EnvironmentNetworkIsolationStatusResponse) UnsetReason()`

UnsetReason ensures that no value is present for Reason, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


