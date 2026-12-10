# PodAccessCredentialErrorResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Reason** | **string** | Why no credential was issued, as a stable code. Today&#39;s reasons on 409: - &#x60;flag_off&#x60;: direct pod access is not turned on for the organization; - &#x60;setting_off&#x60;: the cluster&#39;s &#x60;k8s.api.pod_access.enabled&#x60; is off; - &#x60;unsupported_cluster&#x60;: not a managed AWS EKS cluster, not catalog-managed, on Kubernetes 1.30 or later, or Qovery has no API URL and CA for it; - &#x60;unsupported_service&#x60;: the service is not an application or a container; - &#x60;agent_absent&#x60;: the cluster&#39;s agent is not connected; - &#x60;agent_unsupported&#x60;: the cluster&#39;s agent can&#39;t issue credentials, because of its version or because its checks of the cluster failed; - &#x60;agent_timeout&#x60;: the cluster&#39;s agent didn&#39;t answer within 8 seconds; - &#x60;environment_not_ready&#x60;: the environment isn&#39;t prepared yet: redeploy it once after the setting is turned on; - &#x60;no_pod&#x60;: the service has no Running pod, or the pod or container asked is not one of the service&#39;s; - &#x60;pin_capacity&#x60;: the environment holds too many live credentials; - &#x60;agent_error&#x60;: the cluster&#39;s agent failed.  On 429 the reason is &#x60;rate_limited&#x60;. The list can grow, so it is not an enum: any reason, one the client doesn&#39;t know included, means \&quot;use the Qovery relay and print the reason\&quot;.  | 
**Message** | **string** | What failed and what the user can do, to show as is. | 

## Methods

### NewPodAccessCredentialErrorResponse

`func NewPodAccessCredentialErrorResponse(reason string, message string, ) *PodAccessCredentialErrorResponse`

NewPodAccessCredentialErrorResponse instantiates a new PodAccessCredentialErrorResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPodAccessCredentialErrorResponseWithDefaults

`func NewPodAccessCredentialErrorResponseWithDefaults() *PodAccessCredentialErrorResponse`

NewPodAccessCredentialErrorResponseWithDefaults instantiates a new PodAccessCredentialErrorResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetReason

`func (o *PodAccessCredentialErrorResponse) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *PodAccessCredentialErrorResponse) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *PodAccessCredentialErrorResponse) SetReason(v string)`

SetReason sets Reason field to given value.


### GetMessage

`func (o *PodAccessCredentialErrorResponse) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *PodAccessCredentialErrorResponse) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *PodAccessCredentialErrorResponse) SetMessage(v string)`

SetMessage sets Message field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


