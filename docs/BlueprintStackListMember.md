# BlueprintStackListMember

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Stage** | **string** | The stage name in the stack&#39;s manifest. | 
**ServiceType** | **string** | Type of the member&#39;s service. &#x60;PUBLISHER&#x60; publishes one folder of a Build&#39;s image into the stack&#39;s bucket; no environment, status or deployment stage listing returns its service. | 
**ServiceId** | **NullableString** | The member&#39;s service. Null until the member&#39;s service exists. | 
**BlueprintId** | **NullableString** | The member&#39;s own blueprint. Null for a &#x60;PUBLISHER&#x60;. | 
**Tag** | **NullableString** | The member&#39;s catalog tag, pinned by the stack to an exact version. Null for a &#x60;PUBLISHER&#x60;. | 
**Status** | [**NullableStateEnum**](StateEnum.md) | The member&#39;s status in the environment&#39;s latest deployment. Null when its service doesn&#39;t exist or has never been deployed. &#x60;QUEUED&#x60; while the stack&#39;s deployment runs and the member hasn&#39;t started in it. | 

## Methods

### NewBlueprintStackListMember

`func NewBlueprintStackListMember(stage string, serviceType string, serviceId NullableString, blueprintId NullableString, tag NullableString, status NullableStateEnum, ) *BlueprintStackListMember`

NewBlueprintStackListMember instantiates a new BlueprintStackListMember object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBlueprintStackListMemberWithDefaults

`func NewBlueprintStackListMemberWithDefaults() *BlueprintStackListMember`

NewBlueprintStackListMemberWithDefaults instantiates a new BlueprintStackListMember object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStage

`func (o *BlueprintStackListMember) GetStage() string`

GetStage returns the Stage field if non-nil, zero value otherwise.

### GetStageOk

`func (o *BlueprintStackListMember) GetStageOk() (*string, bool)`

GetStageOk returns a tuple with the Stage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStage

`func (o *BlueprintStackListMember) SetStage(v string)`

SetStage sets Stage field to given value.


### GetServiceType

`func (o *BlueprintStackListMember) GetServiceType() string`

GetServiceType returns the ServiceType field if non-nil, zero value otherwise.

### GetServiceTypeOk

`func (o *BlueprintStackListMember) GetServiceTypeOk() (*string, bool)`

GetServiceTypeOk returns a tuple with the ServiceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceType

`func (o *BlueprintStackListMember) SetServiceType(v string)`

SetServiceType sets ServiceType field to given value.


### GetServiceId

`func (o *BlueprintStackListMember) GetServiceId() string`

GetServiceId returns the ServiceId field if non-nil, zero value otherwise.

### GetServiceIdOk

`func (o *BlueprintStackListMember) GetServiceIdOk() (*string, bool)`

GetServiceIdOk returns a tuple with the ServiceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceId

`func (o *BlueprintStackListMember) SetServiceId(v string)`

SetServiceId sets ServiceId field to given value.


### SetServiceIdNil

`func (o *BlueprintStackListMember) SetServiceIdNil(b bool)`

 SetServiceIdNil sets the value for ServiceId to be an explicit nil

### UnsetServiceId
`func (o *BlueprintStackListMember) UnsetServiceId()`

UnsetServiceId ensures that no value is present for ServiceId, not even an explicit nil
### GetBlueprintId

`func (o *BlueprintStackListMember) GetBlueprintId() string`

GetBlueprintId returns the BlueprintId field if non-nil, zero value otherwise.

### GetBlueprintIdOk

`func (o *BlueprintStackListMember) GetBlueprintIdOk() (*string, bool)`

GetBlueprintIdOk returns a tuple with the BlueprintId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBlueprintId

`func (o *BlueprintStackListMember) SetBlueprintId(v string)`

SetBlueprintId sets BlueprintId field to given value.


### SetBlueprintIdNil

`func (o *BlueprintStackListMember) SetBlueprintIdNil(b bool)`

 SetBlueprintIdNil sets the value for BlueprintId to be an explicit nil

### UnsetBlueprintId
`func (o *BlueprintStackListMember) UnsetBlueprintId()`

UnsetBlueprintId ensures that no value is present for BlueprintId, not even an explicit nil
### GetTag

`func (o *BlueprintStackListMember) GetTag() string`

GetTag returns the Tag field if non-nil, zero value otherwise.

### GetTagOk

`func (o *BlueprintStackListMember) GetTagOk() (*string, bool)`

GetTagOk returns a tuple with the Tag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTag

`func (o *BlueprintStackListMember) SetTag(v string)`

SetTag sets Tag field to given value.


### SetTagNil

`func (o *BlueprintStackListMember) SetTagNil(b bool)`

 SetTagNil sets the value for Tag to be an explicit nil

### UnsetTag
`func (o *BlueprintStackListMember) UnsetTag()`

UnsetTag ensures that no value is present for Tag, not even an explicit nil
### GetStatus

`func (o *BlueprintStackListMember) GetStatus() StateEnum`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *BlueprintStackListMember) GetStatusOk() (*StateEnum, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *BlueprintStackListMember) SetStatus(v StateEnum)`

SetStatus sets Status field to given value.


### SetStatusNil

`func (o *BlueprintStackListMember) SetStatusNil(b bool)`

 SetStatusNil sets the value for Status to be an explicit nil

### UnsetStatus
`func (o *BlueprintStackListMember) UnsetStatus()`

UnsetStatus ensures that no value is present for Status, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


