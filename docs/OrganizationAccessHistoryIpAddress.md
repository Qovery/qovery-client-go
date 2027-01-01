# OrganizationAccessHistoryIpAddress

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IpAddress** | Pointer to **NullableString** | The IPv4 or IPv6 address, in canonical form (IPv6 as in RFC 5952: lowercase, zeros compressed; an IPv4-mapped IPv6 address as its IPv4 address). Null unless &#x60;ip_status&#x60; is &#x60;RESOLVED&#x60;. | [optional] 
**IpStatus** | [**AccessHistoryIpStatus**](AccessHistoryIpStatus.md) |  | 
**RequestCount** | **int64** | How many requests the item counts over the period. Approximate, as the &#x60;request_count&#x60; of each hourly row. | 
**FirstSeenAt** | **time.Time** | Time of the first request the item counts, in UTC. | 
**LastSeenAt** | **time.Time** | Time of the last request the item counts, in UTC. | 
**CredentialCount** | **int32** | How many distinct members and tokens made the item&#39;s requests, Qovery staff counting as one. 0 for an &#x60;OVER_CAP&#x60; item that holds only the organization&#39;s overflow rows, which have no credential. | 
**Credentials** | [**[]AccessHistoryCredential**](AccessHistoryCredential.md) | The members and tokens of the item seen most recently, at most 3, most recent first. &#x60;credential_count&#x60; says how many there are in all. Empty when &#x60;credential_count&#x60; is 0. | 
**ClientFamilies** | [**[]AccessHistoryClientFamily**](AccessHistoryClientFamily.md) | Every client family of the item&#39;s requests, each once. Empty when none is recorded, as for Qovery staff and overflow rows. | 

## Methods

### NewOrganizationAccessHistoryIpAddress

`func NewOrganizationAccessHistoryIpAddress(ipStatus AccessHistoryIpStatus, requestCount int64, firstSeenAt time.Time, lastSeenAt time.Time, credentialCount int32, credentials []AccessHistoryCredential, clientFamilies []AccessHistoryClientFamily, ) *OrganizationAccessHistoryIpAddress`

NewOrganizationAccessHistoryIpAddress instantiates a new OrganizationAccessHistoryIpAddress object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOrganizationAccessHistoryIpAddressWithDefaults

`func NewOrganizationAccessHistoryIpAddressWithDefaults() *OrganizationAccessHistoryIpAddress`

NewOrganizationAccessHistoryIpAddressWithDefaults instantiates a new OrganizationAccessHistoryIpAddress object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetIpAddress

`func (o *OrganizationAccessHistoryIpAddress) GetIpAddress() string`

GetIpAddress returns the IpAddress field if non-nil, zero value otherwise.

### GetIpAddressOk

`func (o *OrganizationAccessHistoryIpAddress) GetIpAddressOk() (*string, bool)`

GetIpAddressOk returns a tuple with the IpAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIpAddress

`func (o *OrganizationAccessHistoryIpAddress) SetIpAddress(v string)`

SetIpAddress sets IpAddress field to given value.

### HasIpAddress

`func (o *OrganizationAccessHistoryIpAddress) HasIpAddress() bool`

HasIpAddress returns a boolean if a field has been set.

### SetIpAddressNil

`func (o *OrganizationAccessHistoryIpAddress) SetIpAddressNil(b bool)`

 SetIpAddressNil sets the value for IpAddress to be an explicit nil

### UnsetIpAddress
`func (o *OrganizationAccessHistoryIpAddress) UnsetIpAddress()`

UnsetIpAddress ensures that no value is present for IpAddress, not even an explicit nil
### GetIpStatus

`func (o *OrganizationAccessHistoryIpAddress) GetIpStatus() AccessHistoryIpStatus`

GetIpStatus returns the IpStatus field if non-nil, zero value otherwise.

### GetIpStatusOk

`func (o *OrganizationAccessHistoryIpAddress) GetIpStatusOk() (*AccessHistoryIpStatus, bool)`

