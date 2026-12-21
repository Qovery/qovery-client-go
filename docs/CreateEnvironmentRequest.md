# CreateEnvironmentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | name is case insensitive | 
**Cluster** | Pointer to **string** |  | [optional] 
**Mode** | Pointer to [**CreateEnvironmentModeEnum**](CreateEnvironmentModeEnum.md) |  | [optional] 
**Isolated** | Pointer to **bool** | When true, Qovery applies an ingress NetworkPolicy to the environment&#39;s namespace that blocks new connections from other environments. Its own services and Qovery&#39;s gateway and metrics still reach it. When absent, the value comes from the cluster&#39;s advanced setting &#x60;network.isolation.new_environments_isolated&#x60;, read once at creation. Takes effect at the first deployment. &#x60;true&#x60; answers 400 while the cluster&#39;s engine doesn&#39;t apply isolation yet. On a cluster kind that doesn&#39;t support isolation, &#x60;true&#x60; is stored and &#x60;getEnvironmentNetworkIsolationStatus&#x60; returns the reason &#x60;CLUSTER_NOT_SUPPORTED&#x60;.  | [optional] 

## Methods

### NewCreateEnvironmentRequest

`func NewCreateEnvironmentRequest(name string, ) *CreateEnvironmentRequest`

NewCreateEnvironmentRequest instantiates a new CreateEnvironmentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateEnvironmentRequestWithDefaults

`func NewCreateEnvironmentRequestWithDefaults() *CreateEnvironmentRequest`

NewCreateEnvironmentRequestWithDefaults instantiates a new CreateEnvironmentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *CreateEnvironmentRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateEnvironmentRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateEnvironmentRequest) SetName(v string)`

SetName sets Name field to given value.


### GetCluster

`func (o *CreateEnvironmentRequest) GetCluster() string`

GetCluster returns the Cluster field if non-nil, zero value otherwise.

### GetClusterOk

`func (o *CreateEnvironmentRequest) GetClusterOk() (*string, bool)`

GetClusterOk returns a tuple with the Cluster field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCluster

`func (o *CreateEnvironmentRequest) SetCluster(v string)`

SetCluster sets Cluster field to given value.

### HasCluster

`func (o *CreateEnvironmentRequest) HasCluster() bool`

HasCluster returns a boolean if a field has been set.

### GetMode

`func (o *CreateEnvironmentRequest) GetMode() CreateEnvironmentModeEnum`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *CreateEnvironmentRequest) GetModeOk() (*CreateEnvironmentModeEnum, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *CreateEnvironmentRequest) SetMode(v CreateEnvironmentModeEnum)`

SetMode sets Mode field to given value.

### HasMode

`func (o *CreateEnvironmentRequest) HasMode() bool`

HasMode returns a boolean if a field has been set.

### GetIsolated

`func (o *CreateEnvironmentRequest) GetIsolated() bool`

GetIsolated returns the Isolated field if non-nil, zero value otherwise.

### GetIsolatedOk

`func (o *CreateEnvironmentRequest) GetIsolatedOk() (*bool, bool)`

GetIsolatedOk returns a tuple with the Isolated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsolated

`func (o *CreateEnvironmentRequest) SetIsolated(v bool)`

SetIsolated sets Isolated field to given value.

### HasIsolated

`func (o *CreateEnvironmentRequest) HasIsolated() bool`

HasIsolated returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


