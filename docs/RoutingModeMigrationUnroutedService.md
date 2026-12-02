# RoutingModeMigrationUnroutedService

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ServiceId** | **string** |  | 
**ServiceType** | [**RoutingModeMigrationServiceType**](RoutingModeMigrationServiceType.md) |  | 
**RemovedVariables** | **[]string** | Names of the host variables the migration removes. Each is removed only if it exists, so a name listed here may not exist on the service. The environment router creates them again if the service gets a public port later. | 

## Methods

### NewRoutingModeMigrationUnroutedService

`func NewRoutingModeMigrationUnroutedService(serviceId string, serviceType RoutingModeMigrationServiceType, removedVariables []string, ) *RoutingModeMigrationUnroutedService`

NewRoutingModeMigrationUnroutedService instantiates a new RoutingModeMigrationUnroutedService object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRoutingModeMigrationUnroutedServiceWithDefaults

`func NewRoutingModeMigrationUnroutedServiceWithDefaults() *RoutingModeMigrationUnroutedService`

NewRoutingModeMigrationUnroutedServiceWithDefaults instantiates a new RoutingModeMigrationUnroutedService object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetServiceId

`func (o *RoutingModeMigrationUnroutedService) GetServiceId() string`

GetServiceId returns the ServiceId field if non-nil, zero value otherwise.

### GetServiceIdOk

`func (o *RoutingModeMigrationUnroutedService) GetServiceIdOk() (*string, bool)`

GetServiceIdOk returns a tuple with the ServiceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceId

`func (o *RoutingModeMigrationUnroutedService) SetServiceId(v string)`

SetServiceId sets ServiceId field to given value.


### GetServiceType

`func (o *RoutingModeMigrationUnroutedService) GetServiceType() RoutingModeMigrationServiceType`

GetServiceType returns the ServiceType field if non-nil, zero value otherwise.

### GetServiceTypeOk

`func (o *RoutingModeMigrationUnroutedService) GetServiceTypeOk() (*RoutingModeMigrationServiceType, bool)`

GetServiceTypeOk returns a tuple with the ServiceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceType

`func (o *RoutingModeMigrationUnroutedService) SetServiceType(v RoutingModeMigrationServiceType)`

SetServiceType sets ServiceType field to given value.


### GetRemovedVariables

`func (o *RoutingModeMigrationUnroutedService) GetRemovedVariables() []string`

GetRemovedVariables returns the RemovedVariables field if non-nil, zero value otherwise.

### GetRemovedVariablesOk

`func (o *RoutingModeMigrationUnroutedService) GetRemovedVariablesOk() (*[]string, bool)`

GetRemovedVariablesOk returns a tuple with the RemovedVariables field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemovedVariables

`func (o *RoutingModeMigrationUnroutedService) SetRemovedVariables(v []string)`

SetRemovedVariables sets RemovedVariables field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


