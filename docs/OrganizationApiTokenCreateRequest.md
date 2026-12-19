# OrganizationApiTokenCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] 
**Scope** | Pointer to [**NullableOrganizationApiTokenScope**](OrganizationApiTokenScope.md) |  | [optional] 
**RoleId** | **NullableString** | the roleId provided by the \&quot;List organization custom roles\&quot; endpoint. | 
**AllowedCidrs** | Pointer to **[]string** | The client IP ranges the token works from, one IPv4 or IPv6 address or CIDR per entry. A request with the token from any other address is refused with 403 and the error code &#x60;IP_NOT_ALLOWED&#x60;. Empty or absent: the token works from any address. Qovery&#39;s API is reached over IPv4 only today, so an IPv6 range matches no request yet.  Set at creation only: no route changes them. To change them, create a new token and delete the old one.  The server keeps each entry as sent, with two exceptions: a bare address becomes a /32 or /128, and an IPv6 range is written in its canonical form (RFC 5952). It never masks a range: one with host bits set, such as &#x60;203.0.113.7/24&#x60;, is refused, and so is an entry that repeats an earlier one. It also refuses a &#x60;/0&#x60;; private, loopback, link-local, shared (CGNAT), unique local (ULA) and multicast ranges; and any range that holds one of Qovery&#39;s own egress addresses (&#x60;GET /api/ips&#x60;). A refused entry makes the request fail with 400, which lists every refused entry, and nothing is created.  When the request itself is made with a token that has ranges, every range must sit inside that token&#39;s ranges, and the new token gets that token&#39;s ranges when the request gives none.  Once organizations can set an IP allowlist of their own, a request with the token must come from an address both allow. | [optional] 

## Methods

### NewOrganizationApiTokenCreateRequest

`func NewOrganizationApiTokenCreateRequest(name string, roleId NullableString, ) *OrganizationApiTokenCreateRequest`

NewOrganizationApiTokenCreateRequest instantiates a new OrganizationApiTokenCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOrganizationApiTokenCreateRequestWithDefaults

`func NewOrganizationApiTokenCreateRequestWithDefaults() *OrganizationApiTokenCreateRequest`

NewOrganizationApiTokenCreateRequestWithDefaults instantiates a new OrganizationApiTokenCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *OrganizationApiTokenCreateRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *OrganizationApiTokenCreateRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *OrganizationApiTokenCreateRequest) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *OrganizationApiTokenCreateRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *OrganizationApiTokenCreateRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *OrganizationApiTokenCreateRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *OrganizationApiTokenCreateRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetScope

`func (o *OrganizationApiTokenCreateRequest) GetScope() OrganizationApiTokenScope`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *OrganizationApiTokenCreateRequest) GetScopeOk() (*OrganizationApiTokenScope, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *OrganizationApiTokenCreateRequest) SetScope(v OrganizationApiTokenScope)`

SetScope sets Scope field to given value.

### HasScope

`func (o *OrganizationApiTokenCreateRequest) HasScope() bool`

HasScope returns a boolean if a field has been set.

### SetScopeNil

`func (o *OrganizationApiTokenCreateRequest) SetScopeNil(b bool)`

 SetScopeNil sets the value for Scope to be an explicit nil

### UnsetScope
`func (o *OrganizationApiTokenCreateRequest) UnsetScope()`

UnsetScope ensures that no value is present for Scope, not even an explicit nil
### GetRoleId

`func (o *OrganizationApiTokenCreateRequest) GetRoleId() string`

GetRoleId returns the RoleId field if non-nil, zero value otherwise.

### GetRoleIdOk

`func (o *OrganizationApiTokenCreateRequest) GetRoleIdOk() (*string, bool)`

GetRoleIdOk returns a tuple with the RoleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoleId

`func (o *OrganizationApiTokenCreateRequest) SetRoleId(v string)`

SetRoleId sets RoleId field to given value.


### SetRoleIdNil

`func (o *OrganizationApiTokenCreateRequest) SetRoleIdNil(b bool)`

 SetRoleIdNil sets the value for RoleId to be an explicit nil

### UnsetRoleId
`func (o *OrganizationApiTokenCreateRequest) UnsetRoleId()`

UnsetRoleId ensures that no value is present for RoleId, not even an explicit nil
### GetAllowedCidrs

`func (o *OrganizationApiTokenCreateRequest) GetAllowedCidrs() []string`

GetAllowedCidrs returns the AllowedCidrs field if non-nil, zero value otherwise.

### GetAllowedCidrsOk

`func (o *OrganizationApiTokenCreateRequest) GetAllowedCidrsOk() (*[]string, bool)`

GetAllowedCidrsOk returns a tuple with the AllowedCidrs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowedCidrs

`func (o *OrganizationApiTokenCreateRequest) SetAllowedCidrs(v []string)`

SetAllowedCidrs sets AllowedCidrs field to given value.

### HasAllowedCidrs

`func (o *OrganizationApiTokenCreateRequest) HasAllowedCidrs() bool`

HasAllowedCidrs returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


