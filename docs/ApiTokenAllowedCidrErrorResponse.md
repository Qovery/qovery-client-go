# ApiTokenAllowedCidrErrorResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Index** | **int32** | Position of the entry in the request&#39;s &#x60;allowed_cidrs&#x60;, from 0. | 
**Value** | **string** | The entry as sent. | 
**Reason** | **string** | Why the entry is refused: - &#x60;INVALID_FORMAT&#x60;: not an IPv4 or IPv6 address or CIDR, a range with host bits set (such as &#x60;203.0.113.7/24&#x60;), or an entry that repeats an earlier one. - &#x60;ALL_ADDRESSES&#x60;: a &#x60;/0&#x60;, which would leave the token unrestricted. - &#x60;NON_PUBLIC_RANGE&#x60;: a private, loopback, link-local, shared (CGNAT), unique local (ULA) or multicast range. - &#x60;QOVERY_EGRESS_RANGE&#x60;: the range holds one of Qovery&#39;s own egress addresses (&#x60;GET /api/ips&#x60;). - &#x60;OUTSIDE_CREATOR_RANGES&#x60;: the request is made with a token that has ranges, and the entry is not inside them.  New reasons can appear: do not reject an unknown value. | 

## Methods

### NewApiTokenAllowedCidrErrorResponse

`func NewApiTokenAllowedCidrErrorResponse(index int32, value string, reason string, ) *ApiTokenAllowedCidrErrorResponse`

NewApiTokenAllowedCidrErrorResponse instantiates a new ApiTokenAllowedCidrErrorResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApiTokenAllowedCidrErrorResponseWithDefaults

`func NewApiTokenAllowedCidrErrorResponseWithDefaults() *ApiTokenAllowedCidrErrorResponse`

NewApiTokenAllowedCidrErrorResponseWithDefaults instantiates a new ApiTokenAllowedCidrErrorResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetIndex

`func (o *ApiTokenAllowedCidrErrorResponse) GetIndex() int32`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *ApiTokenAllowedCidrErrorResponse) GetIndexOk() (*int32, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *ApiTokenAllowedCidrErrorResponse) SetIndex(v int32)`

SetIndex sets Index field to given value.


### GetValue

`func (o *ApiTokenAllowedCidrErrorResponse) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *ApiTokenAllowedCidrErrorResponse) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *ApiTokenAllowedCidrErrorResponse) SetValue(v string)`

SetValue sets Value field to given value.


### GetReason

`func (o *ApiTokenAllowedCidrErrorResponse) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *ApiTokenAllowedCidrErrorResponse) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *ApiTokenAllowedCidrErrorResponse) SetReason(v string)`

SetReason sets Reason field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


