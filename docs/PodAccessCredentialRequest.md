# PodAccessCredentialRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Action** | [**PodAccessCredentialAction**](PodAccessCredentialAction.md) |  | 
**PodName** | Pointer to **string** | Name of the pod to open. When not sent, Qovery picks the oldest Running pod of the service. A pod that is not one of the service&#39;s pods answers 409 with reason &#x60;no_pod&#x60;.  | [optional] 
**ContainerName** | Pointer to **string** | Container the client opens in the pod. When not sent, the pod&#39;s first container that is not Qovery&#39;s job output container. A container the pod doesn&#39;t have answers 409 with reason &#x60;no_pod&#x60;. The credential is pinned to the pod, not to a container: this field only picks the container the response names.  | [optional] 
**DurationSeconds** | Pointer to **int32** | How long the credential stays valid, in seconds. When not sent, 3600 (1 hour). Qovery clamps it to 600..3600 and never rejects it for its range: &#x60;expires_at&#x60; gives the expiry it set.  | [optional] 

## Methods

### NewPodAccessCredentialRequest

`func NewPodAccessCredentialRequest(action PodAccessCredentialAction, ) *PodAccessCredentialRequest`

NewPodAccessCredentialRequest instantiates a new PodAccessCredentialRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPodAccessCredentialRequestWithDefaults

`func NewPodAccessCredentialRequestWithDefaults() *PodAccessCredentialRequest`

NewPodAccessCredentialRequestWithDefaults instantiates a new PodAccessCredentialRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAction

`func (o *PodAccessCredentialRequest) GetAction() PodAccessCredentialAction`

GetAction returns the Action field if non-nil, zero value otherwise.

### GetActionOk

`func (o *PodAccessCredentialRequest) GetActionOk() (*PodAccessCredentialAction, bool)`

GetActionOk returns a tuple with the Action field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAction

`func (o *PodAccessCredentialRequest) SetAction(v PodAccessCredentialAction)`

SetAction sets Action field to given value.


### GetPodName

`func (o *PodAccessCredentialRequest) GetPodName() string`

GetPodName returns the PodName field if non-nil, zero value otherwise.

### GetPodNameOk

`func (o *PodAccessCredentialRequest) GetPodNameOk() (*string, bool)`

GetPodNameOk returns a tuple with the PodName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPodName

`func (o *PodAccessCredentialRequest) SetPodName(v string)`

SetPodName sets PodName field to given value.

### HasPodName

`func (o *PodAccessCredentialRequest) HasPodName() bool`

HasPodName returns a boolean if a field has been set.

### GetContainerName

`func (o *PodAccessCredentialRequest) GetContainerName() string`

GetContainerName returns the ContainerName field if non-nil, zero value otherwise.

### GetContainerNameOk

`func (o *PodAccessCredentialRequest) GetContainerNameOk() (*string, bool)`

GetContainerNameOk returns a tuple with the ContainerName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContainerName

`func (o *PodAccessCredentialRequest) SetContainerName(v string)`

SetContainerName sets ContainerName field to given value.

### HasContainerName

`func (o *PodAccessCredentialRequest) HasContainerName() bool`

HasContainerName returns a boolean if a field has been set.

### GetDurationSeconds

`func (o *PodAccessCredentialRequest) GetDurationSeconds() int32`

GetDurationSeconds returns the DurationSeconds field if non-nil, zero value otherwise.

### GetDurationSecondsOk

`func (o *PodAccessCredentialRequest) GetDurationSecondsOk() (*int32, bool)`

GetDurationSecondsOk returns a tuple with the DurationSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationSeconds

`func (o *PodAccessCredentialRequest) SetDurationSeconds(v int32)`

SetDurationSeconds sets DurationSeconds field to given value.

### HasDurationSeconds

`func (o *PodAccessCredentialRequest) HasDurationSeconds() bool`

HasDurationSeconds returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


