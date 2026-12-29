# AdvancedSettingsConflictProblemResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **string** | A URI that identifies the problem type. | [optional] 
**Title** | Pointer to **string** | A short summary of the problem. | [optional] 
**Status** | Pointer to **int32** | The HTTP status code. | [optional] 
**Detail** | Pointer to **string** | Why nothing was saved. Always present. | [optional] 
**Instance** | Pointer to **string** | The path of the request. | [optional] 
**Conflicts** | Pointer to [**[]AdvancedSettingsConflictResponse**](AdvancedSettingsConflictResponse.md) | Every key of &#x60;expected&#x60; in conflict, sorted by key. | [optional] 

## Methods

### NewAdvancedSettingsConflictProblemResponse

`func NewAdvancedSettingsConflictProblemResponse() *AdvancedSettingsConflictProblemResponse`

NewAdvancedSettingsConflictProblemResponse instantiates a new AdvancedSettingsConflictProblemResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdvancedSettingsConflictProblemResponseWithDefaults

`func NewAdvancedSettingsConflictProblemResponseWithDefaults() *AdvancedSettingsConflictProblemResponse`

NewAdvancedSettingsConflictProblemResponseWithDefaults instantiates a new AdvancedSettingsConflictProblemResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *AdvancedSettingsConflictProblemResponse) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *AdvancedSettingsConflictProblemResponse) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *AdvancedSettingsConflictProblemResponse) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *AdvancedSettingsConflictProblemResponse) HasType() bool`

HasType returns a boolean if a field has been set.

### GetTitle

`func (o *AdvancedSettingsConflictProblemResponse) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *AdvancedSettingsConflictProblemResponse) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *AdvancedSettingsConflictProblemResponse) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *AdvancedSettingsConflictProblemResponse) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### GetStatus

`func (o *AdvancedSettingsConflictProblemResponse) GetStatus() int32`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *AdvancedSettingsConflictProblemResponse) GetStatusOk() (*int32, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *AdvancedSettingsConflictProblemResponse) SetStatus(v int32)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *AdvancedSettingsConflictProblemResponse) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetDetail

`func (o *AdvancedSettingsConflictProblemResponse) GetDetail() string`

GetDetail returns the Detail field if non-nil, zero value otherwise.

### GetDetailOk

`func (o *AdvancedSettingsConflictProblemResponse) GetDetailOk() (*string, bool)`

GetDetailOk returns a tuple with the Detail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetail

`func (o *AdvancedSettingsConflictProblemResponse) SetDetail(v string)`

SetDetail sets Detail field to given value.

### HasDetail

`func (o *AdvancedSettingsConflictProblemResponse) HasDetail() bool`

HasDetail returns a boolean if a field has been set.

### GetInstance

`func (o *AdvancedSettingsConflictProblemResponse) GetInstance() string`

GetInstance returns the Instance field if non-nil, zero value otherwise.

### GetInstanceOk

`func (o *AdvancedSettingsConflictProblemResponse) GetInstanceOk() (*string, bool)`

GetInstanceOk returns a tuple with the Instance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstance

`func (o *AdvancedSettingsConflictProblemResponse) SetInstance(v string)`

SetInstance sets Instance field to given value.

### HasInstance

`func (o *AdvancedSettingsConflictProblemResponse) HasInstance() bool`

HasInstance returns a boolean if a field has been set.

### GetConflicts

`func (o *AdvancedSettingsConflictProblemResponse) GetConflicts() []AdvancedSettingsConflictResponse`

GetConflicts returns the Conflicts field if non-nil, zero value otherwise.

### GetConflictsOk

`func (o *AdvancedSettingsConflictProblemResponse) GetConflictsOk() (*[]AdvancedSettingsConflictResponse, bool)`

GetConflictsOk returns a tuple with the Conflicts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConflicts

`func (o *AdvancedSettingsConflictProblemResponse) SetConflicts(v []AdvancedSettingsConflictResponse)`

SetConflicts sets Conflicts field to given value.

### HasConflicts

`func (o *AdvancedSettingsConflictProblemResponse) HasConflicts() bool`

HasConflicts returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


