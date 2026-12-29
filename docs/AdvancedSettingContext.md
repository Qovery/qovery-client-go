# AdvancedSettingContext

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | **string** | The setting&#39;s key, as in the settings schema and the definitions. | 
**Default** | Pointer to **interface{}** | A cluster&#39;s only: this cluster&#39;s default where the definitions give none or another one, or where &#x60;default_uncertain&#x60; is true. It is the value the cluster got at its creation. Can be a boolean, a number, a text, a list, an object or null: null where the definitions&#39; &#x60;default&#x60; applies. | [optional] 
**DefaultUncertain** | Pointer to **NullableBool** | A cluster&#39;s only, set with &#x60;default&#x60;: true when this default changed over time, so an older cluster may have got another value than &#x60;default&#x60;. Null when &#x60;default&#x60; is null. | [optional] 
**InheritedValue** | Pointer to **interface{}** | The cluster&#39;s value of the key, which the service gets at its next deploy while &#x60;follows_cluster&#x60; is true. Only on the gateway timeout and retry keys an application, a container or a Helm service can leave to its cluster (the definitions&#39; &#x60;inherits_from&#x60;): never another value of the cluster. Can be a boolean, a number, a text, a list, an object or null: null when the cluster leaves the key to the gateway&#39;s own default, or when &#x60;inherited_unknown_reason&#x60; says why it can&#39;t be told. | [optional] 
**InheritedFrom** | Pointer to **NullableString** | The name of the cluster &#x60;inherited_value&#x60; comes from. Null when the cluster can&#39;t be read. | [optional] 
**InheritedUnknownReason** | Pointer to **NullableString** | Why the cluster&#39;s value can&#39;t be told, as a sentence to show: the cluster&#39;s value is managed outside Qovery, or the cluster can&#39;t be read right now. Null when the value is known. | [optional] 
**FollowsCluster** | Pointer to **NullableBool** | On the keys a service can leave to its cluster: true while the service leaves the key unset (null, 0 for an HTTP timeout, or a blank text for a list), so the cluster&#39;s value applies at the next deploy. Null on every other key. | [optional] 
**Editable** | Pointer to **bool** | Whether the value can be changed. On a service, whether the caller may change it, as PATCH checks it: MANAGER role on the project, and for the nginx snippet keys ADMIN role on the project and on the cluster. On a cluster, false while a lock of the definitions holds (after the first deployment, for example) or while the key is managed outside Qovery on this cluster, with &#x60;locked_reason&#x60;. | [optional] 
**LockedReason** | Pointer to **NullableString** | A cluster&#39;s only: why the key is locked, as a sentence to show. With &#x60;editable&#x60; true, the value can be replaced but not cleared. | [optional] 
**Supported** | Pointer to **bool** | A cluster&#39;s only. False when the key doesn&#39;t apply to this cluster, as &#x60;unsupported_reason&#x60; says. | [optional] 
**UnsupportedReason** | Pointer to **NullableString** | A cluster&#39;s only: why the key doesn&#39;t apply to this cluster, as a sentence to show (\&quot;Only on clusters with Karpenter.\&quot;). | [optional] 
**UnsupportedChoices** | Pointer to [**[]AdvancedSettingUnsupportedChoice**](AdvancedSettingUnsupportedChoice.md) | A cluster&#39;s only. The values of the key a save refuses on this cluster, each with the reason. | [optional] 
**UnmetRequirements** | Pointer to [**[]AdvancedSettingUnmetRequirement**](AdvancedSettingUnmetRequirement.md) | A cluster&#39;s only. Where the key applies, what must be set first for it to take effect. | [optional] 
**LastChange** | Pointer to [**NullableAdvancedSettingContextLastChange**](AdvancedSettingContextLastChange.md) |  | [optional] 
**Certificate** | Pointer to [**NullableAdvancedSettingContextCertificate**](AdvancedSettingContextCertificate.md) |  | [optional] 

## Methods

### NewAdvancedSettingContext

`func NewAdvancedSettingContext(key string, ) *AdvancedSettingContext`

NewAdvancedSettingContext instantiates a new AdvancedSettingContext object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdvancedSettingContextWithDefaults

`func NewAdvancedSettingContextWithDefaults() *AdvancedSettingContext`

