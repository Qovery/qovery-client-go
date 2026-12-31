# OrganizationAnomalyPaginatedResponseList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Page** | **float32** |  | 
**PageSize** | **float32** |  | 
**Results** | [**[]OrganizationAnomalyResponse**](OrganizationAnomalyResponse.md) | The anomalies of the page, newest first. | 

## Methods

### NewOrganizationAnomalyPaginatedResponseList

`func NewOrganizationAnomalyPaginatedResponseList(page float32, pageSize float32, results []OrganizationAnomalyResponse, ) *OrganizationAnomalyPaginatedResponseList`

NewOrganizationAnomalyPaginatedResponseList instantiates a new OrganizationAnomalyPaginatedResponseList object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOrganizationAnomalyPaginatedResponseListWithDefaults

`func NewOrganizationAnomalyPaginatedResponseListWithDefaults() *OrganizationAnomalyPaginatedResponseList`

NewOrganizationAnomalyPaginatedResponseListWithDefaults instantiates a new OrganizationAnomalyPaginatedResponseList object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPage

`func (o *OrganizationAnomalyPaginatedResponseList) GetPage() float32`

GetPage returns the Page field if non-nil, zero value otherwise.

### GetPageOk

`func (o *OrganizationAnomalyPaginatedResponseList) GetPageOk() (*float32, bool)`

GetPageOk returns a tuple with the Page field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPage

`func (o *OrganizationAnomalyPaginatedResponseList) SetPage(v float32)`

SetPage sets Page field to given value.


### GetPageSize

`func (o *OrganizationAnomalyPaginatedResponseList) GetPageSize() float32`

GetPageSize returns the PageSize field if non-nil, zero value otherwise.

### GetPageSizeOk

`func (o *OrganizationAnomalyPaginatedResponseList) GetPageSizeOk() (*float32, bool)`

GetPageSizeOk returns a tuple with the PageSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPageSize

`func (o *OrganizationAnomalyPaginatedResponseList) SetPageSize(v float32)`

SetPageSize sets PageSize field to given value.


### GetResults

`func (o *OrganizationAnomalyPaginatedResponseList) GetResults() []OrganizationAnomalyResponse`

GetResults returns the Results field if non-nil, zero value otherwise.

### GetResultsOk

`func (o *OrganizationAnomalyPaginatedResponseList) GetResultsOk() (*[]OrganizationAnomalyResponse, bool)`

GetResultsOk returns a tuple with the Results field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResults

`func (o *OrganizationAnomalyPaginatedResponseList) SetResults(v []OrganizationAnomalyResponse)`

SetResults sets Results field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


