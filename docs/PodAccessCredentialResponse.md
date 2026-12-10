# PodAccessCredentialResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Token** | **string** | Bearer credential for the cluster&#39;s Kubernetes API. It allows only the asked action, only on the pod &#x60;pod_name&#x60;, until &#x60;expires_at&#x60;. Keep it in memory only: never write it to disk, to a log or to any output.  | 
**ExpiresAt** | **time.Time** | When the credential stops working, at most 1 hour after the issue. The client closes its connection at that time. | 
**CredentialId** | **string** | Id of the credential: the token&#39;s JTI. An identifier, not a secret. It shows in Qovery&#39;s audit log and in the cluster&#39;s Kubernetes audit log, so one entry can be matched with the other.  | 
**ApiServerUrl** | **string** | URL of the cluster&#39;s Kubernetes API, taken from Qovery&#39;s own records of the cluster. | 
**CertificateAuthorityData** | **string** | CA of the cluster&#39;s Kubernetes API, base64-encoded PEM as in a kubeconfig&#39;s &#x60;certificate-authority-data&#x60;, taken from Qovery&#39;s own records of the cluster. Clients verify the API&#39;s TLS certificate against it and never skip that check.  | 
**ClusterId** | **string** | Id of the service&#39;s cluster. | 
**Namespace** | **string** | Kubernetes namespace of the service&#39;s environment, where the pod runs. | 
**PodName** | **string** | Name of the pod the credential is pinned to, the one asked or the one Qovery picked. | 
**ContainerName** | **string** | Container to open in the pod, the one asked or the one Qovery picked. | 

## Methods

### NewPodAccessCredentialResponse

`func NewPodAccessCredentialResponse(token string, expiresAt time.Time, credentialId string, apiServerUrl string, certificateAuthorityData string, clusterId string, namespace string, podName string, containerName string, ) *PodAccessCredentialResponse`

NewPodAccessCredentialResponse instantiates a new PodAccessCredentialResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPodAccessCredentialResponseWithDefaults

`func NewPodAccessCredentialResponseWithDefaults() *PodAccessCredentialResponse`

NewPodAccessCredentialResponseWithDefaults instantiates a new PodAccessCredentialResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetToken

`func (o *PodAccessCredentialResponse) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *PodAccessCredentialResponse) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *PodAccessCredentialResponse) SetToken(v string)`

SetToken sets Token field to given value.


### GetExpiresAt

`func (o *PodAccessCredentialResponse) GetExpiresAt() time.Time`

GetExpiresAt returns the ExpiresAt field if non-nil, zero value otherwise.

### GetExpiresAtOk

`func (o *PodAccessCredentialResponse) GetExpiresAtOk() (*time.Time, bool)`

GetExpiresAtOk returns a tuple with the ExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresAt

`func (o *PodAccessCredentialResponse) SetExpiresAt(v time.Time)`

SetExpiresAt sets ExpiresAt field to given value.


### GetCredentialId

`func (o *PodAccessCredentialResponse) GetCredentialId() string`

GetCredentialId returns the CredentialId field if non-nil, zero value otherwise.

### GetCredentialIdOk

`func (o *PodAccessCredentialResponse) GetCredentialIdOk() (*string, bool)`

GetCredentialIdOk returns a tuple with the CredentialId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCredentialId

`func (o *PodAccessCredentialResponse) SetCredentialId(v string)`

SetCredentialId sets CredentialId field to given value.


### GetApiServerUrl

`func (o *PodAccessCredentialResponse) GetApiServerUrl() string`

GetApiServerUrl returns the ApiServerUrl field if non-nil, zero value otherwise.

### GetApiServerUrlOk

`func (o *PodAccessCredentialResponse) GetApiServerUrlOk() (*string, bool)`

GetApiServerUrlOk returns a tuple with the ApiServerUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiServerUrl

`func (o *PodAccessCredentialResponse) SetApiServerUrl(v string)`

SetApiServerUrl sets ApiServerUrl field to given value.


### GetCertificateAuthorityData

`func (o *PodAccessCredentialResponse) GetCertificateAuthorityData() string`

GetCertificateAuthorityData returns the CertificateAuthorityData field if non-nil, zero value otherwise.

### GetCertificateAuthorityDataOk

`func (o *PodAccessCredentialResponse) GetCertificateAuthorityDataOk() (*string, bool)`

GetCertificateAuthorityDataOk returns a tuple with the CertificateAuthorityData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCertificateAuthorityData

`func (o *PodAccessCredentialResponse) SetCertificateAuthorityData(v string)`

SetCertificateAuthorityData sets CertificateAuthorityData field to given value.


### GetClusterId

`func (o *PodAccessCredentialResponse) GetClusterId() string`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *PodAccessCredentialResponse) GetClusterIdOk() (*string, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *PodAccessCredentialResponse) SetClusterId(v string)`

SetClusterId sets ClusterId field to given value.


### GetNamespace

`func (o *PodAccessCredentialResponse) GetNamespace() string`

GetNamespace returns the Namespace field if non-nil, zero value otherwise.

### GetNamespaceOk

`func (o *PodAccessCredentialResponse) GetNamespaceOk() (*string, bool)`

GetNamespaceOk returns a tuple with the Namespace field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNamespace

`func (o *PodAccessCredentialResponse) SetNamespace(v string)`

SetNamespace sets Namespace field to given value.


### GetPodName

`func (o *PodAccessCredentialResponse) GetPodName() string`

GetPodName returns the PodName field if non-nil, zero value otherwise.

### GetPodNameOk

`func (o *PodAccessCredentialResponse) GetPodNameOk() (*string, bool)`

GetPodNameOk returns a tuple with the PodName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPodName

`func (o *PodAccessCredentialResponse) SetPodName(v string)`

SetPodName sets PodName field to given value.


### GetContainerName

`func (o *PodAccessCredentialResponse) GetContainerName() string`

GetContainerName returns the ContainerName field if non-nil, zero value otherwise.

### GetContainerNameOk

`func (o *PodAccessCredentialResponse) GetContainerNameOk() (*string, bool)`

GetContainerNameOk returns a tuple with the ContainerName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContainerName

`func (o *PodAccessCredentialResponse) SetContainerName(v string)`

SetContainerName sets ContainerName field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


