# BuildSource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BuildId** | **string** | id of the Build, a service of kind &#x60;BUILD&#x60;. | 
**Tag** | **string** | &#x60;latest&#x60;, or a pinned tag. - &#x60;latest&#x60; resolves to the Build&#39;s last image recorded by Qovery. - A pinned tag must be in the Build&#39;s history, else 400. - A service of a production environment accepts only a pinned tag: &#x60;latest&#x60; returns 400. This is checked when the source is set and again at each deployment, so the deployment of a service left on &#x60;latest&#x60; in an environment that became production, or was cloned into one, is refused.  | 

## Methods

### NewBuildSource

`func NewBuildSource(buildId string, tag string, ) *BuildSource`

NewBuildSource instantiates a new BuildSource object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBuildSourceWithDefaults

`func NewBuildSourceWithDefaults() *BuildSource`

NewBuildSourceWithDefaults instantiates a new BuildSource object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBuildId

`func (o *BuildSource) GetBuildId() string`

GetBuildId returns the BuildId field if non-nil, zero value otherwise.

### GetBuildIdOk

`func (o *BuildSource) GetBuildIdOk() (*string, bool)`

GetBuildIdOk returns a tuple with the BuildId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuildId

`func (o *BuildSource) SetBuildId(v string)`

SetBuildId sets BuildId field to given value.


### GetTag

`func (o *BuildSource) GetTag() string`

GetTag returns the Tag field if non-nil, zero value otherwise.

### GetTagOk

`func (o *BuildSource) GetTagOk() (*string, bool)`

GetTagOk returns a tuple with the Tag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTag

`func (o *BuildSource) SetTag(v string)`

SetTag sets Tag field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