GetIpStatusOk returns a tuple with the IpStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIpStatus

`func (o *OrganizationAccessHistoryIpAddress) SetIpStatus(v AccessHistoryIpStatus)`

SetIpStatus sets IpStatus field to given value.


### GetRequestCount

`func (o *OrganizationAccessHistoryIpAddress) GetRequestCount() int64`

GetRequestCount returns the RequestCount field if non-nil, zero value otherwise.

### GetRequestCountOk

`func (o *OrganizationAccessHistoryIpAddress) GetRequestCountOk() (*int64, bool)`

GetRequestCountOk returns a tuple with the RequestCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestCount

`func (o *OrganizationAccessHistoryIpAddress) SetRequestCount(v int64)`

SetRequestCount sets RequestCount field to given value.


### GetFirstSeenAt

`func (o *OrganizationAccessHistoryIpAddress) GetFirstSeenAt() time.Time`

GetFirstSeenAt returns the FirstSeenAt field if non-nil, zero value otherwise.

### GetFirstSeenAtOk

`func (o *OrganizationAccessHistoryIpAddress) GetFirstSeenAtOk() (*time.Time, bool)`

GetFirstSeenAtOk returns a tuple with the FirstSeenAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstSeenAt

`func (o *OrganizationAccessHistoryIpAddress) SetFirstSeenAt(v time.Time)`

SetFirstSeenAt sets FirstSeenAt field to given value.


### GetLastSeenAt

`func (o *OrganizationAccessHistoryIpAddress) GetLastSeenAt() time.Time`

GetLastSeenAt returns the LastSeenAt field if non-nil, zero value otherwise.

### GetLastSeenAtOk

`func (o *OrganizationAccessHistoryIpAddress) GetLastSeenAtOk() (*time.Time, bool)`

GetLastSeenAtOk returns a tuple with the LastSeenAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastSeenAt

`func (o *OrganizationAccessHistoryIpAddress) SetLastSeenAt(v time.Time)`

SetLastSeenAt sets LastSeenAt field to given value.


### GetCredentialCount

`func (o *OrganizationAccessHistoryIpAddress) GetCredentialCount() int32`

GetCredentialCount returns the CredentialCount field if non-nil, zero value otherwise.

### GetCredentialCountOk

`func (o *OrganizationAccessHistoryIpAddress) GetCredentialCountOk() (*int32, bool)`

GetCredentialCountOk returns a tuple with the CredentialCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCredentialCount

`func (o *OrganizationAccessHistoryIpAddress) SetCredentialCount(v int32)`

SetCredentialCount sets CredentialCount field to given value.


### GetCredentials

`func (o *OrganizationAccessHistoryIpAddress) GetCredentials() []AccessHistoryCredential`

GetCredentials returns the Credentials field if non-nil, zero value otherwise.

### GetCredentialsOk

`func (o *OrganizationAccessHistoryIpAddress) GetCredentialsOk() (*[]AccessHistoryCredential, bool)`

GetCredentialsOk returns a tuple with the Credentials field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCredentials

`func (o *OrganizationAccessHistoryIpAddress) SetCredentials(v []AccessHistoryCredential)`

SetCredentials sets Credentials field to given value.


### GetClientFamilies

`func (o *OrganizationAccessHistoryIpAddress) GetClientFamilies() []AccessHistoryClientFamily`

GetClientFamilies returns the ClientFamilies field if non-nil, zero value otherwise.

### GetClientFamiliesOk

`func (o *OrganizationAccessHistoryIpAddress) GetClientFamiliesOk() (*[]AccessHistoryClientFamily, bool)`

GetClientFamiliesOk returns a tuple with the ClientFamilies field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientFamilies

`func (o *OrganizationAccessHistoryIpAddress) SetClientFamilies(v []AccessHistoryClientFamily)`

SetClientFamilies sets ClientFamilies field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


