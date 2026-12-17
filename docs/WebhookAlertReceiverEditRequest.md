# WebhookAlertReceiverEditRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Description** | **string** |  | 
**Type** | [**AlertReceiverType**](AlertReceiverType.md) |  | 
**SendResolved** | **bool** |  | 
**Owner** | Pointer to **NullableString** |  | [optional] 
**Severity** | Pointer to **NullableString** |  | [optional] 
**WebhookUrl** | Pointer to **NullableString** | New HTTPS URL on a public host. Null or absent keeps the stored URL. Stored as a secret and never returned by the API. Refused with a 400: an IP address as host, a host without a dot, a &#x60;localhost&#x60;, &#x60;*.localhost&#x60;, &#x60;*.local&#x60;, &#x60;*.internal&#x60;, &#x60;*.cluster.local&#x60; or &#x60;*.svc&#x60; host, userinfo, a fragment, a port other than 443 or 1024 to 65535, and more than 2048 characters or any character that isn&#39;t printable ASCII. | [optional] 

## Methods

### NewWebhookAlertReceiverEditRequest

`func NewWebhookAlertReceiverEditRequest(name string, description string, type_ AlertReceiverType, sendResolved bool, ) *WebhookAlertReceiverEditRequest`

NewWebhookAlertReceiverEditRequest instantiates a new WebhookAlertReceiverEditRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWebhookAlertReceiverEditRequestWithDefaults

`func NewWebhookAlertReceiverEditRequestWithDefaults() *WebhookAlertReceiverEditRequest`

NewWebhookAlertReceiverEditRequestWithDefaults instantiates a new WebhookAlertReceiverEditRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *WebhookAlertReceiverEditRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *WebhookAlertReceiverEditRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *WebhookAlertReceiverEditRequest) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *WebhookAlertReceiverEditRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *WebhookAlertReceiverEditRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *WebhookAlertReceiverEditRequest) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetType

`func (o *WebhookAlertReceiverEditRequest) GetType() AlertReceiverType`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *WebhookAlertReceiverEditRequest) GetTypeOk() (*AlertReceiverType, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *WebhookAlertReceiverEditRequest) SetType(v AlertReceiverType)`

SetType sets Type field to given value.


### GetSendResolved

`func (o *WebhookAlertReceiverEditRequest) GetSendResolved() bool`

GetSendResolved returns the SendResolved field if non-nil, zero value otherwise.

### GetSendResolvedOk

`func (o *WebhookAlertReceiverEditRequest) GetSendResolvedOk() (*bool, bool)`

GetSendResolvedOk returns a tuple with the SendResolved field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSendResolved

`func (o *WebhookAlertReceiverEditRequest) SetSendResolved(v bool)`

SetSendResolved sets SendResolved field to given value.


### GetOwner

`func (o *WebhookAlertReceiverEditRequest) GetOwner() string`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *WebhookAlertReceiverEditRequest) GetOwnerOk() (*string, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *WebhookAlertReceiverEditRequest) SetOwner(v string)`

SetOwner sets Owner field to given value.

### HasOwner

`func (o *WebhookAlertReceiverEditRequest) HasOwner() bool`

HasOwner returns a boolean if a field has been set.

### SetOwnerNil

`func (o *WebhookAlertReceiverEditRequest) SetOwnerNil(b bool)`

 SetOwnerNil sets the value for Owner to be an explicit nil

### UnsetOwner
`func (o *WebhookAlertReceiverEditRequest) UnsetOwner()`

UnsetOwner ensures that no value is present for Owner, not even an explicit nil
### GetSeverity

`func (o *WebhookAlertReceiverEditRequest) GetSeverity() string`

GetSeverity returns the Severity field if non-nil, zero value otherwise.

### GetSeverityOk

`func (o *WebhookAlertReceiverEditRequest) GetSeverityOk() (*string, bool)`

GetSeverityOk returns a tuple with the Severity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeverity

`func (o *WebhookAlertReceiverEditRequest) SetSeverity(v string)`

SetSeverity sets Severity field to given value.

### HasSeverity

`func (o *WebhookAlertReceiverEditRequest) HasSeverity() bool`

HasSeverity returns a boolean if a field has been set.

### SetSeverityNil

`func (o *WebhookAlertReceiverEditRequest) SetSeverityNil(b bool)`

 SetSeverityNil sets the value for Severity to be an explicit nil

### UnsetSeverity
`func (o *WebhookAlertReceiverEditRequest) UnsetSeverity()`

UnsetSeverity ensures that no value is present for Severity, not even an explicit nil
### GetWebhookUrl

`func (o *WebhookAlertReceiverEditRequest) GetWebhookUrl() string`

GetWebhookUrl returns the WebhookUrl field if non-nil, zero value otherwise.

### GetWebhookUrlOk

`func (o *WebhookAlertReceiverEditRequest) GetWebhookUrlOk() (*string, bool)`

GetWebhookUrlOk returns a tuple with the WebhookUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookUrl

`func (o *WebhookAlertReceiverEditRequest) SetWebhookUrl(v string)`

SetWebhookUrl sets WebhookUrl field to given value.

### HasWebhookUrl

`func (o *WebhookAlertReceiverEditRequest) HasWebhookUrl() bool`

HasWebhookUrl returns a boolean if a field has been set.

### SetWebhookUrlNil

`func (o *WebhookAlertReceiverEditRequest) SetWebhookUrlNil(b bool)`

 SetWebhookUrlNil sets the value for WebhookUrl to be an explicit nil

### UnsetWebhookUrl
`func (o *WebhookAlertReceiverEditRequest) UnsetWebhookUrl()`

UnsetWebhookUrl ensures that no value is present for WebhookUrl, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


