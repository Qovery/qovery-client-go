# BlueprintDeploymentStatusResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**ExecutionId** | **string** | Engine execution identifier for this dispatch. For a stack: the execution running now, a member&#39;s dispatch while &#x60;phase&#x60; is &#x60;CREATING_MEMBERS&#x60;, then the stages&#39; deployment. Once the stack deployment ends, the last one that ran. On a redeploy with no member left to create, it holds the deployment request id until the first engine execution starts. | 
**Status** | **string** | Status of the dispatch. Only the states a blueprint dispatch can reach, which is a subset of the deployment statuses used elsewhere in the API. For a stack, only three of these values are sent: &#x60;DEPLOYING&#x60; while any phase runs (&#x60;CREATING_MEMBERS&#x60;, &#x60;DEPLOYING_STAGES&#x60; or &#x60;DELETING&#x60;); &#x60;RUNNING&#x60; once every stage is deployed (with &#x60;deploy&#x3D;false&#x60;, once every member exists); &#x60;FAILED&#x60; when a phase fails, with &#x60;phase&#x60; and &#x60;failed_member&#x60; saying where. A stack never shows another value. A finished deletion leaves no stack: GET /blueprint/{blueprintId} returns 404. | 
**StartedAt** | **time.Time** |  | 
**TerminatedAt** | **NullableTime** | When the dispatch reached a terminal state. Null while it is still running. | 
**ErrorMessage** | **NullableString** | The engine&#39;s failure message. Null unless the dispatch failed. For a stack, the engine&#39;s message, or Qovery&#39;s own when the failure isn&#39;t the engine&#39;s. | 
**Phase** | Pointer to **NullableString** | For a stack, the step the stack deployment is in, or the step it ended in. &#x60;CREATING_MEMBERS&#x60; dispatches the members. &#x60;DEPLOYING_STAGES&#x60; runs one deployment over the stages the stack owns, in order. &#x60;DELETING&#x60; deletes them in reverse order. Null for a &#x60;ServiceBlueprint&#x60;, absent on API servers older than stacks. | [optional] 
**FailedMember** | Pointer to **NullableString** | The &#x60;stage&#x60; of the member that failed, as in &#x60;members[].stage&#x60;. Null unless a stack deployment failed. | [optional] 

## Methods

### NewBlueprintDeploymentStatusResponse

`func NewBlueprintDeploymentStatusResponse(id string, executionId string, status string, startedAt time.Time, terminatedAt NullableTime, errorMessage NullableString, ) *BlueprintDeploymentStatusResponse`

NewBlueprintDeploymentStatusResponse instantiates a new BlueprintDeploymentStatusResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBlueprintDeploymentStatusResponseWithDefaults

`func NewBlueprintDeploymentStatusResponseWithDefaults() *BlueprintDeploymentStatusResponse`

NewBlueprintDeploymentStatusResponseWithDefaults instantiates a new BlueprintDeploymentStatusResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *BlueprintDeploymentStatusResponse) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BlueprintDeploymentStatusResponse) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BlueprintDeploymentStatusResponse) SetId(v string)`

SetId sets Id field to given value.


### GetExecutionId

`func (o *BlueprintDeploymentStatusResponse) GetExecutionId() string`

GetExecutionId returns the ExecutionId field if non-nil, zero value otherwise.

### GetExecutionIdOk

`func (o *BlueprintDeploymentStatusResponse) GetExecutionIdOk() (*string, bool)`

GetExecutionIdOk returns a tuple with the ExecutionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExecutionId

`func (o *BlueprintDeploymentStatusResponse) SetExecutionId(v string)`

SetExecutionId sets ExecutionId field to given value.


### GetStatus

`func (o *BlueprintDeploymentStatusResponse) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *BlueprintDeploymentStatusResponse) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *BlueprintDeploymentStatusResponse) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetStartedAt

`func (o *BlueprintDeploymentStatusResponse) GetStartedAt() time.Time`

GetStartedAt returns the StartedAt field if non-nil, zero value otherwise.

### GetStartedAtOk

`func (o *BlueprintDeploymentStatusResponse) GetStartedAtOk() (*time.Time, bool)`

GetStartedAtOk returns a tuple with the StartedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAt

