# JobKedaScheduleRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Arguments** | Pointer to **[]string** | Arguments of the job&#39;s container. Omitted means none. | [optional] 
**Entrypoint** | Pointer to **NullableString** | optional entrypoint when launching container | [optional] 
**PollingIntervalSeconds** | Pointer to **int32** | KEDA ScaledJob &#x60;pollingInterval&#x60;, in seconds: how often KEDA checks the scalers for pending events. | [optional] [default to 30]
**MaxReplicaCount** | **int32** | KEDA ScaledJob &#x60;maxReplicaCount&#x60;: maximum number of jobs running at the same time. | 
**MinReplicaCount** | Pointer to **NullableInt32** | KEDA ScaledJob &#x60;minReplicaCount&#x60;: jobs kept running even without pending events. The job&#39;s code must then wait for work instead of exiting, or KEDA restarts it at every poll. Must not exceed &#x60;max_replica_count&#x60;. Omitted or null leaves KEDA&#39;s default (0). | [optional] 
**SuccessfulJobsHistoryLimit** | Pointer to **NullableInt32** | KEDA ScaledJob &#x60;successfulJobsHistoryLimit&#x60;: finished successful jobs kept. Omitted or null keeps 1, as for a cron job. | [optional] 
**FailedJobsHistoryLimit** | Pointer to **NullableInt32** | KEDA ScaledJob &#x60;failedJobsHistoryLimit&#x60;: failed jobs kept. Omitted or null keeps 1, as for a cron job. | [optional] 
**ScalingStrategy** | Pointer to [**NullableKedaJobScalingStrategy**](KedaJobScalingStrategy.md) |  | [optional] 
**MultipleScalersCalculation** | Pointer to [**NullableKedaMultipleScalersCalculation**](KedaMultipleScalersCalculation.md) |  | [optional] 
**Scalers** | [**[]KedaScalerRequest**](KedaScalerRequest.md) | The KEDA triggers of the job, with their trigger authentication. At least one must be enabled. | 

## Methods

### NewJobKedaScheduleRequest

`func NewJobKedaScheduleRequest(maxReplicaCount int32, scalers []KedaScalerRequest, ) *JobKedaScheduleRequest`

NewJobKedaScheduleRequest instantiates a new JobKedaScheduleRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewJobKedaScheduleRequestWithDefaults

`func NewJobKedaScheduleRequestWithDefaults() *JobKedaScheduleRequest`

NewJobKedaScheduleRequestWithDefaults instantiates a new JobKedaScheduleRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetArguments

`func (o *JobKedaScheduleRequest) GetArguments() []string`

GetArguments returns the Arguments field if non-nil, zero value otherwise.

### GetArgumentsOk

`func (o *JobKedaScheduleRequest) GetArgumentsOk() (*[]string, bool)`

GetArgumentsOk returns a tuple with the Arguments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArguments

`func (o *JobKedaScheduleRequest) SetArguments(v []string)`

SetArguments sets Arguments field to given value.

### HasArguments

`func (o *JobKedaScheduleRequest) HasArguments() bool`

HasArguments returns a boolean if a field has been set.

### GetEntrypoint

`func (o *JobKedaScheduleRequest) GetEntrypoint() string`

GetEntrypoint returns the Entrypoint field if non-nil, zero value otherwise.

### GetEntrypointOk

`func (o *JobKedaScheduleRequest) GetEntrypointOk() (*string, bool)`

GetEntrypointOk returns a tuple with the Entrypoint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntrypoint

`func (o *JobKedaScheduleRequest) SetEntrypoint(v string)`

SetEntrypoint sets Entrypoint field to given value.

### HasEntrypoint

`func (o *JobKedaScheduleRequest) HasEntrypoint() bool`

HasEntrypoint returns a boolean if a field has been set.

### SetEntrypointNil

`func (o *JobKedaScheduleRequest) SetEntrypointNil(b bool)`

 SetEntrypointNil sets the value for Entrypoint to be an explicit nil

### UnsetEntrypoint
`func (o *JobKedaScheduleRequest) UnsetEntrypoint()`

UnsetEntrypoint ensures that no value is present for Entrypoint, not even an explicit nil
### GetPollingIntervalSeconds

`func (o *JobKedaScheduleRequest) GetPollingIntervalSeconds() int32`

GetPollingIntervalSeconds returns the PollingIntervalSeconds field if non-nil, zero value otherwise.

