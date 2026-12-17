# AlertReceiverEditRequest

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
**To** | **string** |  | 
**From** | **string** |  | 
**Smarthost** | **string** | SMTP server in format &#39;host:port&#39; | 
**AuthUsername** | Pointer to **NullableString** |  | [optional] 
**AuthPassword** | Pointer to **NullableString** | SMTP password. If null, keeps existing password. | [optional] 
**RequireTls** | **bool** |  | 

## Methods

### NewAlertReceiverEditRequest

`func NewAlertReceiverEditRequest(name string, description string, type_ AlertReceiverType, sendResolved bool, to string, from string, smarthost string, requireTls bool, ) *AlertReceiverEditRequest`

NewAlertReceiverEditRequest instantiates a new AlertReceiverEditRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAlertReceiverEditRequestWithDefaults

`func NewAlertReceiverEditRequestWithDefaults() *AlertReceiverEditRequest`

NewAlertReceiverEditRequestWithDefaults instantiates a new AlertReceiverEditRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *AlertReceiverEditRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AlertReceiverEditRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AlertReceiverEditRequest) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *AlertReceiverEditRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *AlertReceiverEditRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *AlertReceiverEditRequest) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetType

`func (o *AlertReceiverEditRequest) GetType() AlertReceiverType`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *AlertReceiverEditRequest) GetTypeOk() (*AlertReceiverType, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *AlertReceiverEditRequest) SetType(v AlertReceiverType)`

SetType sets Type field to given value.


### GetSendResolved

`func (o *AlertReceiverEditRequest) GetSendResolved() bool`

GetSendResolved returns the SendResolved field if non-nil, zero value otherwise.

### GetSendResolvedOk

`func (o *AlertReceiverEditRequest) GetSendResolvedOk() (*bool, bool)`

GetSendResolvedOk returns a tuple with the SendResolved field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSendResolved

`func (o *AlertReceiverEditRequest) SetSendResolved(v bool)`

SetSendResolved sets SendResolved field to given value.


### GetOwner

`func (o *AlertReceiverEditRequest) GetOwner() string`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *AlertReceiverEditRequest) GetOwnerOk() (*string, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *AlertReceiverEditRequest) SetOwner(v string)`

SetOwner sets Owner field to given value.

### HasOwner

`func (o *AlertReceiverEditRequest) HasOwner() bool`

HasOwner returns a boolean if a field has been set.

### SetOwnerNil

`func (o *AlertReceiverEditRequest) SetOwnerNil(b bool)`

 SetOwnerNil sets the value for Owner to be an explicit nil

### UnsetOwner
`func (o *AlertReceiverEditRequest) UnsetOwner()`

UnsetOwner ensures that no value is present for Owner, not even an explicit nil
### GetSeverity

`func (o *AlertReceiverEditRequest) GetSeverity() string`

GetSeverity returns the Severity field if non-nil, zero value otherwise.

### GetSeverityOk

`func (o *AlertReceiverEditRequest) GetSeverityOk() (*string, bool)`

GetSeverityOk returns a tuple with the Severity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeverity

`func (o *AlertReceiverEditRequest) SetSeverity(v string)`

SetSeverity sets Severity field to given value.

### HasSeverity

`func (o *AlertReceiverEditRequest) HasSeverity() bool`

HasSeverity returns a boolean if a field has been set.

### SetSeverityNil

`func (o *AlertReceiverEditRequest) SetSeverityNil(b bool)`

 SetSeverityNil sets the value for Severity to be an explicit nil

### UnsetSeverity
`func (o *AlertReceiverEditRequest) UnsetSeverity()`

UnsetSeverity ensures that no value is present for Severity, not even an explicit nil
### GetWebhookUrl

`func (o *AlertReceiverEditRequest) GetWebhookUrl() string`

GetWebhookUrl returns the WebhookUrl field if non-nil, zero value otherwise.

### GetWebhookUrlOk

`func (o *AlertReceiverEditRequest) GetWebhookUrlOk() (*string, bool)`

GetWebhookUrlOk returns a tuple with the WebhookUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookUrl

`func (o *AlertReceiverEditRequest) SetWebhookUrl(v string)`

SetWebhookUrl sets WebhookUrl field to given value.

### HasWebhookUrl

`func (o *AlertReceiverEditRequest) HasWebhookUrl() bool`

HasWebhookUrl returns a boolean if a field has been set.

