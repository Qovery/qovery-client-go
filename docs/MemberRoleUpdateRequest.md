# MemberRoleUpdateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**UserId** | **string** | specify the git provider user id | 
**RoleId** | Pointer to **string** | Deprecated, use &#x60;role_ids&#x60;. Gives the member this single role, as &#x60;role_ids&#x60; does with one item. Send exactly one of &#x60;role_id&#x60; and &#x60;role_ids&#x60;. | [optional] 
**RoleIds** | Pointer to **[]string** | The roles the member holds in the organization from now on. They replace every role the member had. Send exactly one of &#x60;role_id&#x60; and &#x60;role_ids&#x60;: sending both or none is a 400. Between 1 and 10 roles, each at most once, an unknown role is a 404. The organization owner cannot be given roles: that is a 400. | [optional] 

## Methods

### NewMemberRoleUpdateRequest

`func NewMemberRoleUpdateRequest(userId string, ) *MemberRoleUpdateRequest`

NewMemberRoleUpdateRequest instantiates a new MemberRoleUpdateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMemberRoleUpdateRequestWithDefaults

`func NewMemberRoleUpdateRequestWithDefaults() *MemberRoleUpdateRequest`

NewMemberRoleUpdateRequestWithDefaults instantiates a new MemberRoleUpdateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUserId

`func (o *MemberRoleUpdateRequest) GetUserId() string`

GetUserId returns the UserId field if non-nil, zero value otherwise.

### GetUserIdOk

`func (o *MemberRoleUpdateRequest) GetUserIdOk() (*string, bool)`

GetUserIdOk returns a tuple with the UserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserId

`func (o *MemberRoleUpdateRequest) SetUserId(v string)`

SetUserId sets UserId field to given value.


### GetRoleId

`func (o *MemberRoleUpdateRequest) GetRoleId() string`

GetRoleId returns the RoleId field if non-nil, zero value otherwise.

### GetRoleIdOk

`func (o *MemberRoleUpdateRequest) GetRoleIdOk() (*string, bool)`

GetRoleIdOk returns a tuple with the RoleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoleId

`func (o *MemberRoleUpdateRequest) SetRoleId(v string)`

SetRoleId sets RoleId field to given value.

### HasRoleId

`func (o *MemberRoleUpdateRequest) HasRoleId() bool`

HasRoleId returns a boolean if a field has been set.

### GetRoleIds

`func (o *MemberRoleUpdateRequest) GetRoleIds() []string`

GetRoleIds returns the RoleIds field if non-nil, zero value otherwise.

### GetRoleIdsOk

`func (o *MemberRoleUpdateRequest) GetRoleIdsOk() (*[]string, bool)`

GetRoleIdsOk returns a tuple with the RoleIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoleIds

`func (o *MemberRoleUpdateRequest) SetRoleIds(v []string)`

SetRoleIds sets RoleIds field to given value.

### HasRoleIds

`func (o *MemberRoleUpdateRequest) HasRoleIds() bool`

HasRoleIds returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


