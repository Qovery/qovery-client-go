# EnvoyClientValidationCaCertificate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Name of the certificate, used once in the list. A Kubernetes DNS-1123 label of at most 39 characters: lowercase letters, digits and &#x60;-&#x60;, starting and ending with a letter or a digit. Qovery prefixes it with &#x60;envoy-client-validation-&#x60; to name its Kubernetes Secret.  | 
**CaCrt** | **string** | The CA certificate, or a bundle of them, PEM encoded. Never a private key. | 

## Methods

### NewEnvoyClientValidationCaCertificate

`func NewEnvoyClientValidationCaCertificate(name string, caCrt string, ) *EnvoyClientValidationCaCertificate`

NewEnvoyClientValidationCaCertificate instantiates a new EnvoyClientValidationCaCertificate object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEnvoyClientValidationCaCertificateWithDefaults

`func NewEnvoyClientValidationCaCertificateWithDefaults() *EnvoyClientValidationCaCertificate`

NewEnvoyClientValidationCaCertificateWithDefaults instantiates a new EnvoyClientValidationCaCertificate object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *EnvoyClientValidationCaCertificate) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *EnvoyClientValidationCaCertificate) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *EnvoyClientValidationCaCertificate) SetName(v string)`

SetName sets Name field to given value.


### GetCaCrt

`func (o *EnvoyClientValidationCaCertificate) GetCaCrt() string`

GetCaCrt returns the CaCrt field if non-nil, zero value otherwise.

### GetCaCrtOk

`func (o *EnvoyClientValidationCaCertificate) GetCaCrtOk() (*string, bool)`

GetCaCrtOk returns a tuple with the CaCrt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCaCrt

`func (o *EnvoyClientValidationCaCertificate) SetCaCrt(v string)`

SetCaCrt sets CaCrt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


