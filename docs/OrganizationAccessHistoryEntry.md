# OrganizationAccessHistoryEntry

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Credential** | Pointer to [**NullableOrganizationAccessHistoryEntryCredential**](OrganizationAccessHistoryEntryCredential.md) |  | [optional] 
**IpAddress** | Pointer to **NullableString** | The IPv4 or IPv6 address the requests came from, in canonical form (IPv6 as in RFC 5952: lowercase, zeros compressed; an IPv4-mapped IPv6 address as its IPv4 address). Null unless &#x60;ip_status&#x60; is &#x60;RESOLVED&#x60;. | [optional] 
**IpStatus** | [**AccessHistoryIpStatus**](AccessHistoryIpStatus.md) |  | 
**ClientFamily** | Pointer to [**NullableAccessHistoryClientFamily**](AccessHistoryClientFamily.md) | The client that made the requests. Null for Qovery staff and on overflow rows. | [optional] 
**HourStart** | **time.Time** | Start of the clock hour the row counts, in UTC, on the hour. | 
**FirstSeenAt** | **time.Time** | Time of the first request the row counts, in UTC, within its hour. | 
**LastSeenAt** | **time.Time** | Time of the last request the row counts, in UTC, within its hour. | 
**RequestCount** | **int64** | How many requests the row counts. Approximate: a retried write can count some requests twice, and a server that stops abruptly loses up to its last 30 seconds. During an incident whole periods can be missing, so the history can count fewer requests than were made. | 
**Overflow** | **bool** | True on an overflow row, whose &#x60;ip_status&#x60; is &#x60;OVER_CAP&#x60;: it counts the requests past the hour&#39;s limit of distinct IP addresses and clients. | 

## Methods

### NewOrganizationAccessHistoryEntry

`func NewOrganizationAccessHistoryEntry(ipStatus AccessHistoryIpStatus, hourStart time.Time, firstSeenAt time.Time, lastSeenAt time.Time, requestCount int64, overflow bool, ) *OrganizationAccessHistoryEntry`

NewOrganizationAccessHistoryEntry instantiates a new OrganizationAccessHistoryEntry object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOrganizationAccessHistoryEntryWithDefaults

`func NewOrganizationAccessHistoryEntryWithDefaults() *OrganizationAccessHistoryEntry`

NewOrganizationAccessHistoryEntryWithDefaults instantiates a new OrganizationAccessHistoryEntry object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCredential

`func (o *OrganizationAccessHistoryEntry) GetCredential() OrganizationAccessHistoryEntryCredential`

GetCredential returns the Credential field if non-nil, zero value otherwise.

### GetCredentialOk

`func (o *OrganizationAccessHistoryEntry) GetCredentialOk() (*OrganizationAccessHistoryEntryCredential, bool)`

GetCredentialOk returns a tuple with the Credential field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCredential

`func (o *OrganizationAccessHistoryEntry) SetCredential(v OrganizationAccessHistoryEntryCredential)`

SetCredential sets Credential field to given value.

### HasCredential

`func (o *OrganizationAccessHistoryEntry) HasCredential() bool`

HasCredential returns a boolean if a field has been set.

### SetCredentialNil

`func (o *OrganizationAccessHistoryEntry) SetCredentialNil(b bool)`

 SetCredentialNil sets the value for Credential to be an explicit nil

### UnsetCredential
`func (o *OrganizationAccessHistoryEntry) UnsetCredential()`

UnsetCredential ensures that no value is present for Credential, not even an explicit nil
### GetIpAddress

`func (o *OrganizationAccessHistoryEntry) GetIpAddress() string`

GetIpAddress returns the IpAddress field if non-nil, zero value otherwise.

### GetIpAddressOk

`func (o *OrganizationAccessHistoryEntry) GetIpAddressOk() (*string, bool)`

GetIpAddressOk returns a tuple with the IpAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIpAddress

`func (o *OrganizationAccessHistoryEntry) SetIpAddress(v string)`

SetIpAddress sets IpAddress field to given value.

### HasIpAddress

`func (o *OrganizationAccessHistoryEntry) HasIpAddress() bool`

HasIpAddress returns a boolean if a field has been set.

### SetIpAddressNil

`func (o *OrganizationAccessHistoryEntry) SetIpAddressNil(b bool)`

 SetIpAddressNil sets the value for IpAddress to be an explicit nil

### UnsetIpAddress
`func (o *OrganizationAccessHistoryEntry) UnsetIpAddress()`

UnsetIpAddress ensures that no value is present for IpAddress, not even an explicit nil
### GetIpStatus