### SetWebhookUrlNil

`func (o *AlertReceiverEditRequest) SetWebhookUrlNil(b bool)`

 SetWebhookUrlNil sets the value for WebhookUrl to be an explicit nil

### UnsetWebhookUrl
`func (o *AlertReceiverEditRequest) UnsetWebhookUrl()`

UnsetWebhookUrl ensures that no value is present for WebhookUrl, not even an explicit nil
### GetTo

`func (o *AlertReceiverEditRequest) GetTo() string`

GetTo returns the To field if non-nil, zero value otherwise.

### GetToOk

`func (o *AlertReceiverEditRequest) GetToOk() (*string, bool)`

GetToOk returns a tuple with the To field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTo

`func (o *AlertReceiverEditRequest) SetTo(v string)`

SetTo sets To field to given value.


### GetFrom

`func (o *AlertReceiverEditRequest) GetFrom() string`

GetFrom returns the From field if non-nil, zero value otherwise.

### GetFromOk

`func (o *AlertReceiverEditRequest) GetFromOk() (*string, bool)`

GetFromOk returns a tuple with the From field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFrom

`func (o *AlertReceiverEditRequest) SetFrom(v string)`

SetFrom sets From field to given value.


### GetSmarthost

`func (o *AlertReceiverEditRequest) GetSmarthost() string`

GetSmarthost returns the Smarthost field if non-nil, zero value otherwise.

### GetSmarthostOk

`func (o *AlertReceiverEditRequest) GetSmarthostOk() (*string, bool)`

GetSmarthostOk returns a tuple with the Smarthost field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSmarthost

`func (o *AlertReceiverEditRequest) SetSmarthost(v string)`

SetSmarthost sets Smarthost field to given value.


### GetAuthUsername

`func (o *AlertReceiverEditRequest) GetAuthUsername() string`

GetAuthUsername returns the AuthUsername field if non-nil, zero value otherwise.

### GetAuthUsernameOk

`func (o *AlertReceiverEditRequest) GetAuthUsernameOk() (*string, bool)`

GetAuthUsernameOk returns a tuple with the AuthUsername field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthUsername

`func (o *AlertReceiverEditRequest) SetAuthUsername(v string)`

SetAuthUsername sets AuthUsername field to given value.

### HasAuthUsername

`func (o *AlertReceiverEditRequest) HasAuthUsername() bool`

HasAuthUsername returns a boolean if a field has been set.

### SetAuthUsernameNil

`func (o *AlertReceiverEditRequest) SetAuthUsernameNil(b bool)`

 SetAuthUsernameNil sets the value for AuthUsername to be an explicit nil

### UnsetAuthUsername
`func (o *AlertReceiverEditRequest) UnsetAuthUsername()`

UnsetAuthUsername ensures that no value is present for AuthUsername, not even an explicit nil
### GetAuthPassword

`func (o *AlertReceiverEditRequest) GetAuthPassword() string`

GetAuthPassword returns the AuthPassword field if non-nil, zero value otherwise.

### GetAuthPasswordOk

`func (o *AlertReceiverEditRequest) GetAuthPasswordOk() (*string, bool)`

GetAuthPasswordOk returns a tuple with the AuthPassword field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthPassword

`func (o *AlertReceiverEditRequest) SetAuthPassword(v string)`

SetAuthPassword sets AuthPassword field to given value.

### HasAuthPassword

`func (o *AlertReceiverEditRequest) HasAuthPassword() bool`

HasAuthPassword returns a boolean if a field has been set.

### SetAuthPasswordNil

`func (o *AlertReceiverEditRequest) SetAuthPasswordNil(b bool)`

 SetAuthPasswordNil sets the value for AuthPassword to be an explicit nil

### UnsetAuthPassword
`func (o *AlertReceiverEditRequest) UnsetAuthPassword()`

UnsetAuthPassword ensures that no value is present for AuthPassword, not even an explicit nil
### GetRequireTls

`func (o *AlertReceiverEditRequest) GetRequireTls() bool`

GetRequireTls returns the RequireTls field if non-nil, zero value otherwise.

### GetRequireTlsOk

`func (o *AlertReceiverEditRequest) GetRequireTlsOk() (*bool, bool)`

GetRequireTlsOk returns a tuple with the RequireTls field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequireTls

`func (o *AlertReceiverEditRequest) SetRequireTls(v bool)`

SetRequireTls sets RequireTls field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


