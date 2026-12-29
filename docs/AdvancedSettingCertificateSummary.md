# AdvancedSettingCertificateSummary

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Set** | Pointer to **bool** | Whether the cluster has a custom certificate. | [optional] 
**Readable** | Pointer to **bool** | False when no certificate is set or its chain can&#39;t be read: &#x60;names&#x60; is then empty and &#x60;expires_at&#x60; null. | [optional] 
**Names** | Pointer to **[]string** | The leaf&#39;s DNS names, or its common name when it has none. At most 20 names of at most 253 characters each. | [optional] 
**ExpiresAt** | Pointer to **NullableTime** | When the leaf expires. Null when &#x60;readable&#x60; is false. | [optional] 

## Methods

### NewAdvancedSettingCertificateSummary

`func NewAdvancedSettingCertificateSummary() *AdvancedSettingCertificateSummary`

NewAdvancedSettingCertificateSummary instantiates a new AdvancedSettingCertificateSummary object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdvancedSettingCertificateSummaryWithDefaults

`func NewAdvancedSettingCertificateSummaryWithDefaults() *AdvancedSettingCertificateSummary`

NewAdvancedSettingCertificateSummaryWithDefaults instantiates a new AdvancedSettingCertificateSummary object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSet

`func (o *AdvancedSettingCertificateSummary) GetSet() bool`

GetSet returns the Set field if non-nil, zero value otherwise.

### GetSetOk

`func (o *AdvancedSettingCertificateSummary) GetSetOk() (*bool, bool)`

GetSetOk returns a tuple with the Set field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSet

`func (o *AdvancedSettingCertificateSummary) SetSet(v bool)`

SetSet sets Set field to given value.

### HasSet

`func (o *AdvancedSettingCertificateSummary) HasSet() bool`

HasSet returns a boolean if a field has been set.

### GetReadable

`func (o *AdvancedSettingCertificateSummary) GetReadable() bool`

GetReadable returns the Readable field if non-nil, zero value otherwise.

### GetReadableOk

`func (o *AdvancedSettingCertificateSummary) GetReadableOk() (*bool, bool)`

GetReadableOk returns a tuple with the Readable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReadable

`func (o *AdvancedSettingCertificateSummary) SetReadable(v bool)`

SetReadable sets Readable field to given value.

### HasReadable

`func (o *AdvancedSettingCertificateSummary) HasReadable() bool`

HasReadable returns a boolean if a field has been set.

### GetNames

`func (o *AdvancedSettingCertificateSummary) GetNames() []string`

GetNames returns the Names field if non-nil, zero value otherwise.

### GetNamesOk

`func (o *AdvancedSettingCertificateSummary) GetNamesOk() (*[]string, bool)`

GetNamesOk returns a tuple with the Names field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNames

`func (o *AdvancedSettingCertificateSummary) SetNames(v []string)`

SetNames sets Names field to given value.

### HasNames

`func (o *AdvancedSettingCertificateSummary) HasNames() bool`

HasNames returns a boolean if a field has been set.

### GetExpiresAt

`func (o *AdvancedSettingCertificateSummary) GetExpiresAt() time.Time`

GetExpiresAt returns the ExpiresAt field if non-nil, zero value otherwise.

### GetExpiresAtOk

`func (o *AdvancedSettingCertificateSummary) GetExpiresAtOk() (*time.Time, bool)`

GetExpiresAtOk returns a tuple with the ExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresAt

`func (o *AdvancedSettingCertificateSummary) SetExpiresAt(v time.Time)`

SetExpiresAt sets ExpiresAt field to given value.

### HasExpiresAt

`func (o *AdvancedSettingCertificateSummary) HasExpiresAt() bool`

HasExpiresAt returns a boolean if a field has been set.

### SetExpiresAtNil

`func (o *AdvancedSettingCertificateSummary) SetExpiresAtNil(b bool)`

 SetExpiresAtNil sets the value for ExpiresAt to be an explicit nil

### UnsetExpiresAt
`func (o *AdvancedSettingCertificateSummary) UnsetExpiresAt()`

UnsetExpiresAt ensures that no value is present for ExpiresAt, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