`func (o *OrganizationAccessHistoryEntry) GetIpStatus() AccessHistoryIpStatus`

GetIpStatus returns the IpStatus field if non-nil, zero value otherwise.

### GetIpStatusOk

`func (o *OrganizationAccessHistoryEntry) GetIpStatusOk() (*AccessHistoryIpStatus, bool)`

GetIpStatusOk returns a tuple with the IpStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIpStatus

`func (o *OrganizationAccessHistoryEntry) SetIpStatus(v AccessHistoryIpStatus)`

SetIpStatus sets IpStatus field to given value.


### GetClientFamily

`func (o *OrganizationAccessHistoryEntry) GetClientFamily() AccessHistoryClientFamily`

GetClientFamily returns the ClientFamily field if non-nil, zero value otherwise.

### GetClientFamilyOk

`func (o *OrganizationAccessHistoryEntry) GetClientFamilyOk() (*AccessHistoryClientFamily, bool)`

GetClientFamilyOk returns a tuple with the ClientFamily field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientFamily

`func (o *OrganizationAccessHistoryEntry) SetClientFamily(v AccessHistoryClientFamily)`

SetClientFamily sets ClientFamily field to given value.

### HasClientFamily

`func (o *OrganizationAccessHistoryEntry) HasClientFamily() bool`

HasClientFamily returns a boolean if a field has been set.

### SetClientFamilyNil

`func (o *OrganizationAccessHistoryEntry) SetClientFamilyNil(b bool)`

 SetClientFamilyNil sets the value for ClientFamily to be an explicit nil

### UnsetClientFamily
`func (o *OrganizationAccessHistoryEntry) UnsetClientFamily()`

UnsetClientFamily ensures that no value is present for ClientFamily, not even an explicit nil
### GetHourStart

`func (o *OrganizationAccessHistoryEntry) GetHourStart() time.Time`

GetHourStart returns the HourStart field if non-nil, zero value otherwise.

### GetHourStartOk

`func (o *OrganizationAccessHistoryEntry) GetHourStartOk() (*time.Time, bool)`

GetHourStartOk returns a tuple with the HourStart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHourStart

`func (o *OrganizationAccessHistoryEntry) SetHourStart(v time.Time)`

SetHourStart sets HourStart field to given value.


### GetFirstSeenAt

`func (o *OrganizationAccessHistoryEntry) GetFirstSeenAt() time.Time`

GetFirstSeenAt returns the FirstSeenAt field if non-nil, zero value otherwise.

### GetFirstSeenAtOk

`func (o *OrganizationAccessHistoryEntry) GetFirstSeenAtOk() (*time.Time, bool)`

GetFirstSeenAtOk returns a tuple with the FirstSeenAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstSeenAt

`func (o *OrganizationAccessHistoryEntry) SetFirstSeenAt(v time.Time)`

SetFirstSeenAt sets FirstSeenAt field to given value.


### GetLastSeenAt

`func (o *OrganizationAccessHistoryEntry) GetLastSeenAt() time.Time`

GetLastSeenAt returns the LastSeenAt field if non-nil, zero value otherwise.

### GetLastSeenAtOk

`func (o *OrganizationAccessHistoryEntry) GetLastSeenAtOk() (*time.Time, bool)`

GetLastSeenAtOk returns a tuple with the LastSeenAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastSeenAt

`func (o *OrganizationAccessHistoryEntry) SetLastSeenAt(v time.Time)`

SetLastSeenAt sets LastSeenAt field to given value.


### GetRequestCount

`func (o *OrganizationAccessHistoryEntry) GetRequestCount() int64`

GetRequestCount returns the RequestCount field if non-nil, zero value otherwise.

### GetRequestCountOk

`func (o *OrganizationAccessHistoryEntry) GetRequestCountOk() (*int64, bool)`

GetRequestCountOk returns a tuple with the RequestCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestCount

`func (o *OrganizationAccessHistoryEntry) SetRequestCount(v int64)`

SetRequestCount sets RequestCount field to given value.


### GetOverflow

`func (o *OrganizationAccessHistoryEntry) GetOverflow() bool`

GetOverflow returns the Overflow field if non-nil, zero value otherwise.

### GetOverflowOk

`func (o *OrganizationAccessHistoryEntry) GetOverflowOk() (*bool, bool)`

GetOverflowOk returns a tuple with the Overflow field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOverflow

`func (o *OrganizationAccessHistoryEntry) SetOverflow(v bool)`

SetOverflow sets Overflow field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