`func (o *BlueprintDeploymentStatusResponse) SetStartedAt(v time.Time)`

SetStartedAt sets StartedAt field to given value.


### GetTerminatedAt

`func (o *BlueprintDeploymentStatusResponse) GetTerminatedAt() time.Time`

GetTerminatedAt returns the TerminatedAt field if non-nil, zero value otherwise.

### GetTerminatedAtOk

`func (o *BlueprintDeploymentStatusResponse) GetTerminatedAtOk() (*time.Time, bool)`

GetTerminatedAtOk returns a tuple with the TerminatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTerminatedAt

`func (o *BlueprintDeploymentStatusResponse) SetTerminatedAt(v time.Time)`

SetTerminatedAt sets TerminatedAt field to given value.


### SetTerminatedAtNil

`func (o *BlueprintDeploymentStatusResponse) SetTerminatedAtNil(b bool)`

 SetTerminatedAtNil sets the value for TerminatedAt to be an explicit nil

### UnsetTerminatedAt
`func (o *BlueprintDeploymentStatusResponse) UnsetTerminatedAt()`

UnsetTerminatedAt ensures that no value is present for TerminatedAt, not even an explicit nil
### GetErrorMessage

`func (o *BlueprintDeploymentStatusResponse) GetErrorMessage() string`

GetErrorMessage returns the ErrorMessage field if non-nil, zero value otherwise.

### GetErrorMessageOk

`func (o *BlueprintDeploymentStatusResponse) GetErrorMessageOk() (*string, bool)`

GetErrorMessageOk returns a tuple with the ErrorMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrorMessage

`func (o *BlueprintDeploymentStatusResponse) SetErrorMessage(v string)`

SetErrorMessage sets ErrorMessage field to given value.


### SetErrorMessageNil

`func (o *BlueprintDeploymentStatusResponse) SetErrorMessageNil(b bool)`

 SetErrorMessageNil sets the value for ErrorMessage to be an explicit nil

### UnsetErrorMessage
`func (o *BlueprintDeploymentStatusResponse) UnsetErrorMessage()`

UnsetErrorMessage ensures that no value is present for ErrorMessage, not even an explicit nil
### GetPhase

`func (o *BlueprintDeploymentStatusResponse) GetPhase() string`

GetPhase returns the Phase field if non-nil, zero value otherwise.

### GetPhaseOk

`func (o *BlueprintDeploymentStatusResponse) GetPhaseOk() (*string, bool)`

GetPhaseOk returns a tuple with the Phase field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhase

`func (o *BlueprintDeploymentStatusResponse) SetPhase(v string)`

SetPhase sets Phase field to given value.

### HasPhase

`func (o *BlueprintDeploymentStatusResponse) HasPhase() bool`

HasPhase returns a boolean if a field has been set.

### SetPhaseNil

`func (o *BlueprintDeploymentStatusResponse) SetPhaseNil(b bool)`

 SetPhaseNil sets the value for Phase to be an explicit nil

### UnsetPhase
`func (o *BlueprintDeploymentStatusResponse) UnsetPhase()`

UnsetPhase ensures that no value is present for Phase, not even an explicit nil
### GetFailedMember

`func (o *BlueprintDeploymentStatusResponse) GetFailedMember() string`

GetFailedMember returns the FailedMember field if non-nil, zero value otherwise.

### GetFailedMemberOk

`func (o *BlueprintDeploymentStatusResponse) GetFailedMemberOk() (*string, bool)`

GetFailedMemberOk returns a tuple with the FailedMember field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailedMember

`func (o *BlueprintDeploymentStatusResponse) SetFailedMember(v string)`

SetFailedMember sets FailedMember field to given value.

### HasFailedMember

`func (o *BlueprintDeploymentStatusResponse) HasFailedMember() bool`

HasFailedMember returns a boolean if a field has been set.

### SetFailedMemberNil

`func (o *BlueprintDeploymentStatusResponse) SetFailedMemberNil(b bool)`

 SetFailedMemberNil sets the value for FailedMember to be an explicit nil

### UnsetFailedMember
`func (o *BlueprintDeploymentStatusResponse) UnsetFailedMember()`

UnsetFailedMember ensures that no value is present for FailedMember, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


