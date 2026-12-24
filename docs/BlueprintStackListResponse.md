# BlueprintStackListResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Results** | [**[]BlueprintStackListItem**](BlueprintStackListItem.md) | The environment&#39;s stacks, in creation order. Empty when it has none. | 

## Methods

### NewBlueprintStackListResponse

`func NewBlueprintStackListResponse(results []BlueprintStackListItem, ) *BlueprintStackListResponse`

NewBlueprintStackListResponse instantiates a new BlueprintStackListResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBlueprintStackListResponseWithDefaults

`func NewBlueprintStackListResponseWithDefaults() *BlueprintStackListResponse`

NewBlueprintStackListResponseWithDefaults instantiates a new BlueprintStackListResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetResults

`func (o *BlueprintStackListResponse) GetResults() []BlueprintStackListItem`

GetResults returns the Results field if non-nil, zero value otherwise.

### GetResultsOk

`func (o *BlueprintStackListResponse) GetResultsOk() (*[]BlueprintStackListItem, bool)`

GetResultsOk returns a tuple with the Results field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResults

`func (o *BlueprintStackListResponse) SetResults(v []BlueprintStackListItem)`

SetResults sets Results field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


