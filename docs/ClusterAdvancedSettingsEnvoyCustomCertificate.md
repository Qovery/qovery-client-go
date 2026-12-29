# ClusterAdvancedSettingsEnvoyCustomCertificate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TlsCrt** | **string** | The certificate chain, PEM encoded. | 
**TlsKey** | **string** | The certificate&#39;s private key, PEM encoded. A secret: never log it or show it. A 409 of the advanced settings PATCH shows it as its &#x60;sha256:&#x60; fingerprint. In the PATCH&#39;s &#x60;expected&#x60;, it can be the private key or that fingerprint; in its &#x60;changes&#x60;, only the private key: a fingerprint is refused.  | 

## Methods

### NewClusterAdvancedSettingsEnvoyCustomCertificate

`func NewClusterAdvancedSettingsEnvoyCustomCertificate(tlsCrt string, tlsKey string, ) *ClusterAdvancedSettingsEnvoyCustomCertificate`

NewClusterAdvancedSettingsEnvoyCustomCertificate instantiates a new ClusterAdvancedSettingsEnvoyCustomCertificate object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewClusterAdvancedSettingsEnvoyCustomCertificateWithDefaults

`func NewClusterAdvancedSettingsEnvoyCustomCertificateWithDefaults() *ClusterAdvancedSettingsEnvoyCustomCertificate`

NewClusterAdvancedSettingsEnvoyCustomCertificateWithDefaults instantiates a new ClusterAdvancedSettingsEnvoyCustomCertificate object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTlsCrt

`func (o *ClusterAdvancedSettingsEnvoyCustomCertificate) GetTlsCrt() string`

GetTlsCrt returns the TlsCrt field if non-nil, zero value otherwise.

### GetTlsCrtOk

`func (o *ClusterAdvancedSettingsEnvoyCustomCertificate) GetTlsCrtOk() (*string, bool)`

GetTlsCrtOk returns a tuple with the TlsCrt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTlsCrt

`func (o *ClusterAdvancedSettingsEnvoyCustomCertificate) SetTlsCrt(v string)`

SetTlsCrt sets TlsCrt field to given value.


### GetTlsKey

`func (o *ClusterAdvancedSettingsEnvoyCustomCertificate) GetTlsKey() string`

GetTlsKey returns the TlsKey field if non-nil, zero value otherwise.

### GetTlsKeyOk

`func (o *ClusterAdvancedSettingsEnvoyCustomCertificate) GetTlsKeyOk() (*string, bool)`

GetTlsKeyOk returns a tuple with the TlsKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTlsKey

`func (o *ClusterAdvancedSettingsEnvoyCustomCertificate) SetTlsKey(v string)`

SetTlsKey sets TlsKey field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


