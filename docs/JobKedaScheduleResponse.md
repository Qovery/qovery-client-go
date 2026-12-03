# JobKedaScheduleResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Arguments** | **[]string** |  | 
**Entrypoint** | Pointer to **NullableString** | optional entrypoint when launching container | [optional] 
**PollingIntervalSeconds** | **int32** | KEDA ScaledJob &#x60;pollingInterval&#x60;, in seconds. | 
**MaxReplicaCount** | **int32** | Maximum number of jobs running at the same time. | 
**MinReplicaCount** | Pointer to **NullableInt32** | Jobs kept running even without pending events. Absent means KEDA&#39;s default (0). | [optional] 
**SuccessfulJobsHistoryLimit** | Pointer to **NullableInt32** | Finished successful jobs kept. Absent means 1. | [optional] 
**FailedJobsHistoryLimit** | Pointer to **NullableInt32** | Failed jobs kept. Absent means 1. | [optional] 
**ScalingStrategy** | Pointer to [**NullableKedaJobScalingStrategy**](KedaJobScalingStrategy.md) |  | [optional] 
**MultipleScalersCalculation** | Pointer to [**NullableKedaMultipleScalersCalculation**](KedaMultipleScalersCalculation.md) |  | [optional] 
**Scalers** | [**[]KedaScalerResponse**](KedaScalerResponse.md) |  | 

## Methods

### NewJobKedaScheduleResponse

`func NewJobKedaScheduleResponse(arguments []string, pollingIntervalSeconds int32, maxReplicaCount int32, scalers []KedaScalerResponse, ) *JobKedaScheduleResponse`

NewJobKedaScheduleResponse instantiates a new JobKedaScheduleResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewJobKedaScheduleResponseWithDefaults

`func NewJobKedaScheduleResponseWithDefaults() *JobKedaScheduleResponse`

NewJobKedaScheduleResponseWithDefaults instantiates a new JobKedaScheduleResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetArguments

`func (o *JobKedaScheduleResponse) GetArguments() []string`

GetArguments returns the Arguments field if non-nil, zero value otherwise.

### GetArgumentsOk

`func (o *JobKedaScheduleResponse) GetArgumentsOk() (*[]string, bool)`

GetArgumentsOk returns a tuple with the Arguments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArguments

`func (o *JobKedaScheduleResponse) SetArguments(v []string)`

SetArguments sets Arguments field to given value.


### GetEntrypoint

`func (o *JobKedaScheduleResponse) GetEntrypoint() string`

GetEntrypoint returns the Entrypoint field if non-nil, zero value otherwise.

### GetEntrypointOk

`func (o *JobKedaScheduleResponse) GetEntrypointOk() (*string, bool)`

GetEntrypointOk returns a tuple with the Entrypoint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntrypoint

`func (o *JobKedaScheduleResponse) SetEntrypoint(v string)`

SetEntrypoint sets Entrypoint field to given value.

### HasEntrypoint

`func (o *JobKedaScheduleResponse) HasEntrypoint() bool`

HasEntrypoint returns a boolean if a field has been set.

### SetEntrypointNil

`func (o *JobKedaScheduleResponse) SetEntrypointNil(b bool)`

 SetEntrypointNil sets the value for Entrypoint to be an explicit nil

### UnsetEntrypoint
`func (o *JobKedaScheduleResponse) UnsetEntrypoint()`

UnsetEntrypoint ensures that no value is present for Entrypoint, not even an explicit nil
### GetPollingIntervalSeconds

`func (o *JobKedaScheduleResponse) GetPollingIntervalSeconds() int32`

GetPollingIntervalSeconds returns the PollingIntervalSeconds field if non-nil, zero value otherwise.

### GetPollingIntervalSecondsOk

`func (o *JobKedaScheduleResponse) GetPollingIntervalSecondsOk() (*int32, bool)`

GetPollingIntervalSecondsOk returns a tuple with the PollingIntervalSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPollingIntervalSeconds

`func (o *JobKedaScheduleResponse) SetPollingIntervalSeconds(v int32)`

SetPollingIntervalSeconds sets PollingIntervalSeconds field to given value.


