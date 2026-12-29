# AdvancedSettingsProblemResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **string** | A URI that identifies the problem type. | [optional] 
**Title** | Pointer to **string** | A short summary of the problem. | [optional] 
**Status** | Pointer to **int32** | The HTTP status code. | [optional] 
**Detail** | Pointer to **string** | Why nothing was saved. Always present. | [optional] 
**Instance** | Pointer to **string** | The path of the request. | [optional] 
**Errors** | Pointer to [**[]AdvancedSettingsErrorResponse**](AdvancedSettingsErrorResponse.md) | The refused keys, sorted by key, the errors that concern no single key first. Absent for a refusal outside the advanced settings checks, and on a 503. | [optional] 

## Methods

### NewAdvancedSettingsProblemResponse

`func NewAdvancedSettingsProblemResponse() *AdvancedSettingsProblemResponse`

NewAdvancedSettingsProblemResponse instantiates a new AdvancedSettingsProblemResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdvancedSettingsProblemResponseWithDefaults

`func NewAdvancedSettingsProblemResponseWithDefaults() *AdvancedSettingsProblemResponse`

NewAdvancedSettingsProblemResponseWithDefaults instantiates a new AdvancedSettingsProblemResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *AdvancedSettingsProblemResponse) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *AdvancedSettingsProblemResponse) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *AdvancedSettingsProblemResponse) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *AdvancedSettingsProblemResponse) HasType() bool`

HasType returns a boolean if a field has been set.

### GetTitle

`func (o *AdvancedSettingsProblemResponse) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *AdvancedSettingsProblemResponse) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *AdvancedSettingsProblemResponse) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *AdvancedSettingsProblemResponse) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### GetStatus

`func (o *AdvancedSettingsProblemResponse) GetStatus() int32`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *AdvancedSettingsProblemResponse) GetStatusOk() (*int32, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *AdvancedSettingsProblemResponse) SetStatus(v int32)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *AdvancedSettingsProblemResponse) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetDetail

`func (o *AdvancedSettingsProblemResponse) GetDetail() string`

GetDetail returns the Detail field if non-nil, zero value otherwise.

### GetDetailOk

`func (o *AdvancedSettingsProblemResponse) GetDetailOk() (*string, bool)`

GetDetailOk returns a tuple with the Detail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetail

`func (o *AdvancedSettingsProblemResponse) SetDetail(v string)`

SetDetail sets Detail field to given value.

### HasDetail

`func (o *AdvancedSettingsProblemResponse) HasDetail() bool`

HasDetail returns a boolean if a field has been set.

### GetInstance

`func (o *AdvancedSettingsProblemResponse) GetInstance() string`

GetInstance returns the Instance field if non-nil, zero value otherwise.

### GetInstanceOk

`func (o *AdvancedSettingsProblemResponse) GetInstanceOk() (*string, bool)`

GetInstanceOk returns a tuple with the Instance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstance

`func (o *AdvancedSettingsProblemResponse) SetInstance(v string)`

SetInstance sets Instance field to given value.

### HasInstance

`func (o *AdvancedSettingsProblemResponse) HasInstance() bool`

HasInstance returns a boolean if a field has been set.

### GetErrors

`func (o *AdvancedSettingsProblemResponse) GetErrors() []AdvancedSettingsErrorResponse`

GetErrors returns the Errors field if non-nil, zero value otherwise.

### GetErrorsOk

`func (o *AdvancedSettingsProblemResponse) GetErrorsOk() (*[]AdvancedSettingsErrorResponse, bool)`

GetErrorsOk returns a tuple with the Errors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrors

`func (o *AdvancedSettingsProblemResponse) SetErrors(v []AdvancedSettingsErrorResponse)`

SetErrors sets Errors field to given value.

### HasErrors

`func (o *AdvancedSettingsProblemResponse) HasErrors() bool`

HasErrors returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