NewAdvancedSettingContextWithDefaults instantiates a new AdvancedSettingContext object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *AdvancedSettingContext) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *AdvancedSettingContext) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *AdvancedSettingContext) SetKey(v string)`

SetKey sets Key field to given value.


### GetDefault

`func (o *AdvancedSettingContext) GetDefault() interface{}`

GetDefault returns the Default field if non-nil, zero value otherwise.

### GetDefaultOk

`func (o *AdvancedSettingContext) GetDefaultOk() (*interface{}, bool)`

GetDefaultOk returns a tuple with the Default field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefault

`func (o *AdvancedSettingContext) SetDefault(v interface{})`

SetDefault sets Default field to given value.

### HasDefault

`func (o *AdvancedSettingContext) HasDefault() bool`

HasDefault returns a boolean if a field has been set.

### SetDefaultNil

`func (o *AdvancedSettingContext) SetDefaultNil(b bool)`

 SetDefaultNil sets the value for Default to be an explicit nil

### UnsetDefault
`func (o *AdvancedSettingContext) UnsetDefault()`

UnsetDefault ensures that no value is present for Default, not even an explicit nil
### GetDefaultUncertain

`func (o *AdvancedSettingContext) GetDefaultUncertain() bool`

GetDefaultUncertain returns the DefaultUncertain field if non-nil, zero value otherwise.

### GetDefaultUncertainOk

`func (o *AdvancedSettingContext) GetDefaultUncertainOk() (*bool, bool)`

GetDefaultUncertainOk returns a tuple with the DefaultUncertain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultUncertain

`func (o *AdvancedSettingContext) SetDefaultUncertain(v bool)`

SetDefaultUncertain sets DefaultUncertain field to given value.

### HasDefaultUncertain

`func (o *AdvancedSettingContext) HasDefaultUncertain() bool`

HasDefaultUncertain returns a boolean if a field has been set.

### SetDefaultUncertainNil

`func (o *AdvancedSettingContext) SetDefaultUncertainNil(b bool)`

 SetDefaultUncertainNil sets the value for DefaultUncertain to be an explicit nil

### UnsetDefaultUncertain
`func (o *AdvancedSettingContext) UnsetDefaultUncertain()`

UnsetDefaultUncertain ensures that no value is present for DefaultUncertain, not even an explicit nil
### GetInheritedValue

`func (o *AdvancedSettingContext) GetInheritedValue() interface{}`

GetInheritedValue returns the InheritedValue field if non-nil, zero value otherwise.

### GetInheritedValueOk

`func (o *AdvancedSettingContext) GetInheritedValueOk() (*interface{}, bool)`

GetInheritedValueOk returns a tuple with the InheritedValue field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInheritedValue

`func (o *AdvancedSettingContext) SetInheritedValue(v interface{})`

SetInheritedValue sets InheritedValue field to given value.

### HasInheritedValue

`func (o *AdvancedSettingContext) HasInheritedValue() bool`

HasInheritedValue returns a boolean if a field has been set.

### SetInheritedValueNil

`func (o *AdvancedSettingContext) SetInheritedValueNil(b bool)`

 SetInheritedValueNil sets the value for InheritedValue to be an explicit nil

### UnsetInheritedValue
`func (o *AdvancedSettingContext) UnsetInheritedValue()`

UnsetInheritedValue ensures that no value is present for InheritedValue, not even an explicit nil
### GetInheritedFrom

`func (o *AdvancedSettingContext) GetInheritedFrom() string`

GetInheritedFrom returns the InheritedFrom field if non-nil, zero value otherwise.

### GetInheritedFromOk

`func (o *AdvancedSettingContext) GetInheritedFromOk() (*string, bool)`

GetInheritedFromOk returns a tuple with the InheritedFrom field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInheritedFrom

`func (o *AdvancedSettingContext) SetInheritedFrom(v string)`

SetInheritedFrom sets InheritedFrom field to given value.

### HasInheritedFrom

`func (o *AdvancedSettingContext) HasInheritedFrom() bool`

HasInheritedFrom returns a boolean if a field has been set.

### SetInheritedFromNil

`func (o *AdvancedSettingContext) SetInheritedFromNil(b bool)`

 SetInheritedFromNil sets the value for InheritedFrom to be an explicit nil

### UnsetInheritedFrom
`func (o *AdvancedSettingContext) UnsetInheritedFrom()`

UnsetInheritedFrom ensures that no value is present for InheritedFrom, not even an explicit nil
### GetInheritedUnknownReason

`func (o *AdvancedSettingContext) GetInheritedUnknownReason() string`

GetInheritedUnknownReason returns the InheritedUnknownReason field if non-nil, zero value otherwise.

### GetInheritedUnknownReasonOk

`func (o *AdvancedSettingContext) GetInheritedUnknownReasonOk() (*string, bool)`

GetInheritedUnknownReasonOk returns a tuple with the InheritedUnknownReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInheritedUnknownReason

`func (o *AdvancedSettingContext) SetInheritedUnknownReason(v string)`

SetInheritedUnknownReason sets InheritedUnknownReason field to given value.

### HasInheritedUnknownReason

`func (o *AdvancedSettingContext) HasInheritedUnknownReason() bool`

HasInheritedUnknownReason returns a boolean if a field has been set.

### SetInheritedUnknownReasonNil

`func (o *AdvancedSettingContext) SetInheritedUnknownReasonNil(b bool)`

 SetInheritedUnknownReasonNil sets the value for InheritedUnknownReason to be an explicit nil

### UnsetInheritedUnknownReason
`func (o *AdvancedSettingContext) UnsetInheritedUnknownReason()`

UnsetInheritedUnknownReason ensures that no value is present for InheritedUnknownReason, not even an explicit nil
### GetFollowsCluster

`func (o *AdvancedSettingContext) GetFollowsCluster() bool`

GetFollowsCluster returns the FollowsCluster field if non-nil, zero value otherwise.

### GetFollowsClusterOk

`func (o *AdvancedSettingContext) GetFollowsClusterOk() (*bool, bool)`

GetFollowsClusterOk returns a tuple with the FollowsCluster field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFollowsCluster

`func (o *AdvancedSettingContext) SetFollowsCluster(v bool)`

SetFollowsCluster sets FollowsCluster field to given value.

### HasFollowsCluster

`func (o *AdvancedSettingContext) HasFollowsCluster() bool`

HasFollowsCluster returns a boolean if a field has been set.

### SetFollowsClusterNil

`func (o *AdvancedSettingContext) SetFollowsClusterNil(b bool)`

 SetFollowsClusterNil sets the value for FollowsCluster to be an explicit nil

### UnsetFollowsCluster
`func (o *AdvancedSettingContext) UnsetFollowsCluster()`

UnsetFollowsCluster ensures that no value is present for FollowsCluster, not even an explicit nil
### GetEditable

`func (o *AdvancedSettingContext) GetEditable() bool`

GetEditable returns the Editable field if non-nil, zero value otherwise.

### GetEditableOk

`func (o *AdvancedSettingContext) GetEditableOk() (*bool, bool)`

GetEditableOk returns a tuple with the Editable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEditable

`func (o *AdvancedSettingContext) SetEditable(v bool)`

SetEditable sets Editable field to given value.

### HasEditable

`func (o *AdvancedSettingContext) HasEditable() bool`

HasEditable returns a boolean if a field has been set.

### GetLockedReason

`func (o *AdvancedSettingContext) GetLockedReason() string`

GetLockedReason returns the LockedReason field if non-nil, zero value otherwise.

### GetLockedReasonOk

`func (o *AdvancedSettingContext) GetLockedReasonOk() (*string, bool)`

GetLockedReasonOk returns a tuple with the LockedReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLockedReason

`func (o *AdvancedSettingContext) SetLockedReason(v string)`

SetLockedReason sets LockedReason field to given value.

### HasLockedReason

`func (o *AdvancedSettingContext) HasLockedReason() bool`

HasLockedReason returns a boolean if a field has been set.

### SetLockedReasonNil

`func (o *AdvancedSettingContext) SetLockedReasonNil(b bool)`

 SetLockedReasonNil sets the value for LockedReason to be an explicit nil

### UnsetLockedReason
`func (o *AdvancedSettingContext) UnsetLockedReason()`

UnsetLockedReason ensures that no value is present for LockedReason, not even an explicit nil
### GetSupported

`func (o *AdvancedSettingContext) GetSupported() bool`

GetSupported returns the Supported field if non-nil, zero value otherwise.

### GetSupportedOk

`func (o *AdvancedSettingContext) GetSupportedOk() (*bool, bool)`

GetSupportedOk returns a tuple with the Supported field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSupported

`func (o *AdvancedSettingContext) SetSupported(v bool)`

SetSupported sets Supported field to given value.

### HasSupported

`func (o *AdvancedSettingContext) HasSupported() bool`

HasSupported returns a boolean if a field has been set.

### GetUnsupportedReason

`func (o *AdvancedSettingContext) GetUnsupportedReason() string`

GetUnsupportedReason returns the UnsupportedReason field if non-nil, zero value otherwise.

### GetUnsupportedReasonOk

`func (o *AdvancedSettingContext) GetUnsupportedReasonOk() (*string, bool)`

GetUnsupportedReasonOk returns a tuple with the UnsupportedReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnsupportedReason

`func (o *AdvancedSettingContext) SetUnsupportedReason(v string)`

SetUnsupportedReason sets UnsupportedReason field to given value.

### HasUnsupportedReason

`func (o *AdvancedSettingContext) HasUnsupportedReason() bool`

HasUnsupportedReason returns a boolean if a field has been set.

### SetUnsupportedReasonNil

`func (o *AdvancedSettingContext) SetUnsupportedReasonNil(b bool)`

 SetUnsupportedReasonNil sets the value for UnsupportedReason to be an explicit nil

### UnsetUnsupportedReason
`func (o *AdvancedSettingContext) UnsetUnsupportedReason()`

UnsetUnsupportedReason ensures that no value is present for UnsupportedReason, not even an explicit nil
### GetUnsupportedChoices

`func (o *AdvancedSettingContext) GetUnsupportedChoices() []AdvancedSettingUnsupportedChoice`

GetUnsupportedChoices returns the UnsupportedChoices field if non-nil, zero value otherwise.

### GetUnsupportedChoicesOk

`func (o *AdvancedSettingContext) GetUnsupportedChoicesOk() (*[]AdvancedSettingUnsupportedChoice, bool)`

GetUnsupportedChoicesOk returns a tuple with the UnsupportedChoices field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnsupportedChoices

`func (o *AdvancedSettingContext) SetUnsupportedChoices(v []AdvancedSettingUnsupportedChoice)`

SetUnsupportedChoices sets UnsupportedChoices field to given value.

### HasUnsupportedChoices

`func (o *AdvancedSettingContext) HasUnsupportedChoices() bool`

HasUnsupportedChoices returns a boolean if a field has been set.

### GetUnmetRequirements

`func (o *AdvancedSettingContext) GetUnmetRequirements() []AdvancedSettingUnmetRequirement`

GetUnmetRequirements returns the UnmetRequirements field if non-nil, zero value otherwise.

### GetUnmetRequirementsOk

`func (o *AdvancedSettingContext) GetUnmetRequirementsOk() (*[]AdvancedSettingUnmetRequirement, bool)`

GetUnmetRequirementsOk returns a tuple with the UnmetRequirements field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnmetRequirements

`func (o *AdvancedSettingContext) SetUnmetRequirements(v []AdvancedSettingUnmetRequirement)`

SetUnmetRequirements sets UnmetRequirements field to given value.

### HasUnmetRequirements

`func (o *AdvancedSettingContext) HasUnmetRequirements() bool`

HasUnmetRequirements returns a boolean if a field has been set.

### GetLastChange

`func (o *AdvancedSettingContext) GetLastChange() AdvancedSettingContextLastChange`

GetLastChange returns the LastChange field if non-nil, zero value otherwise.

### GetLastChangeOk

`func (o *AdvancedSettingContext) GetLastChangeOk() (*AdvancedSettingContextLastChange, bool)`

GetLastChangeOk returns a tuple with the LastChange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastChange

`func (o *AdvancedSettingContext) SetLastChange(v AdvancedSettingContextLastChange)`

SetLastChange sets LastChange field to given value.

### HasLastChange

`func (o *AdvancedSettingContext) HasLastChange() bool`

HasLastChange returns a boolean if a field has been set.

### SetLastChangeNil

`func (o *AdvancedSettingContext) SetLastChangeNil(b bool)`

 SetLastChangeNil sets the value for LastChange to be an explicit nil

### UnsetLastChange
`func (o *AdvancedSettingContext) UnsetLastChange()`

UnsetLastChange ensures that no value is present for LastChange, not even an explicit nil
### GetCertificate

`func (o *AdvancedSettingContext) GetCertificate() AdvancedSettingContextCertificate`

GetCertificate returns the Certificate field if non-nil, zero value otherwise.

### GetCertificateOk

`func (o *AdvancedSettingContext) GetCertificateOk() (*AdvancedSettingContextCertificate, bool)`

GetCertificateOk returns a tuple with the Certificate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCertificate

`func (o *AdvancedSettingContext) SetCertificate(v AdvancedSettingContextCertificate)`

SetCertificate sets Certificate field to given value.

### HasCertificate

`func (o *AdvancedSettingContext) HasCertificate() bool`

HasCertificate returns a boolean if a field has been set.

### SetCertificateNil

`func (o *AdvancedSettingContext) SetCertificateNil(b bool)`

 SetCertificateNil sets the value for Certificate to be an explicit nil

### UnsetCertificate
`func (o *AdvancedSettingContext) UnsetCertificate()`

UnsetCertificate ensures that no value is present for Certificate, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