### GetPollingIntervalSecondsOk

`func (o *JobKedaScheduleRequest) GetPollingIntervalSecondsOk() (*int32, bool)`

GetPollingIntervalSecondsOk returns a tuple with the PollingIntervalSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPollingIntervalSeconds

`func (o *JobKedaScheduleRequest) SetPollingIntervalSeconds(v int32)`

SetPollingIntervalSeconds sets PollingIntervalSeconds field to given value.

### HasPollingIntervalSeconds

`func (o *JobKedaScheduleRequest) HasPollingIntervalSeconds() bool`

HasPollingIntervalSeconds returns a boolean if a field has been set.

### GetMaxReplicaCount

`func (o *JobKedaScheduleRequest) GetMaxReplicaCount() int32`

GetMaxReplicaCount returns the MaxReplicaCount field if non-nil, zero value otherwise.

### GetMaxReplicaCountOk

`func (o *JobKedaScheduleRequest) GetMaxReplicaCountOk() (*int32, bool)`

GetMaxReplicaCountOk returns a tuple with the MaxReplicaCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxReplicaCount

`func (o *JobKedaScheduleRequest) SetMaxReplicaCount(v int32)`

SetMaxReplicaCount sets MaxReplicaCount field to given value.


### GetMinReplicaCount

`func (o *JobKedaScheduleRequest) GetMinReplicaCount() int32`

GetMinReplicaCount returns the MinReplicaCount field if non-nil, zero value otherwise.

### GetMinReplicaCountOk

`func (o *JobKedaScheduleRequest) GetMinReplicaCountOk() (*int32, bool)`

GetMinReplicaCountOk returns a tuple with the MinReplicaCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinReplicaCount

`func (o *JobKedaScheduleRequest) SetMinReplicaCount(v int32)`

SetMinReplicaCount sets MinReplicaCount field to given value.

### HasMinReplicaCount

`func (o *JobKedaScheduleRequest) HasMinReplicaCount() bool`

HasMinReplicaCount returns a boolean if a field has been set.

### SetMinReplicaCountNil

`func (o *JobKedaScheduleRequest) SetMinReplicaCountNil(b bool)`

 SetMinReplicaCountNil sets the value for MinReplicaCount to be an explicit nil

### UnsetMinReplicaCount
`func (o *JobKedaScheduleRequest) UnsetMinReplicaCount()`

UnsetMinReplicaCount ensures that no value is present for MinReplicaCount, not even an explicit nil
### GetSuccessfulJobsHistoryLimit

`func (o *JobKedaScheduleRequest) GetSuccessfulJobsHistoryLimit() int32`

GetSuccessfulJobsHistoryLimit returns the SuccessfulJobsHistoryLimit field if non-nil, zero value otherwise.

### GetSuccessfulJobsHistoryLimitOk

`func (o *JobKedaScheduleRequest) GetSuccessfulJobsHistoryLimitOk() (*int32, bool)`

GetSuccessfulJobsHistoryLimitOk returns a tuple with the SuccessfulJobsHistoryLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccessfulJobsHistoryLimit

`func (o *JobKedaScheduleRequest) SetSuccessfulJobsHistoryLimit(v int32)`

SetSuccessfulJobsHistoryLimit sets SuccessfulJobsHistoryLimit field to given value.

### HasSuccessfulJobsHistoryLimit

`func (o *JobKedaScheduleRequest) HasSuccessfulJobsHistoryLimit() bool`

HasSuccessfulJobsHistoryLimit returns a boolean if a field has been set.

### SetSuccessfulJobsHistoryLimitNil

`func (o *JobKedaScheduleRequest) SetSuccessfulJobsHistoryLimitNil(b bool)`

 SetSuccessfulJobsHistoryLimitNil sets the value for SuccessfulJobsHistoryLimit to be an explicit nil

### UnsetSuccessfulJobsHistoryLimit
`func (o *JobKedaScheduleRequest) UnsetSuccessfulJobsHistoryLimit()`

UnsetSuccessfulJobsHistoryLimit ensures that no value is present for SuccessfulJobsHistoryLimit, not even an explicit nil
### GetFailedJobsHistoryLimit

`func (o *JobKedaScheduleRequest) GetFailedJobsHistoryLimit() int32`

GetFailedJobsHistoryLimit returns the FailedJobsHistoryLimit field if non-nil, zero value otherwise.

### GetFailedJobsHistoryLimitOk

