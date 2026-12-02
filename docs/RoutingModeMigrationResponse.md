# RoutingModeMigrationResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DryRun** | **bool** | &#x60;true&#x60; when nothing was changed. &#x60;false&#x60; when the migration is committed and its deploy is queued. | 
**Blockers** | [**[]RoutingModeMigrationBlocker**](RoutingModeMigrationBlocker.md) | Why the migration cannot run now. The migration runs only when this is empty. Always empty when &#x60;dry_run&#x60; is &#x60;false&#x60;. | 
**Services** | [**[]RoutingModeMigrationServiceChange**](RoutingModeMigrationServiceChange.md) | The services with a public HTTP or gRPC port, which move to the environment router. Sorted by &#x60;service_id&#x60;. | 
**UnroutedServices** | [**[]RoutingModeMigrationUnroutedService**](RoutingModeMigrationUnroutedService.md) | The services with a router but no public HTTP or gRPC port. They do not join the environment router and lose their host variables. Sorted by &#x60;service_id&#x60;. | 
**ServicesWithPendingChanges** | **[]string** | IDs of the services not up to date (out of date or never deployed). The migration redeploys the whole environment, so their pending changes are deployed with it. Services skipped from deployment are left out. Sorted. | 

## Methods

### NewRoutingModeMigrationResponse

`func NewRoutingModeMigrationResponse(dryRun bool, blockers []RoutingModeMigrationBlocker, services []RoutingModeMigrationServiceChange, unroutedServices []RoutingModeMigrationUnroutedService, servicesWithPendingChanges []string, ) *RoutingModeMigrationResponse`

NewRoutingModeMigrationResponse instantiates a new RoutingModeMigrationResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRoutingModeMigrationResponseWithDefaults

`func NewRoutingModeMigrationResponseWithDefaults() *RoutingModeMigrationResponse`

NewRoutingModeMigrationResponseWithDefaults instantiates a new RoutingModeMigrationResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDryRun

`func (o *RoutingModeMigrationResponse) GetDryRun() bool`

GetDryRun returns the DryRun field if non-nil, zero value otherwise.

### GetDryRunOk

`func (o *RoutingModeMigrationResponse) GetDryRunOk() (*bool, bool)`

GetDryRunOk returns a tuple with the DryRun field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDryRun

`func (o *RoutingModeMigrationResponse) SetDryRun(v bool)`

SetDryRun sets DryRun field to given value.


### GetBlockers

`func (o *RoutingModeMigrationResponse) GetBlockers() []RoutingModeMigrationBlocker`

GetBlockers returns the Blockers field if non-nil, zero value otherwise.

### GetBlockersOk

`func (o *RoutingModeMigrationResponse) GetBlockersOk() (*[]RoutingModeMigrationBlocker, bool)`

GetBlockersOk returns a tuple with the Blockers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBlockers

`func (o *RoutingModeMigrationResponse) SetBlockers(v []RoutingModeMigrationBlocker)`

SetBlockers sets Blockers field to given value.


### GetServices

`func (o *RoutingModeMigrationResponse) GetServices() []RoutingModeMigrationServiceChange`

GetServices returns the Services field if non-nil, zero value otherwise.

### GetServicesOk

`func (o *RoutingModeMigrationResponse) GetServicesOk() (*[]RoutingModeMigrationServiceChange, bool)`

GetServicesOk returns a tuple with the Services field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServices

`func (o *RoutingModeMigrationResponse) SetServices(v []RoutingModeMigrationServiceChange)`

SetServices sets Services field to given value.


### GetUnroutedServices

`func (o *RoutingModeMigrationResponse) GetUnroutedServices() []RoutingModeMigrationUnroutedService`

GetUnroutedServices returns the UnroutedServices field if non-nil, zero value otherwise.

### GetUnroutedServicesOk

`func (o *RoutingModeMigrationResponse) GetUnroutedServicesOk() (*[]RoutingModeMigrationUnroutedService, bool)`

GetUnroutedServicesOk returns a tuple with the UnroutedServices field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnroutedServices

`func (o *RoutingModeMigrationResponse) SetUnroutedServices(v []RoutingModeMigrationUnroutedService)`

SetUnroutedServices sets UnroutedServices field to given value.


### GetServicesWithPendingChanges

`func (o *RoutingModeMigrationResponse) GetServicesWithPendingChanges() []string`

GetServicesWithPendingChanges returns the ServicesWithPendingChanges field if non-nil, zero value otherwise.

### GetServicesWithPendingChangesOk

`func (o *RoutingModeMigrationResponse) GetServicesWithPendingChangesOk() (*[]string, bool)`

GetServicesWithPendingChangesOk returns a tuple with the ServicesWithPendingChanges field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServicesWithPendingChanges

`func (o *RoutingModeMigrationResponse) SetServicesWithPendingChanges(v []string)`

SetServicesWithPendingChanges sets ServicesWithPendingChanges field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