### GetMaxReplicaCount

`func (o *JobKedaScheduleResponse) GetMaxReplicaCount() int32`

GetMaxReplicaCount returns the MaxReplicaCount field if non-nil, zero value otherwise.

### GetMaxReplicaCountOk

`func (o *JobKedaScheduleResponse) GetMaxReplicaCountOk() (*int32, bool)`

GetMaxReplicaCountOk returns a tuple with the MaxReplicaCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxReplicaCount

`func (o *JobKedaScheduleResponse) SetMaxReplicaCount(v int32)`

SetMaxReplicaCount sets MaxReplicaCount field to given value.


### GetMinReplicaCount

`func (o *JobKedaScheduleResponse) GetMinReplicaCount() int32`

GetMinReplicaCount returns the MinReplicaCount field if non-nil, zero value otherwise.

### GetMinReplicaCountOk

`func (o *JobKedaScheduleResponse) GetMinReplicaCountOk() (*int32, bool)`

GetMinReplicaCountOk returns a tuple with the MinReplicaCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinReplicaCount

`func (o *JobKedaScheduleResponse) SetMinReplicaCount(v int32)`

SetMinReplicaCount sets MinReplicaCount field to given value.

### HasMinReplicaCount

`func (o *JobKedaScheduleResponse) HasMinReplicaCount() bool`

HasMinReplicaCount returns a boolean if a field has been set.

### SetMinReplicaCountNil

`func (o *JobKedaScheduleResponse) SetMinReplicaCountNil(b bool)`

 SetMinReplicaCountNil sets the value for MinReplicaCount to be an explicit nil

### UnsetMinReplicaCount
`func (o *JobKedaScheduleResponse) UnsetMinReplicaCount()`

UnsetMinReplicaCount ensures that no value is present for MinReplicaCount, not even an explicit nil
### GetSuccessfulJobsHistoryLimit

`func (o *JobKedaScheduleResponse) GetSuccessfulJobsHistoryLimit() int32`

GetSuccessfulJobsHistoryLimit returns the SuccessfulJobsHistoryLimit field if non-nil, zero value otherwise.

### GetSuccessfulJobsHistoryLimitOk

`func (o *JobKedaScheduleResponse) GetSuccessfulJobsHistoryLimitOk() (*int32, bool)`

GetSuccessfulJobsHistoryLimitOk returns a tuple with the SuccessfulJobsHistoryLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccessfulJobsHistoryLimit

`func (o *JobKedaScheduleResponse) SetSuccessfulJobsHistoryLimit(v int32)`

SetSuccessfulJobsHistoryLimit sets SuccessfulJobsHistoryLimit field to given value.

### HasSuccessfulJobsHistoryLimit

`func (o *JobKedaScheduleResponse) HasSuccessfulJobsHistoryLimit() bool`

HasSuccessfulJobsHistoryLimit returns a boolean if a field has been set.

### SetSuccessfulJobsHistoryLimitNil

`func (o *JobKedaScheduleResponse) SetSuccessfulJobsHistoryLimitNil(b bool)`

 SetSuccessfulJobsHistoryLimitNil sets the value for SuccessfulJobsHistoryLimit to be an explicit nil

### UnsetSuccessfulJobsHistoryLimit
`func (o *JobKedaScheduleResponse) UnsetSuccessfulJobsHistoryLimit()`

UnsetSuccessfulJobsHistoryLimit ensures that no value is present for SuccessfulJobsHistoryLimit, not even an explicit nil
### GetFailedJobsHistoryLimit

`func (o *JobKedaScheduleResponse) GetFailedJobsHistoryLimit() int32`

GetFailedJobsHistoryLimit returns the FailedJobsHistoryLimit field if non-nil, zero value otherwise.

### GetFailedJobsHistoryLimitOk

`func (o *JobKedaScheduleResponse) GetFailedJobsHistoryLimitOk() (*int32, bool)`

GetFailedJobsHistoryLimitOk returns a tuple with the FailedJobsHistoryLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailedJobsHistoryLimit

