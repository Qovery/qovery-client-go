# RoutingModeMigrationVariableChange

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Name of the variable. | 
**OldValue** | **string** | Value built from the legacy hostname. Computed, so it does not prove the variable exists. | 
**NewValue** | **string** | Value pointing to the new hostname. | 

## Methods

### NewRoutingModeMigrationVariableChange

`func NewRoutingModeMigrationVariableChange(name string, oldValue string, newValue string, ) *RoutingModeMigrationVariableChange`

NewRoutingModeMigrationVariableChange instantiates a new RoutingModeMigrationVariableChange object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRoutingModeMigrationVariableChangeWithDefaults

`func NewRoutingModeMigrationVariableChangeWithDefaults() *RoutingModeMigrationVariableChange`

NewRoutingModeMigrationVariableChangeWithDefaults instantiates a new RoutingModeMigrationVariableChange object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *RoutingModeMigrationVariableChange) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *RoutingModeMigrationVariableChange) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *RoutingModeMigrationVariableChange) SetName(v string)`

SetName sets Name field to given value.


### GetOldValue

`func (o *RoutingModeMigrationVariableChange) GetOldValue() string`

GetOldValue returns the OldValue field if non-nil, zero value otherwise.

### GetOldValueOk

`func (o *RoutingModeMigrationVariableChange) GetOldValueOk() (*string, bool)`

GetOldValueOk returns a tuple with the OldValue field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOldValue

`func (o *RoutingModeMigrationVariableChange) SetOldValue(v string)`

SetOldValue sets OldValue field to given value.


### GetNewValue

`func (o *RoutingModeMigrationVariableChange) GetNewValue() string`

GetNewValue returns the NewValue field if non-nil, zero value otherwise.

### GetNewValueOk

`func (o *RoutingModeMigrationVariableChange) GetNewValueOk() (*string, bool)`

GetNewValueOk returns a tuple with the NewValue field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNewValue

`func (o *RoutingModeMigrationVariableChange) SetNewValue(v string)`

SetNewValue sets NewValue field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


