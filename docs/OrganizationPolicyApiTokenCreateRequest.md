# OrganizationPolicyApiTokenCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] 
**OpaPolicy** | **string** | Open Policy Agent (rego) rule definitions, without a &#x60;package&#x60; declaration: Qovery prepends a per-token package so that one token&#39;s rules cannot authorize another&#39;s. The policy must define an &#x60;allow&#x60; rule, and the request is denied unless it evaluates to true. | 
**RoleId** | Pointer to **NullableString** | The organization role the token acts as: a default role id or a custom role id from the \&quot;List organization custom roles\&quot; endpoint. The role bounds what the token may do once its policy has allowed a request, so effective access is the intersection of the two, and a request the role does not permit is refused with 403. Omit it, or send null, for the organization admin role. The Owner role is refused. The role cannot be changed after creation. | [optional] 
**ExpiresAt** | Pointer to **NullableTime** |  | [optional] 
**AllowedCidrs** | Pointer to **[]string** | The client IP ranges the token works from, one IPv4 or IPv6 address or CIDR per entry. A request with the token from any other address is refused with 403 and the error code &#x60;IP_NOT_ALLOWED&#x60;. Empty or absent: the token works from any address. Qovery&#39;s API is reached over IPv4 only today, so an IPv6 range matches no request yet.  Set at creation only: no route changes them. To change them, create a new token and delete the old one.  The server keeps each entry as sent, with two exceptions: a bare address becomes a /32 or /128, and an IPv6 range is written in its canonical form (RFC 5952). It never masks a range: one with host bits set, such as &#x60;203.0.113.7/24&#x60;, is refused, and so is an entry that repeats an earlier one. It also refuses a &#x60;/0&#x60;; private, loopback, link-local, shared (CGNAT), unique local (ULA) and multicast ranges; and any range that holds one of Qovery&#39;s own egress addresses (&#x60;GET /api/ips&#x60;). A refused entry makes the request fail with 400, which lists every refused entry, and nothing is created.  When the request itself is made with a token that has ranges, every range must sit inside that token&#39;s ranges, and the new token gets that token&#39;s ranges when the request gives none.  Once organizations can set an IP allowlist of their own, a request with the token must come from an address both allow. | [optional] 

## Methods

### NewOrganizationPolicyApiTokenCreateRequest

`func NewOrganizationPolicyApiTokenCreateRequest(name string, opaPolicy string, ) *OrganizationPolicyApiTokenCreateRequest`

NewOrganizationPolicyApiTokenCreateRequest instantiates a new OrganizationPolicyApiTokenCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOrganizationPolicyApiTokenCreateRequestWithDefaults

`func NewOrganizationPolicyApiTokenCreateRequestWithDefaults() *OrganizationPolicyApiTokenCreateRequest`

NewOrganizationPolicyApiTokenCreateRequestWithDefaults instantiates a new OrganizationPolicyApiTokenCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *OrganizationPolicyApiTokenCreateRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *OrganizationPolicyApiTokenCreateRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *OrganizationPolicyApiTokenCreateRequest) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *OrganizationPolicyApiTokenCreateRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *OrganizationPolicyApiTokenCreateRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *OrganizationPolicyApiTokenCreateRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *OrganizationPolicyApiTokenCreateRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetOpaPolicy

`func (o *OrganizationPolicyApiTokenCreateRequest) GetOpaPolicy() string`

GetOpaPolicy returns the OpaPolicy field if non-nil, zero value otherwise.

### GetOpaPolicyOk

`func (o *OrganizationPolicyApiTokenCreateRequest) GetOpaPolicyOk() (*string, bool)`

GetOpaPolicyOk returns a tuple with the OpaPolicy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOpaPolicy

`func (o *OrganizationPolicyApiTokenCreateRequest) SetOpaPolicy(v string)`

SetOpaPolicy sets OpaPolicy field to given value.


### GetRoleId

`func (o *OrganizationPolicyApiTokenCreateRequest) GetRoleId() string`

GetRoleId returns the RoleId field if non-nil, zero value otherwise.

### GetRoleIdOk

`func (o *OrganizationPolicyApiTokenCreateRequest) GetRoleIdOk() (*string, bool)`

GetRoleIdOk returns a tuple with the RoleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoleId

`func (o *OrganizationPolicyApiTokenCreateRequest) SetRoleId(v string)`

SetRoleId sets RoleId field to given value.

### HasRoleId

`func (o *OrganizationPolicyApiTokenCreateRequest) HasRoleId() bool`

HasRoleId returns a boolean if a field has been set.

### SetRoleIdNil

`func (o *OrganizationPolicyApiTokenCreateRequest) SetRoleIdNil(b bool)`

 SetRoleIdNil sets the value for RoleId to be an explicit nil

### UnsetRoleId
`func (o *OrganizationPolicyApiTokenCreateRequest) UnsetRoleId()`

UnsetRoleId ensures that no value is present for RoleId, not even an explicit nil
### GetExpiresAt

`func (o *OrganizationPolicyApiTokenCreateRequest) GetExpiresAt() time.Time`

GetExpiresAt returns the ExpiresAt field if non-nil, zero value otherwise.

### GetExpiresAtOk

`func (o *OrganizationPolicyApiTokenCreateRequest) GetExpiresAtOk() (*time.Time, bool)`

GetExpiresAtOk returns a tuple with the ExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresAt

`func (o *OrganizationPolicyApiTokenCreateRequest) SetExpiresAt(v time.Time)`

SetExpiresAt sets ExpiresAt field to given value.

### HasExpiresAt

`func (o *OrganizationPolicyApiTokenCreateRequest) HasExpiresAt() bool`

HasExpiresAt returns a boolean if a field has been set.

### SetExpiresAtNil

`func (o *OrganizationPolicyApiTokenCreateRequest) SetExpiresAtNil(b bool)`

 SetExpiresAtNil sets the value for ExpiresAt to be an explicit nil

### UnsetExpiresAt
`func (o *OrganizationPolicyApiTokenCreateRequest) UnsetExpiresAt()`

UnsetExpiresAt ensures that no value is present for ExpiresAt, not even an explicit nil
### GetAllowedCidrs

`func (o *OrganizationPolicyApiTokenCreateRequest) GetAllowedCidrs() []string`

GetAllowedCidrs returns the AllowedCidrs field if non-nil, zero value otherwise.

### GetAllowedCidrsOk

`func (o *OrganizationPolicyApiTokenCreateRequest) GetAllowedCidrsOk() (*[]string, bool)`

GetAllowedCidrsOk returns a tuple with the AllowedCidrs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowedCidrs

`func (o *OrganizationPolicyApiTokenCreateRequest) SetAllowedCidrs(v []string)`

SetAllowedCidrs sets AllowedCidrs field to given value.

### HasAllowedCidrs

`func (o *OrganizationPolicyApiTokenCreateRequest) HasAllowedCidrs() bool`

HasAllowedCidrs returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