`func (o *JobKedaScheduleResponse) SetFailedJobsHistoryLimit(v int32)`

SetFailedJobsHistoryLimit sets FailedJobsHistoryLimit field to given value.

### HasFailedJobsHistoryLimit

`func (o *JobKedaScheduleResponse) HasFailedJobsHistoryLimit() bool`

HasFailedJobsHistoryLimit returns a boolean if a field has been set.

### SetFailedJobsHistoryLimitNil

`func (o *JobKedaScheduleResponse) SetFailedJobsHistoryLimitNil(b bool)`

 SetFailedJobsHistoryLimitNil sets the value for FailedJobsHistoryLimit to be an explicit nil

### UnsetFailedJobsHistoryLimit
`func (o *JobKedaScheduleResponse) UnsetFailedJobsHistoryLimit()`

UnsetFailedJobsHistoryLimit ensures that no value is present for FailedJobsHistoryLimit, not even an explicit nil
### GetScalingStrategy

`func (o *JobKedaScheduleResponse) GetScalingStrategy() KedaJobScalingStrategy`

GetScalingStrategy returns the ScalingStrategy field if non-nil, zero value otherwise.

### GetScalingStrategyOk

`func (o *JobKedaScheduleResponse) GetScalingStrategyOk() (*KedaJobScalingStrategy, bool)`

GetScalingStrategyOk returns a tuple with the ScalingStrategy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScalingStrategy

`func (o *JobKedaScheduleResponse) SetScalingStrategy(v KedaJobScalingStrategy)`

SetScalingStrategy sets ScalingStrategy field to given value.

### HasScalingStrategy

`func (o *JobKedaScheduleResponse) HasScalingStrategy() bool`

HasScalingStrategy returns a boolean if a field has been set.

### SetScalingStrategyNil

`func (o *JobKedaScheduleResponse) SetScalingStrategyNil(b bool)`

 SetScalingStrategyNil sets the value for ScalingStrategy to be an explicit nil

### UnsetScalingStrategy
`func (o *JobKedaScheduleResponse) UnsetScalingStrategy()`

UnsetScalingStrategy ensures that no value is present for ScalingStrategy, not even an explicit nil
### GetMultipleScalersCalculation

`func (o *JobKedaScheduleResponse) GetMultipleScalersCalculation() KedaMultipleScalersCalculation`

GetMultipleScalersCalculation returns the MultipleScalersCalculation field if non-nil, zero value otherwise.

### GetMultipleScalersCalculationOk

`func (o *JobKedaScheduleResponse) GetMultipleScalersCalculationOk() (*KedaMultipleScalersCalculation, bool)`

GetMultipleScalersCalculationOk returns a tuple with the MultipleScalersCalculation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMultipleScalersCalculation

`func (o *JobKedaScheduleResponse) SetMultipleScalersCalculation(v KedaMultipleScalersCalculation)`

SetMultipleScalersCalculation sets MultipleScalersCalculation field to given value.

### HasMultipleScalersCalculation

`func (o *JobKedaScheduleResponse) HasMultipleScalersCalculation() bool`

HasMultipleScalersCalculation returns a boolean if a field has been set.

### SetMultipleScalersCalculationNil

`func (o *JobKedaScheduleResponse) SetMultipleScalersCalculationNil(b bool)`

 SetMultipleScalersCalculationNil sets the value for MultipleScalersCalculation to be an explicit nil

### UnsetMultipleScalersCalculation
`func (o *JobKedaScheduleResponse) UnsetMultipleScalersCalculation()`

UnsetMultipleScalersCalculation ensures that no value is present for MultipleScalersCalculation, not even an explicit nil
### GetScalers

`func (o *JobKedaScheduleResponse) GetScalers() []KedaScalerResponse`

GetScalers returns the Scalers field if non-nil, zero value otherwise.

### GetScalersOk

`func (o *JobKedaScheduleResponse) GetScalersOk() (*[]KedaScalerResponse, bool)`

GetScalersOk returns a tuple with the Scalers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScalers

`func (o *JobKedaScheduleResponse) SetScalers(v []KedaScalerResponse)`

SetScalers sets Scalers field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


