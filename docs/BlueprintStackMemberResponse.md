# BlueprintStackMemberResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Stage** | **string** | The stage name in the stack&#39;s manifest. | 
**ServiceType** | **string** | Type of the member&#39;s service. &#x60;PUBLISHER&#x60; publishes one folder of a Build&#39;s image into the stack&#39;s bucket. No environment, status or deployment stage listing returns a &#x60;PUBLISHER&#x60; service. | 
**ServiceId** | **NullableString** | The member&#39;s service. Null until it is created. | 
**BlueprintId** | **NullableString** | The member&#39;s own blueprint. Null for a &#x60;PUBLISHER&#x60;. A member can&#39;t be deployed, updated, upgraded or deleted alone: those calls on its blueprint return 400, naming the stack. | 
**Tag** | **NullableString** | The member&#39;s catalog tag, pinned by the stack to an exact version. Null for a &#x60;PUBLISHER&#x60;. | 

## Methods

### NewBlueprintStackMemberResponse

`func NewBlueprintStackMemberResponse(stage string, serviceType string, serviceId NullableString, blueprintId NullableString, tag NullableString, ) *BlueprintStackMemberResponse`

NewBlueprintStackMemberResponse instantiates a new BlueprintStackMemberResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBlueprintStackMemberResponseWithDefaults

`func NewBlueprintStackMemberResponseWithDefaults() *BlueprintStackMemberResponse`

NewBlueprintStackMemberResponseWithDefaults instantiates a new BlueprintStackMemberResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStage

`func (o *BlueprintStackMemberResponse) GetStage() string`

GetStage returns the Stage field if non-nil, zero value otherwise.

### GetStageOk

`func (o *BlueprintStackMemberResponse) GetStageOk() (*string, bool)`

GetStageOk returns a tuple with the Stage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStage

`func (o *BlueprintStackMemberResponse) SetStage(v string)`

SetStage sets Stage field to given value.


### GetServiceType

`func (o *BlueprintStackMemberResponse) GetServiceType() string`

GetServiceType returns the ServiceType field if non-nil, zero value otherwise.

### GetServiceTypeOk

`func (o *BlueprintStackMemberResponse) GetServiceTypeOk() (*string, bool)`

GetServiceTypeOk returns a tuple with the ServiceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceType

`func (o *BlueprintStackMemberResponse) SetServiceType(v string)`

SetServiceType sets ServiceType field to given value.


### GetServiceId

`func (o *BlueprintStackMemberResponse) GetServiceId() string`

GetServiceId returns the ServiceId field if non-nil, zero value otherwise.

### GetServiceIdOk

`func (o *BlueprintStackMemberResponse) GetServiceIdOk() (*string, bool)`

GetServiceIdOk returns a tuple with the ServiceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceId

`func (o *BlueprintStackMemberResponse) SetServiceId(v string)`

SetServiceId sets ServiceId field to given value.


### SetServiceIdNil

`func (o *BlueprintStackMemberResponse) SetServiceIdNil(b bool)`

 SetServiceIdNil sets the value for ServiceId to be an explicit nil

### UnsetServiceId
`func (o *BlueprintStackMemberResponse) UnsetServiceId()`

UnsetServiceId ensures that no value is present for ServiceId, not even an explicit nil
### GetBlueprintId

`func (o *BlueprintStackMemberResponse) GetBlueprintId() string`

GetBlueprintId returns the BlueprintId field if non-nil, zero value otherwise.

### GetBlueprintIdOk

`func (o *BlueprintStackMemberResponse) GetBlueprintIdOk() (*string, bool)`

GetBlueprintIdOk returns a tuple with the BlueprintId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBlueprintId

`func (o *BlueprintStackMemberResponse) SetBlueprintId(v string)`

SetBlueprintId sets BlueprintId field to given value.


### SetBlueprintIdNil

`func (o *BlueprintStackMemberResponse) SetBlueprintIdNil(b bool)`

 SetBlueprintIdNil sets the value for BlueprintId to be an explicit nil

### UnsetBlueprintId
`func (o *BlueprintStackMemberResponse) UnsetBlueprintId()`

UnsetBlueprintId ensures that no value is present for BlueprintId, not even an explicit nil
### GetTag

`func (o *BlueprintStackMemberResponse) GetTag() string`

GetTag returns the Tag field if non-nil, zero value otherwise.

### GetTagOk

`func (o *BlueprintStackMemberResponse) GetTagOk() (*string, bool)`

GetTagOk returns a tuple with the Tag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTag

`func (o *BlueprintStackMemberResponse) SetTag(v string)`

SetTag sets Tag field to given value.


### SetTagNil

`func (o *BlueprintStackMemberResponse) SetTagNil(b bool)`

 SetTagNil sets the value for Tag to be an explicit nil

### UnsetTag
`func (o *BlueprintStackMemberResponse) UnsetTag()`

UnsetTag ensures that no value is present for Tag, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


