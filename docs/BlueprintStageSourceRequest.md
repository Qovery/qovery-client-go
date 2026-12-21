# BlueprintStageSourceRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Stage** | **string** | The stage name in the stack&#39;s manifest. | 
**Build** | [**BuildSource**](BuildSource.md) | The Build whose image the stage publishes, and the tag it follows. - &#x60;BuildSource&#x60;&#39;s rules apply as for an application: the Build is in the environment&#39;s project and the environment is on the Build&#39;s home cluster. The caller needs read access to the Build: an unknown Build, a Build of another project and a Build the caller can&#39;t read get the same 400. - &#x60;tag&#x60; must be &#x60;latest&#x60;: the stage publishes the image its Build produces in the same deployment. A pinned tag returns 400, naming the stage and the tag. - A stack can&#39;t be created in a production environment, which refuses &#x60;latest&#x60;: that returns 400. An environment that holds a stack can&#39;t be made a production environment either. - A Build that uses the service catalog&#39;s Git token returns 400. - The stage publishes one folder of the Build&#39;s image into the stack&#39;s bucket. The folder is a stack input in &#x60;variables&#x60;: an absolute path in the image, never &#x60;/&#x60;, with no &#x60;..&#x60;. - The Build gets nothing from the stack: no stack output and no cloud credentials. - Nothing here holds a token, a value or a variable: the Git settings and build variables are set on the Build through the Build API.  | 

## Methods

### NewBlueprintStageSourceRequest

`func NewBlueprintStageSourceRequest(stage string, build BuildSource, ) *BlueprintStageSourceRequest`

NewBlueprintStageSourceRequest instantiates a new BlueprintStageSourceRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBlueprintStageSourceRequestWithDefaults

`func NewBlueprintStageSourceRequestWithDefaults() *BlueprintStageSourceRequest`

NewBlueprintStageSourceRequestWithDefaults instantiates a new BlueprintStageSourceRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStage

`func (o *BlueprintStageSourceRequest) GetStage() string`

GetStage returns the Stage field if non-nil, zero value otherwise.

### GetStageOk

`func (o *BlueprintStageSourceRequest) GetStageOk() (*string, bool)`

GetStageOk returns a tuple with the Stage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStage

`func (o *BlueprintStageSourceRequest) SetStage(v string)`

SetStage sets Stage field to given value.


### GetBuild

`func (o *BlueprintStageSourceRequest) GetBuild() BuildSource`

GetBuild returns the Build field if non-nil, zero value otherwise.

### GetBuildOk

`func (o *BlueprintStageSourceRequest) GetBuildOk() (*BuildSource, bool)`

GetBuildOk returns a tuple with the Build field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBuild

`func (o *BlueprintStageSourceRequest) SetBuild(v BuildSource)`

SetBuild sets Build field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


