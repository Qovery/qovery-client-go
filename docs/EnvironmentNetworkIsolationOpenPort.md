# EnvironmentNetworkIsolationOpenPort

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ServiceId** | **string** | A service of this environment. | 
**Port** | **int32** | The port the service&#39;s pods listen on. | 
**Protocol** | [**EnvironmentNetworkIsolationPortProtocolEnum**](EnvironmentNetworkIsolationPortProtocolEnum.md) |  | 

## Methods

### NewEnvironmentNetworkIsolationOpenPort

`func NewEnvironmentNetworkIsolationOpenPort(serviceId string, port int32, protocol EnvironmentNetworkIsolationPortProtocolEnum, ) *EnvironmentNetworkIsolationOpenPort`

NewEnvironmentNetworkIsolationOpenPort instantiates a new EnvironmentNetworkIsolationOpenPort object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEnvironmentNetworkIsolationOpenPortWithDefaults

`func NewEnvironmentNetworkIsolationOpenPortWithDefaults() *EnvironmentNetworkIsolationOpenPort`

NewEnvironmentNetworkIsolationOpenPortWithDefaults instantiates a new EnvironmentNetworkIsolationOpenPort object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetServiceId

`func (o *EnvironmentNetworkIsolationOpenPort) GetServiceId() string`

GetServiceId returns the ServiceId field if non-nil, zero value otherwise.

### GetServiceIdOk

`func (o *EnvironmentNetworkIsolationOpenPort) GetServiceIdOk() (*string, bool)`

GetServiceIdOk returns a tuple with the ServiceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceId

`func (o *EnvironmentNetworkIsolationOpenPort) SetServiceId(v string)`

SetServiceId sets ServiceId field to given value.


### GetPort

`func (o *EnvironmentNetworkIsolationOpenPort) GetPort() int32`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *EnvironmentNetworkIsolationOpenPort) GetPortOk() (*int32, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *EnvironmentNetworkIsolationOpenPort) SetPort(v int32)`

SetPort sets Port field to given value.


### GetProtocol

`func (o *EnvironmentNetworkIsolationOpenPort) GetProtocol() EnvironmentNetworkIsolationPortProtocolEnum`

GetProtocol returns the Protocol field if non-nil, zero value otherwise.

### GetProtocolOk

`func (o *EnvironmentNetworkIsolationOpenPort) GetProtocolOk() (*EnvironmentNetworkIsolationPortProtocolEnum, bool)`

GetProtocolOk returns a tuple with the Protocol field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProtocol

`func (o *EnvironmentNetworkIsolationOpenPort) SetProtocol(v EnvironmentNetworkIsolationPortProtocolEnum)`

SetProtocol sets Protocol field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


