# RoutingModeMigrationServiceChange

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ServiceId** | **string** |  | 
**ServiceType** | [**RoutingModeMigrationServiceType**](RoutingModeMigrationServiceType.md) |  | 
**LegacyHostname** | **string** | Current Qovery hostname of the service&#39;s default port. Kept served until the service is deleted. | 
**LegacyHostnames** | **[]string** | Every current Qovery hostname of the service, kept served until the service is deleted. &#x60;legacy_hostname&#x60; first, then one &#x60;&lt;portName&gt;-&lt;legacy_hostname&gt;&#x60; per public HTTP or gRPC port. Computed from the saved port configuration: a port renamed since the last deploy is listed under its new name, and the alias of its old name is not kept.  | 
**NewHostname** | **string** | The Qovery hostname the environment router serves for the service. | 
**Variables** | [**[]RoutingModeMigrationVariableChange**](RoutingModeMigrationVariableChange.md) | The service&#39;s &#x60;HOST_EXTERNAL&#x60; and &#x60;HOSTS_EXTERNAL&#x60; variables, moved to the new hostname. | 

## Methods

### NewRoutingModeMigrationServiceChange

`func NewRoutingModeMigrationServiceChange(serviceId string, serviceType RoutingModeMigrationServiceType, legacyHostname string, legacyHostnames []string, newHostname string, variables []RoutingModeMigrationVariableChange, ) *RoutingModeMigrationServiceChange`

NewRoutingModeMigrationServiceChange instantiates a new RoutingModeMigrationServiceChange object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRoutingModeMigrationServiceChangeWithDefaults

`func NewRoutingModeMigrationServiceChangeWithDefaults() *RoutingModeMigrationServiceChange`

NewRoutingModeMigrationServiceChangeWithDefaults instantiates a new RoutingModeMigrationServiceChange object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetServiceId

`func (o *RoutingModeMigrationServiceChange) GetServiceId() string`

GetServiceId returns the ServiceId field if non-nil, zero value otherwise.

### GetServiceIdOk

`func (o *RoutingModeMigrationServiceChange) GetServiceIdOk() (*string, bool)`

GetServiceIdOk returns a tuple with the ServiceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceId

`func (o *RoutingModeMigrationServiceChange) SetServiceId(v string)`

SetServiceId sets ServiceId field to given value.


### GetServiceType

`func (o *RoutingModeMigrationServiceChange) GetServiceType() RoutingModeMigrationServiceType`

GetServiceType returns the ServiceType field if non-nil, zero value otherwise.

### GetServiceTypeOk

`func (o *RoutingModeMigrationServiceChange) GetServiceTypeOk() (*RoutingModeMigrationServiceType, bool)`

GetServiceTypeOk returns a tuple with the ServiceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceType

`func (o *RoutingModeMigrationServiceChange) SetServiceType(v RoutingModeMigrationServiceType)`

SetServiceType sets ServiceType field to given value.


### GetLegacyHostname

`func (o *RoutingModeMigrationServiceChange) GetLegacyHostname() string`

GetLegacyHostname returns the LegacyHostname field if non-nil, zero value otherwise.

### GetLegacyHostnameOk

`func (o *RoutingModeMigrationServiceChange) GetLegacyHostnameOk() (*string, bool)`

GetLegacyHostnameOk returns a tuple with the LegacyHostname field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLegacyHostname

`func (o *RoutingModeMigrationServiceChange) SetLegacyHostname(v string)`

SetLegacyHostname sets LegacyHostname field to given value.


### GetLegacyHostnames

`func (o *RoutingModeMigrationServiceChange) GetLegacyHostnames() []string`

GetLegacyHostnames returns the LegacyHostnames field if non-nil, zero value otherwise.

### GetLegacyHostnamesOk

`func (o *RoutingModeMigrationServiceChange) GetLegacyHostnamesOk() (*[]string, bool)`

GetLegacyHostnamesOk returns a tuple with the LegacyHostnames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLegacyHostnames

`func (o *RoutingModeMigrationServiceChange) SetLegacyHostnames(v []string)`

SetLegacyHostnames sets LegacyHostnames field to given value.


### GetNewHostname

`func (o *RoutingModeMigrationServiceChange) GetNewHostname() string`

GetNewHostname returns the NewHostname field if non-nil, zero value otherwise.

### GetNewHostnameOk

`func (o *RoutingModeMigrationServiceChange) GetNewHostnameOk() (*string, bool)`

GetNewHostnameOk returns a tuple with the NewHostname field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNewHostname

`func (o *RoutingModeMigrationServiceChange) SetNewHostname(v string)`

SetNewHostname sets NewHostname field to given value.


### GetVariables

`func (o *RoutingModeMigrationServiceChange) GetVariables() []RoutingModeMigrationVariableChange`

GetVariables returns the Variables field if non-nil, zero value otherwise.

### GetVariablesOk

`func (o *RoutingModeMigrationServiceChange) GetVariablesOk() (*[]RoutingModeMigrationVariableChange, bool)`

GetVariablesOk returns a tuple with the Variables field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVariables

`func (o *RoutingModeMigrationServiceChange) SetVariables(v []RoutingModeMigrationVariableChange)`

SetVariables sets Variables field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


