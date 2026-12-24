# BlueprintStackListItemLatestDeployment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The stack deployment, as &#x60;latest_deployment.id&#x60; on GET /blueprint/{blueprintId}. | 
**ExecutionId** | **string** | Engine execution identifier, as &#x60;latest_deployment.execution_id&#x60; on GET /blueprint/{blueprintId}: the execution running now, or the last one that ran once the deployment ends. While the stages&#39; deployment waits for its first engine execution, it holds that deployment request&#39;s id. | 
**Status** | **string** | &#x60;DEPLOYING&#x60; while any phase runs. &#x60;RUNNING&#x60; once every stage is deployed (with &#x60;deploy&#x3D;false&#x60;, once every member exists). &#x60;FAILED&#x60; when a phase fails, with &#x60;phase&#x60; and &#x60;failed_member&#x60; saying where. | 
**Phase** | **string** | The step the deployment is in, or the step it ended in. &#x60;CREATING_MEMBERS&#x60; creates the members, &#x60;DEPLOYING_STAGES&#x60; deploys the stages in order, &#x60;DELETING&#x60; deletes them in reverse order. | 
**FailedMember** | Pointer to **NullableString** | The stage name of the first member that failed, as in &#x60;members[].stage&#x60;. Null unless &#x60;status&#x60; is &#x60;FAILED&#x60;, and null on a failure no member caused. | [optional] 
**StartedAt** | **time.Time** |  | 
**TerminatedAt** | Pointer to **NullableTime** | When the deployment ended. Null while it runs. | [optional] 

## Methods

### NewBlueprintStackListItemLatestDeployment

`func NewBlueprintStackListItemLatestDeployment(id string, executionId string, status string, phase string, startedAt time.Time, ) *BlueprintStackListItemLatestDeployment`

NewBlueprintStackListItemLatestDeployment instantiates a new BlueprintStackListItemLatestDeployment object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBlueprintStackListItemLatestDeploymentWithDefaults

`func NewBlueprintStackListItemLatestDeploymentWithDefaults() *BlueprintStackListItemLatestDeployment`

NewBlueprintStackListItemLatestDeploymentWithDefaults instantiates a new BlueprintStackListItemLatestDeployment object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *BlueprintStackListItemLatestDeployment) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BlueprintStackListItemLatestDeployment) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BlueprintStackListItemLatestDeployment) SetId(v string)`

SetId sets Id field to given value.


### GetExecutionId

`func (o *BlueprintStackListItemLatestDeployment) GetExecutionId() string`

GetExecutionId returns the ExecutionId field if non-nil, zero value otherwise.

### GetExecutionIdOk

`func (o *BlueprintStackListItemLatestDeployment) GetExecutionIdOk() (*string, bool)`

GetExecutionIdOk returns a tuple with the ExecutionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExecutionId

`func (o *BlueprintStackListItemLatestDeployment) SetExecutionId(v string)`

SetExecutionId sets ExecutionId field to given value.


### GetStatus

`func (o *BlueprintStackListItemLatestDeployment) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *BlueprintStackListItemLatestDeployment) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *BlueprintStackListItemLatestDeployment) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetPhase

`func (o *BlueprintStackListItemLatestDeployment) GetPhase() string`

GetPhase returns the Phase field if non-nil, zero value otherwise.

### GetPhaseOk

`func (o *BlueprintStackListItemLatestDeployment) GetPhaseOk() (*string, bool)`

GetPhaseOk returns a tuple with the Phase field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhase

`func (o *BlueprintStackListItemLatestDeployment) SetPhase(v string)`

SetPhase sets Phase field to given value.


### GetFailedMember

`func (o *BlueprintStackListItemLatestDeployment) GetFailedMember() string`

GetFailedMember returns the FailedMember field if non-nil, zero value otherwise.

### GetFailedMemberOk

`func (o *BlueprintStackListItemLatestDeployment) GetFailedMemberOk() (*string, bool)`

GetFailedMemberOk returns a tuple with the FailedMember field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailedMember

`func (o *BlueprintStackListItemLatestDeployment) SetFailedMember(v string)`

SetFailedMember sets FailedMember field to given value.

### HasFailedMember

`func (o *BlueprintStackListItemLatestDeployment) HasFailedMember() bool`

HasFailedMember returns a boolean if a field has been set.

### SetFailedMemberNil

`func (o *BlueprintStackListItemLatestDeployment) SetFailedMemberNil(b bool)`

 SetFailedMemberNil sets the value for FailedMember to be an explicit nil

### UnsetFailedMember
`func (o *BlueprintStackListItemLatestDeployment) UnsetFailedMember()`

UnsetFailedMember ensures that no value is present for FailedMember, not even an explicit nil
### GetStartedAt

`func (o *BlueprintStackListItemLatestDeployment) GetStartedAt() time.Time`

GetStartedAt returns the StartedAt field if non-nil, zero value otherwise.

### GetStartedAtOk

`func (o *BlueprintStackListItemLatestDeployment) GetStartedAtOk() (*time.Time, bool)`

GetStartedAtOk returns a tuple with the StartedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAt

`func (o *BlueprintStackListItemLatestDeployment) SetStartedAt(v time.Time)`

SetStartedAt sets StartedAt field to given value.


### GetTerminatedAt

`func (o *BlueprintStackListItemLatestDeployment) GetTerminatedAt() time.Time`

GetTerminatedAt returns the TerminatedAt field if non-nil, zero value otherwise.

### GetTerminatedAtOk

`func (o *BlueprintStackListItemLatestDeployment) GetTerminatedAtOk() (*time.Time, bool)`

GetTerminatedAtOk returns a tuple with the TerminatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTerminatedAt

`func (o *BlueprintStackListItemLatestDeployment) SetTerminatedAt(v time.Time)`

SetTerminatedAt sets TerminatedAt field to given value.

### HasTerminatedAt

`func (o *BlueprintStackListItemLatestDeployment) HasTerminatedAt() bool`

HasTerminatedAt returns a boolean if a field has been set.

### SetTerminatedAtNil

`func (o *BlueprintStackListItemLatestDeployment) SetTerminatedAtNil(b bool)`

 SetTerminatedAtNil sets the value for TerminatedAt to be an explicit nil

### UnsetTerminatedAt
`func (o *BlueprintStackListItemLatestDeployment) UnsetTerminatedAt()`

UnsetTerminatedAt ensures that no value is present for TerminatedAt, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