`func (o *JobKedaScheduleRequest) GetFailedJobsHistoryLimitOk() (*int32, bool)`

GetFailedJobsHistoryLimitOk returns a tuple with the FailedJobsHistoryLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailedJobsHistoryLimit

`func (o *JobKedaScheduleRequest) SetFailedJobsHistoryLimit(v int32)`

SetFailedJobsHistoryLimit sets FailedJobsHistoryLimit field to given value.

### HasFailedJobsHistoryLimit

`func (o *JobKedaScheduleRequest) HasFailedJobsHistoryLimit() bool`

HasFailedJobsHistoryLimit returns a boolean if a field has been set.

### SetFailedJobsHistoryLimitNil

`func (o *JobKedaScheduleRequest) SetFailedJobsHistoryLimitNil(b bool)`

 SetFailedJobsHistoryLimitNil sets the value for FailedJobsHistoryLimit to be an explicit nil

### UnsetFailedJobsHistoryLimit
`func (o *JobKedaScheduleRequest) UnsetFailedJobsHistoryLimit()`

UnsetFailedJobsHistoryLimit ensures that no value is present for FailedJobsHistoryLimit, not even an explicit nil
### GetScalingStrategy

`func (o *JobKedaScheduleRequest) GetScalingStrategy() KedaJobScalingStrategy`

GetScalingStrategy returns the ScalingStrategy field if non-nil, zero value otherwise.

### GetScalingStrategyOk

`func (o *JobKedaScheduleRequest) GetScalingStrategyOk() (*KedaJobScalingStrategy, bool)`

GetScalingStrategyOk returns a tuple with the ScalingStrategy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScalingStrategy

`func (o *JobKedaScheduleRequest) SetScalingStrategy(v KedaJobScalingStrategy)`

SetScalingStrategy sets ScalingStrategy field to given value.

### HasScalingStrategy

`func (o *JobKedaScheduleRequest) HasScalingStrategy() bool`

HasScalingStrategy returns a boolean if a field has been set.

### SetScalingStrategyNil

`func (o *JobKedaScheduleRequest) SetScalingStrategyNil(b bool)`

 SetScalingStrategyNil sets the value for ScalingStrategy to be an explicit nil

### UnsetScalingStrategy
`func (o *JobKedaScheduleRequest) UnsetScalingStrategy()`

UnsetScalingStrategy ensures that no value is present for ScalingStrategy, not even an explicit nil
### GetMultipleScalersCalculation

`func (o *JobKedaScheduleRequest) GetMultipleScalersCalculation() KedaMultipleScalersCalculation`

GetMultipleScalersCalculation returns the MultipleScalersCalculation field if non-nil, zero value otherwise.

### GetMultipleScalersCalculationOk

`func (o *JobKedaScheduleRequest) GetMultipleScalersCalculationOk() (*KedaMultipleScalersCalculation, bool)`

GetMultipleScalersCalculationOk returns a tuple with the MultipleScalersCalculation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMultipleScalersCalculation

`func (o *JobKedaScheduleRequest) SetMultipleScalersCalculation(v KedaMultipleScalersCalculation)`

SetMultipleScalersCalculation sets MultipleScalersCalculation field to given value.

### HasMultipleScalersCalculation

`func (o *JobKedaScheduleRequest) HasMultipleScalersCalculation() bool`

HasMultipleScalersCalculation returns a boolean if a field has been set.

### SetMultipleScalersCalculationNil

`func (o *JobKedaScheduleRequest) SetMultipleScalersCalculationNil(b bool)`

 SetMultipleScalersCalculationNil sets the value for MultipleScalersCalculation to be an explicit nil

### UnsetMultipleScalersCalculation
`func (o *JobKedaScheduleRequest) UnsetMultipleScalersCalculation()`

UnsetMultipleScalersCalculation ensures that no value is present for MultipleScalersCalculation, not even an explicit nil
### GetScalers

`func (o *JobKedaScheduleRequest) GetScalers() []KedaScalerRequest`

GetScalers returns the Scalers field if non-nil, zero value otherwise.

### GetScalersOk

`func (o *JobKedaScheduleRequest) GetScalersOk() (*[]KedaScalerRequest, bool)`

GetScalersOk returns a tuple with the Scalers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScalers

`func (o *JobKedaScheduleRequest) SetScalers(v []KedaScalerRequest)`

SetScalers sets Scalers field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


