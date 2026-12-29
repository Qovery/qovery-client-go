# ServiceAdvancedSettingDefinition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | **string** | The setting&#39;s key, as in the advanced settings of the services that have it, for example &#x60;network.gateway_api.http_request_timeout_seconds&#x60;. | 
**Label** | Pointer to **string** | Short name to show, for example \&quot;Request timeout\&quot;. | [optional] 
**Summary** | Pointer to **string** | One or two sentences on what the setting does. Can be empty. | [optional] 
**Details** | Pointer to **string** | The longer explanation, in plain text, with a blank line between paragraphs. Can be empty. | [optional] 
**UseCase** | Pointer to **string** | When to change the setting. Can be empty. | [optional] 
**Category** | Pointer to **string** | The &#x60;id&#x60; of its category in &#x60;categories&#x60;. Today &#x60;traffic&#x60;, &#x60;reliability&#x60;, &#x60;resources_and_security&#x60;, &#x60;build&#x60; or &#x60;nginx_legacy&#x60;; more values can appear. | [optional] 
**Topic** | Pointer to **string** | The &#x60;id&#x60; of its topic, one of the &#x60;topics&#x60; of its category, for example &#x60;timeouts_and_retries&#x60;; more values can appear. | [optional] 
**Position** | Pointer to **int32** | Its place in the order to show the settings, from 1. | [optional] 
**Kind** | Pointer to **string** | The field to draw, which can differ from how the value is stored (&#x60;stored_as&#x60;). Today &#x60;TOGGLE&#x60;, &#x60;CHOICE&#x60;, &#x60;MULTI_CHOICE&#x60;, &#x60;NUMBER&#x60;, &#x60;DURATION&#x60;, &#x60;PERCENT&#x60; (a fraction from 0 to 1: 0.8 is 80 %), &#x60;TEXT&#x60;, &#x60;LONG_TEXT&#x60;, &#x60;IP_LIST&#x60;, &#x60;TEXT_LIST&#x60;, &#x60;STATUS_CODES&#x60;, &#x60;KEY_VALUE&#x60;, &#x60;COMMAND&#x60;, &#x60;CERTIFICATE&#x60; or &#x60;CERTIFICATE_LIST&#x60;; more values can appear. A client that doesn&#39;t know a kind can draw the field from &#x60;stored_as&#x60;. | [optional] 
**StoredAs** | Pointer to **string** | The value&#39;s shape on the wire, as the advanced settings routes, the CLI and Terraform send it. Today &#x60;BOOLEAN&#x60;, &#x60;BOOLEAN_TEXT&#x60; (a text holding one of the two &#x60;boolean_texts&#x60;), &#x60;NUMBER&#x60;, &#x60;TEXT&#x60;, &#x60;TEXT_LIST&#x60;, &#x60;NUMBER_LIST&#x60;, &#x60;COMMA_TEXT&#x60; (one text of comma-separated values), &#x60;MAP&#x60; (an object of texts), &#x60;OBJECT&#x60; or &#x60;OBJECT_LIST&#x60;; more values can appear. | [optional] 
**BooleanTexts** | Pointer to [**NullableClusterAdvancedSettingDefinitionBooleanTexts**](ClusterAdvancedSettingDefinitionBooleanTexts.md) |  | [optional] 
**Unit** | Pointer to **NullableString** | The unit of a number. Today &#x60;seconds&#x60;, &#x60;days&#x60;, &#x60;weeks&#x60;, &#x60;mCPU&#x60;, &#x60;MiB&#x60;, &#x60;GiB&#x60; or &#x60;percent&#x60; (a whole number: 80 is 80 %); more values can appear. Null when the value has no unit. | [optional] 
**Min** | Pointer to **NullableFloat32** | The smallest value the API accepts; on a list, for each entry. Null when the API checks no minimum. It holds on every service type of &#x60;service_types&#x60;, and one of them may check a stricter one. | [optional] 
**Max** | Pointer to **NullableFloat32** | The largest value the API accepts; on a list, for each entry. Null when the API checks no maximum. It holds on every service type of &#x60;service_types&#x60;, and one of them may check a stricter one. | [optional] 
**MaxItems** | Pointer to **NullableInt32** | The most entries a list setting accepts. Null when the API checks no limit. | [optional] 
**Pattern** | Pointer to **NullableString** | The Java regular expression the API matches a non-empty value against; on a list, each entry. Null when the API checks none. | [optional] 
**Default** | Pointer to **interface{}** | The default that every service type of &#x60;service_types&#x60; shares: a boolean, a number, a text, a list, an object or null. Null when the types&#39; defaults differ, when the shared default is null (unset), or when Qovery sets the value per cluster. Read a service&#39;s default in &#x60;default_by_type&#x60; instead. | [optional] 
**DefaultByType** | Pointer to **map[string]interface{}** | The default of each service type of &#x60;service_types&#x60;, by type (&#x60;APPLICATION&#x60;, &#x60;CONTAINER&#x60;, &#x60;HELM&#x60;, &#x60;CRON_JOB&#x60;, &#x60;LIFECYCLE_JOB&#x60;, &#x60;TERRAFORM&#x60;). Each value can be a boolean, a number, a text, a list, an object or null (unset by default). Empty when Qovery sets the value per cluster, as &#x60;when_unset&#x60; says. | [optional] 
**CanBeUnset** | Pointer to **bool** | Whether the setting accepts null, which leaves it unset (see &#x60;when_unset&#x60;). | [optional] 
**WhenUnset** | Pointer to **string** | What happens while the setting is null, or what Qovery picks when it sets the value per cluster. Can be empty. | [optional] 
**WhenEmpty** | Pointer to **string** | What an empty text or an empty list means. Can be empty. | [optional] 
**WhenZero** | Pointer to **string** | What 0 means, for example \&quot;No limit\&quot;. Can be empty. | [optional] 
**SpecialValues** | Pointer to [**[]AdvancedSettingSpecialValue**](AdvancedSettingSpecialValue.md) | Values with a meaning of their own, such as -1 for \&quot;No limit\&quot;. | [optional] 
**Choices** | Pointer to [**[]AdvancedSettingChoice**](AdvancedSettingChoice.md) | The values to offer, in the order to show them; on a list setting, each choice is one entry. Unless &#x60;accepts_other_values&#x60; is true, the API accepts no other value. Empty when the setting has no choices. | [optional] 
**AcceptsOtherValues** | Pointer to **bool** | True when &#x60;choices&#x60; are only suggestions, and other values are accepted too. | [optional] 
**CommonValues** | Pointer to [**[]AdvancedSettingCommonValue**](AdvancedSettingCommonValue.md) | Values people often pick, each with a short explanation, such as 60 for \&quot;Most web apps\&quot;. | [optional] 
**MostChosen** | Pointer to **interface{}** | The value most people pick, when it is known: a boolean, a number, a text, a list or an object. Null when it is not known. | [optional] 
**PopularRank** | Pointer to **NullableInt32** | From 1 to 10 for the settings people change most, 1 being the most. Null for the others. | [optional] 
**SearchWords** | Pointer to **[]string** | Words and error codes people type to find the setting, such as &#x60;504&#x60; or &#x60;timeout&#x60;. | [optional] 
**Requires** | Pointer to [**[]AdvancedSettingRequirement**](AdvancedSettingRequirement.md) | What other settings, of the same service or of its cluster, must hold while this one holds a value (on, set, not empty). The API refuses a change that breaks it. | [optional] 
**ConflictsWith** | Pointer to **[]string** | Keys of the service settings that can&#39;t be used at the same time as this one. The API refuses a change that uses both. | [optional] 
**ServiceTypes** | Pointer to **[]string** | The service types that have the setting. Today &#x60;APPLICATION&#x60;, &#x60;CONTAINER&#x60;, &#x60;HELM&#x60;, &#x60;CRON_JOB&#x60;, &#x60;LIFECYCLE_JOB&#x60; or &#x60;TERRAFORM&#x60;; more values can appear. A cron job and a lifecycle job both keep their settings in the job&#39;s advanced settings. | [optional] 
**InheritsFrom** | Pointer to **NullableString** | The key of the cluster advanced setting whose value a service gets while it leaves this one unset, for example &#x60;envoy.gateway_api.http_request_timeout_seconds&#x60;. Null when there is none. | [optional] 
**Impact** | Pointer to [**[]AdvancedSettingImpact**](AdvancedSettingImpact.md) | What changing the setting causes, each with the sentence to show. Empty when it causes nothing to warn about. | [optional] 
**Locked** | Pointer to [**NullableClusterAdvancedSettingDefinitionLocked**](ClusterAdvancedSettingDefinitionLocked.md) |  | [optional] 
**SecretFields** | Pointer to **[]string** | The fields of the value that hold a secret: a client masks them, and never shows or logs them. Empty on every service setting today. | [optional] 
**ShownElsewhere** | Pointer to **NullableString** | Where else the Console edits the setting. Today &#x60;BUILD_SETTINGS&#x60;, the build settings of the service; more values can appear. Null when it is edited with the other advanced settings only. | [optional] 
**DocsUrl** | Pointer to **NullableString** | A link to the setting&#39;s page on a Qovery documentation site. Null when there is none. | [optional] 
**Legacy** | Pointer to **bool** | True for a setting of the NGINX ingress, which Envoy Gateway replaces. | [optional] 

## Methods

### NewServiceAdvancedSettingDefinition

`func NewServiceAdvancedSettingDefinition(key string, ) *ServiceAdvancedSettingDefinition`

NewServiceAdvancedSettingDefinition instantiates a new ServiceAdvancedSettingDefinition object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServiceAdvancedSettingDefinitionWithDefaults

`func NewServiceAdvancedSettingDefinitionWithDefaults() *ServiceAdvancedSettingDefinition`

NewServiceAdvancedSettingDefinitionWithDefaults instantiates a new ServiceAdvancedSettingDefinition object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *ServiceAdvancedSettingDefinition) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *ServiceAdvancedSettingDefinition) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *ServiceAdvancedSettingDefinition) SetKey(v string)`

SetKey sets Key field to given value.


### GetLabel

`func (o *ServiceAdvancedSettingDefinition) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *ServiceAdvancedSettingDefinition) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *ServiceAdvancedSettingDefinition) SetLabel(v string)`

SetLabel sets Label field to given value.

### HasLabel

`func (o *ServiceAdvancedSettingDefinition) HasLabel() bool`

HasLabel returns a boolean if a field has been set.

### GetSummary

`func (o *ServiceAdvancedSettingDefinition) GetSummary() string`

GetSummary returns the Summary field if non-nil, zero value otherwise.

### GetSummaryOk

`func (o *ServiceAdvancedSettingDefinition) GetSummaryOk() (*string, bool)`

GetSummaryOk returns a tuple with the Summary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSummary

`func (o *ServiceAdvancedSettingDefinition) SetSummary(v string)`

SetSummary sets Summary field to given value.

### HasSummary

`func (o *ServiceAdvancedSettingDefinition) HasSummary() bool`

HasSummary returns a boolean if a field has been set.

### GetDetails

`func (o *ServiceAdvancedSettingDefinition) GetDetails() string`

GetDetails returns the Details field if non-nil, zero value otherwise.

### GetDetailsOk

`func (o *ServiceAdvancedSettingDefinition) GetDetailsOk() (*string, bool)`

GetDetailsOk returns a tuple with the Details field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetails

`func (o *ServiceAdvancedSettingDefinition) SetDetails(v string)`

SetDetails sets Details field to given value.

### HasDetails

`func (o *ServiceAdvancedSettingDefinition) HasDetails() bool`

HasDetails returns a boolean if a field has been set.

### GetUseCase

`func (o *ServiceAdvancedSettingDefinition) GetUseCase() string`

GetUseCase returns the UseCase field if non-nil, zero value otherwise.

### GetUseCaseOk

`func (o *ServiceAdvancedSettingDefinition) GetUseCaseOk() (*string, bool)`

GetUseCaseOk returns a tuple with the UseCase field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseCase

`func (o *ServiceAdvancedSettingDefinition) SetUseCase(v string)`

SetUseCase sets UseCase field to given value.

### HasUseCase

`func (o *ServiceAdvancedSettingDefinition) HasUseCase() bool`

HasUseCase returns a boolean if a field has been set.

### GetCategory

`func (o *ServiceAdvancedSettingDefinition) GetCategory() string`

GetCategory returns the Category field if non-nil, zero value otherwise.

### GetCategoryOk

`func (o *ServiceAdvancedSettingDefinition) GetCategoryOk() (*string, bool)`

GetCategoryOk returns a tuple with the Category field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategory

`func (o *ServiceAdvancedSettingDefinition) SetCategory(v string)`

SetCategory sets Category field to given value.

### HasCategory

`func (o *ServiceAdvancedSettingDefinition) HasCategory() bool`

HasCategory returns a boolean if a field has been set.

### GetTopic

`func (o *ServiceAdvancedSettingDefinition) GetTopic() string`

GetTopic returns the Topic field if non-nil, zero value otherwise.

### GetTopicOk

`func (o *ServiceAdvancedSettingDefinition) GetTopicOk() (*string, bool)`

GetTopicOk returns a tuple with the Topic field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTopic

`func (o *ServiceAdvancedSettingDefinition) SetTopic(v string)`

SetTopic sets Topic field to given value.

### HasTopic

`func (o *ServiceAdvancedSettingDefinition) HasTopic() bool`

HasTopic returns a boolean if a field has been set.

### GetPosition

`func (o *ServiceAdvancedSettingDefinition) GetPosition() int32`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *ServiceAdvancedSettingDefinition) GetPositionOk() (*int32, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *ServiceAdvancedSettingDefinition) SetPosition(v int32)`

SetPosition sets Position field to given value.

### HasPosition

`func (o *ServiceAdvancedSettingDefinition) HasPosition() bool`

HasPosition returns a boolean if a field has been set.

### GetKind

`func (o *ServiceAdvancedSettingDefinition) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *ServiceAdvancedSettingDefinition) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *ServiceAdvancedSettingDefinition) SetKind(v string)`

SetKind sets Kind field to given value.

### HasKind

`func (o *ServiceAdvancedSettingDefinition) HasKind() bool`

HasKind returns a boolean if a field has been set.

### GetStoredAs

`func (o *ServiceAdvancedSettingDefinition) GetStoredAs() string`

GetStoredAs returns the StoredAs field if non-nil, zero value otherwise.

### GetStoredAsOk

`func (o *ServiceAdvancedSettingDefinition) GetStoredAsOk() (*string, bool)`

GetStoredAsOk returns a tuple with the StoredAs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStoredAs

`func (o *ServiceAdvancedSettingDefinition) SetStoredAs(v string)`

SetStoredAs sets StoredAs field to given value.

### HasStoredAs

`func (o *ServiceAdvancedSettingDefinition) HasStoredAs() bool`

HasStoredAs returns a boolean if a field has been set.

### GetBooleanTexts

`func (o *ServiceAdvancedSettingDefinition) GetBooleanTexts() ClusterAdvancedSettingDefinitionBooleanTexts`

GetBooleanTexts returns the BooleanTexts field if non-nil, zero value otherwise.

### GetBooleanTextsOk

`func (o *ServiceAdvancedSettingDefinition) GetBooleanTextsOk() (*ClusterAdvancedSettingDefinitionBooleanTexts, bool)`

GetBooleanTextsOk returns a tuple with the BooleanTexts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBooleanTexts

`func (o *ServiceAdvancedSettingDefinition) SetBooleanTexts(v ClusterAdvancedSettingDefinitionBooleanTexts)`

SetBooleanTexts sets BooleanTexts field to given value.

### HasBooleanTexts

`func (o *ServiceAdvancedSettingDefinition) HasBooleanTexts() bool`

HasBooleanTexts returns a boolean if a field has been set.

### SetBooleanTextsNil

`func (o *ServiceAdvancedSettingDefinition) SetBooleanTextsNil(b bool)`

 SetBooleanTextsNil sets the value for BooleanTexts to be an explicit nil

### UnsetBooleanTexts
`func (o *ServiceAdvancedSettingDefinition) UnsetBooleanTexts()`

UnsetBooleanTexts ensures that no value is present for BooleanTexts, not even an explicit nil
### GetUnit

`func (o *ServiceAdvancedSettingDefinition) GetUnit() string`

GetUnit returns the Unit field if non-nil, zero value otherwise.

### GetUnitOk

`func (o *ServiceAdvancedSettingDefinition) GetUnitOk() (*string, bool)`

GetUnitOk returns a tuple with the Unit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnit

`func (o *ServiceAdvancedSettingDefinition) SetUnit(v string)`

SetUnit sets Unit field to given value.

### HasUnit

`func (o *ServiceAdvancedSettingDefinition) HasUnit() bool`

HasUnit returns a boolean if a field has been set.

### SetUnitNil

`func (o *ServiceAdvancedSettingDefinition) SetUnitNil(b bool)`

 SetUnitNil sets the value for Unit to be an explicit nil

### UnsetUnit
`func (o *ServiceAdvancedSettingDefinition) UnsetUnit()`

UnsetUnit ensures that no value is present for Unit, not even an explicit nil
### GetMin

`func (o *ServiceAdvancedSettingDefinition) GetMin() float32`

GetMin returns the Min field if non-nil, zero value otherwise.

### GetMinOk

`func (o *ServiceAdvancedSettingDefinition) GetMinOk() (*float32, bool)`

GetMinOk returns a tuple with the Min field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMin

`func (o *ServiceAdvancedSettingDefinition) SetMin(v float32)`

SetMin sets Min field to given value.

### HasMin

`func (o *ServiceAdvancedSettingDefinition) HasMin() bool`

HasMin returns a boolean if a field has been set.

### SetMinNil

`func (o *ServiceAdvancedSettingDefinition) SetMinNil(b bool)`

 SetMinNil sets the value for Min to be an explicit nil

### UnsetMin
`func (o *ServiceAdvancedSettingDefinition) UnsetMin()`

UnsetMin ensures that no value is present for Min, not even an explicit nil
### GetMax

`func (o *ServiceAdvancedSettingDefinition) GetMax() float32`

GetMax returns the Max field if non-nil, zero value otherwise.

### GetMaxOk

`func (o *ServiceAdvancedSettingDefinition) GetMaxOk() (*float32, bool)`

GetMaxOk returns a tuple with the Max field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMax

`func (o *ServiceAdvancedSettingDefinition) SetMax(v float32)`

SetMax sets Max field to given value.

### HasMax

`func (o *ServiceAdvancedSettingDefinition) HasMax() bool`

HasMax returns a boolean if a field has been set.

### SetMaxNil

`func (o *ServiceAdvancedSettingDefinition) SetMaxNil(b bool)`

 SetMaxNil sets the value for Max to be an explicit nil

### UnsetMax
`func (o *ServiceAdvancedSettingDefinition) UnsetMax()`

UnsetMax ensures that no value is present for Max, not even an explicit nil
### GetMaxItems

`func (o *ServiceAdvancedSettingDefinition) GetMaxItems() int32`

GetMaxItems returns the MaxItems field if non-nil, zero value otherwise.

### GetMaxItemsOk

`func (o *ServiceAdvancedSettingDefinition) GetMaxItemsOk() (*int32, bool)`

GetMaxItemsOk returns a tuple with the MaxItems field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxItems

`func (o *ServiceAdvancedSettingDefinition) SetMaxItems(v int32)`

SetMaxItems sets MaxItems field to given value.

### HasMaxItems

`func (o *ServiceAdvancedSettingDefinition) HasMaxItems() bool`

HasMaxItems returns a boolean if a field has been set.

### SetMaxItemsNil

`func (o *ServiceAdvancedSettingDefinition) SetMaxItemsNil(b bool)`

 SetMaxItemsNil sets the value for MaxItems to be an explicit nil

### UnsetMaxItems
`func (o *ServiceAdvancedSettingDefinition) UnsetMaxItems()`

UnsetMaxItems ensures that no value is present for MaxItems, not even an explicit nil
### GetPattern

`func (o *ServiceAdvancedSettingDefinition) GetPattern() string`

GetPattern returns the Pattern field if non-nil, zero value otherwise.

### GetPatternOk

`func (o *ServiceAdvancedSettingDefinition) GetPatternOk() (*string, bool)`

GetPatternOk returns a tuple with the Pattern field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPattern

`func (o *ServiceAdvancedSettingDefinition) SetPattern(v string)`

SetPattern sets Pattern field to given value.

### HasPattern

`func (o *ServiceAdvancedSettingDefinition) HasPattern() bool`

HasPattern returns a boolean if a field has been set.

### SetPatternNil

`func (o *ServiceAdvancedSettingDefinition) SetPatternNil(b bool)`

 SetPatternNil sets the value for Pattern to be an explicit nil

### UnsetPattern
`func (o *ServiceAdvancedSettingDefinition) UnsetPattern()`

UnsetPattern ensures that no value is present for Pattern, not even an explicit nil
### GetDefault

`func (o *ServiceAdvancedSettingDefinition) GetDefault() interface{}`

GetDefault returns the Default field if non-nil, zero value otherwise.

### GetDefaultOk

`func (o *ServiceAdvancedSettingDefinition) GetDefaultOk() (*interface{}, bool)`

GetDefaultOk returns a tuple with the Default field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefault

`func (o *ServiceAdvancedSettingDefinition) SetDefault(v interface{})`

SetDefault sets Default field to given value.

### HasDefault

`func (o *ServiceAdvancedSettingDefinition) HasDefault() bool`

HasDefault returns a boolean if a field has been set.

### SetDefaultNil

`func (o *ServiceAdvancedSettingDefinition) SetDefaultNil(b bool)`

 SetDefaultNil sets the value for Default to be an explicit nil

### UnsetDefault
`func (o *ServiceAdvancedSettingDefinition) UnsetDefault()`

UnsetDefault ensures that no value is present for Default, not even an explicit nil
### GetDefaultByType

`func (o *ServiceAdvancedSettingDefinition) GetDefaultByType() map[string]interface{}`

GetDefaultByType returns the DefaultByType field if non-nil, zero value otherwise.

### GetDefaultByTypeOk

`func (o *ServiceAdvancedSettingDefinition) GetDefaultByTypeOk() (*map[string]interface{}, bool)`

GetDefaultByTypeOk returns a tuple with the DefaultByType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultByType

`func (o *ServiceAdvancedSettingDefinition) SetDefaultByType(v map[string]interface{})`

SetDefaultByType sets DefaultByType field to given value.

### HasDefaultByType

`func (o *ServiceAdvancedSettingDefinition) HasDefaultByType() bool`

HasDefaultByType returns a boolean if a field has been set.

### GetCanBeUnset

`func (o *ServiceAdvancedSettingDefinition) GetCanBeUnset() bool`

GetCanBeUnset returns the CanBeUnset field if non-nil, zero value otherwise.

### GetCanBeUnsetOk

`func (o *ServiceAdvancedSettingDefinition) GetCanBeUnsetOk() (*bool, bool)`

GetCanBeUnsetOk returns a tuple with the CanBeUnset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCanBeUnset

`func (o *ServiceAdvancedSettingDefinition) SetCanBeUnset(v bool)`

SetCanBeUnset sets CanBeUnset field to given value.

### HasCanBeUnset

`func (o *ServiceAdvancedSettingDefinition) HasCanBeUnset() bool`

HasCanBeUnset returns a boolean if a field has been set.

### GetWhenUnset

`func (o *ServiceAdvancedSettingDefinition) GetWhenUnset() string`

GetWhenUnset returns the WhenUnset field if non-nil, zero value otherwise.

### GetWhenUnsetOk

`func (o *ServiceAdvancedSettingDefinition) GetWhenUnsetOk() (*string, bool)`

GetWhenUnsetOk returns a tuple with the WhenUnset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWhenUnset

`func (o *ServiceAdvancedSettingDefinition) SetWhenUnset(v string)`

SetWhenUnset sets WhenUnset field to given value.

### HasWhenUnset

`func (o *ServiceAdvancedSettingDefinition) HasWhenUnset() bool`

HasWhenUnset returns a boolean if a field has been set.

### GetWhenEmpty

`func (o *ServiceAdvancedSettingDefinition) GetWhenEmpty() string`

GetWhenEmpty returns the WhenEmpty field if non-nil, zero value otherwise.

### GetWhenEmptyOk

`func (o *ServiceAdvancedSettingDefinition) GetWhenEmptyOk() (*string, bool)`

GetWhenEmptyOk returns a tuple with the WhenEmpty field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWhenEmpty

`func (o *ServiceAdvancedSettingDefinition) SetWhenEmpty(v string)`

SetWhenEmpty sets WhenEmpty field to given value.

### HasWhenEmpty

`func (o *ServiceAdvancedSettingDefinition) HasWhenEmpty() bool`

HasWhenEmpty returns a boolean if a field has been set.

### GetWhenZero

`func (o *ServiceAdvancedSettingDefinition) GetWhenZero() string`

GetWhenZero returns the WhenZero field if non-nil, zero value otherwise.

### GetWhenZeroOk

`func (o *ServiceAdvancedSettingDefinition) GetWhenZeroOk() (*string, bool)`

GetWhenZeroOk returns a tuple with the WhenZero field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWhenZero

`func (o *ServiceAdvancedSettingDefinition) SetWhenZero(v string)`

SetWhenZero sets WhenZero field to given value.

### HasWhenZero

`func (o *ServiceAdvancedSettingDefinition) HasWhenZero() bool`

HasWhenZero returns a boolean if a field has been set.

### GetSpecialValues

`func (o *ServiceAdvancedSettingDefinition) GetSpecialValues() []AdvancedSettingSpecialValue`

GetSpecialValues returns the SpecialValues field if non-nil, zero value otherwise.

### GetSpecialValuesOk

`func (o *ServiceAdvancedSettingDefinition) GetSpecialValuesOk() (*[]AdvancedSettingSpecialValue, bool)`

GetSpecialValuesOk returns a tuple with the SpecialValues field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSpecialValues

`func (o *ServiceAdvancedSettingDefinition) SetSpecialValues(v []AdvancedSettingSpecialValue)`

SetSpecialValues sets SpecialValues field to given value.

### HasSpecialValues

`func (o *ServiceAdvancedSettingDefinition) HasSpecialValues() bool`

HasSpecialValues returns a boolean if a field has been set.

### GetChoices

`func (o *ServiceAdvancedSettingDefinition) GetChoices() []AdvancedSettingChoice`

GetChoices returns the Choices field if non-nil, zero value otherwise.

### GetChoicesOk

`func (o *ServiceAdvancedSettingDefinition) GetChoicesOk() (*[]AdvancedSettingChoice, bool)`

GetChoicesOk returns a tuple with the Choices field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChoices

`func (o *ServiceAdvancedSettingDefinition) SetChoices(v []AdvancedSettingChoice)`

SetChoices sets Choices field to given value.

### HasChoices

`func (o *ServiceAdvancedSettingDefinition) HasChoices() bool`

HasChoices returns a boolean if a field has been set.

### GetAcceptsOtherValues

`func (o *ServiceAdvancedSettingDefinition) GetAcceptsOtherValues() bool`

GetAcceptsOtherValues returns the AcceptsOtherValues field if non-nil, zero value otherwise.

### GetAcceptsOtherValuesOk

`func (o *ServiceAdvancedSettingDefinition) GetAcceptsOtherValuesOk() (*bool, bool)`

GetAcceptsOtherValuesOk returns a tuple with the AcceptsOtherValues field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcceptsOtherValues

`func (o *ServiceAdvancedSettingDefinition) SetAcceptsOtherValues(v bool)`

SetAcceptsOtherValues sets AcceptsOtherValues field to given value.

### HasAcceptsOtherValues

`func (o *ServiceAdvancedSettingDefinition) HasAcceptsOtherValues() bool`

HasAcceptsOtherValues returns a boolean if a field has been set.

### GetCommonValues

`func (o *ServiceAdvancedSettingDefinition) GetCommonValues() []AdvancedSettingCommonValue`

GetCommonValues returns the CommonValues field if non-nil, zero value otherwise.

### GetCommonValuesOk

`func (o *ServiceAdvancedSettingDefinition) GetCommonValuesOk() (*[]AdvancedSettingCommonValue, bool)`

GetCommonValuesOk returns a tuple with the CommonValues field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommonValues

`func (o *ServiceAdvancedSettingDefinition) SetCommonValues(v []AdvancedSettingCommonValue)`

SetCommonValues sets CommonValues field to given value.

### HasCommonValues

`func (o *ServiceAdvancedSettingDefinition) HasCommonValues() bool`

HasCommonValues returns a boolean if a field has been set.

### GetMostChosen

`func (o *ServiceAdvancedSettingDefinition) GetMostChosen() interface{}`

GetMostChosen returns the MostChosen field if non-nil, zero value otherwise.

### GetMostChosenOk

`func (o *ServiceAdvancedSettingDefinition) GetMostChosenOk() (*interface{}, bool)`

GetMostChosenOk returns a tuple with the MostChosen field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMostChosen

`func (o *ServiceAdvancedSettingDefinition) SetMostChosen(v interface{})`

SetMostChosen sets MostChosen field to given value.

### HasMostChosen

`func (o *ServiceAdvancedSettingDefinition) HasMostChosen() bool`

HasMostChosen returns a boolean if a field has been set.

### SetMostChosenNil

`func (o *ServiceAdvancedSettingDefinition) SetMostChosenNil(b bool)`

 SetMostChosenNil sets the value for MostChosen to be an explicit nil

### UnsetMostChosen
`func (o *ServiceAdvancedSettingDefinition) UnsetMostChosen()`

UnsetMostChosen ensures that no value is present for MostChosen, not even an explicit nil
### GetPopularRank

`func (o *ServiceAdvancedSettingDefinition) GetPopularRank() int32`

GetPopularRank returns the PopularRank field if non-nil, zero value otherwise.

### GetPopularRankOk

`func (o *ServiceAdvancedSettingDefinition) GetPopularRankOk() (*int32, bool)`

GetPopularRankOk returns a tuple with the PopularRank field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPopularRank

`func (o *ServiceAdvancedSettingDefinition) SetPopularRank(v int32)`

SetPopularRank sets PopularRank field to given value.

### HasPopularRank

`func (o *ServiceAdvancedSettingDefinition) HasPopularRank() bool`

HasPopularRank returns a boolean if a field has been set.

### SetPopularRankNil

`func (o *ServiceAdvancedSettingDefinition) SetPopularRankNil(b bool)`

 SetPopularRankNil sets the value for PopularRank to be an explicit nil

### UnsetPopularRank
`func (o *ServiceAdvancedSettingDefinition) UnsetPopularRank()`

UnsetPopularRank ensures that no value is present for PopularRank, not even an explicit nil
### GetSearchWords

`func (o *ServiceAdvancedSettingDefinition) GetSearchWords() []string`

GetSearchWords returns the SearchWords field if non-nil, zero value otherwise.

### GetSearchWordsOk

`func (o *ServiceAdvancedSettingDefinition) GetSearchWordsOk() (*[]string, bool)`

GetSearchWordsOk returns a tuple with the SearchWords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSearchWords

`func (o *ServiceAdvancedSettingDefinition) SetSearchWords(v []string)`

SetSearchWords sets SearchWords field to given value.

### HasSearchWords

`func (o *ServiceAdvancedSettingDefinition) HasSearchWords() bool`

HasSearchWords returns a boolean if a field has been set.

### GetRequires

`func (o *ServiceAdvancedSettingDefinition) GetRequires() []AdvancedSettingRequirement`

GetRequires returns the Requires field if non-nil, zero value otherwise.

### GetRequiresOk

`func (o *ServiceAdvancedSettingDefinition) GetRequiresOk() (*[]AdvancedSettingRequirement, bool)`

GetRequiresOk returns a tuple with the Requires field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequires

`func (o *ServiceAdvancedSettingDefinition) SetRequires(v []AdvancedSettingRequirement)`

SetRequires sets Requires field to given value.

### HasRequires

`func (o *ServiceAdvancedSettingDefinition) HasRequires() bool`

HasRequires returns a boolean if a field has been set.

### GetConflictsWith

`func (o *ServiceAdvancedSettingDefinition) GetConflictsWith() []string`

GetConflictsWith returns the ConflictsWith field if non-nil, zero value otherwise.

### GetConflictsWithOk

`func (o *ServiceAdvancedSettingDefinition) GetConflictsWithOk() (*[]string, bool)`

GetConflictsWithOk returns a tuple with the ConflictsWith field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConflictsWith

`func (o *ServiceAdvancedSettingDefinition) SetConflictsWith(v []string)`

SetConflictsWith sets ConflictsWith field to given value.

### HasConflictsWith

`func (o *ServiceAdvancedSettingDefinition) HasConflictsWith() bool`

HasConflictsWith returns a boolean if a field has been set.

### GetServiceTypes

`func (o *ServiceAdvancedSettingDefinition) GetServiceTypes() []string`

GetServiceTypes returns the ServiceTypes field if non-nil, zero value otherwise.

### GetServiceTypesOk

`func (o *ServiceAdvancedSettingDefinition) GetServiceTypesOk() (*[]string, bool)`

GetServiceTypesOk returns a tuple with the ServiceTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceTypes

`func (o *ServiceAdvancedSettingDefinition) SetServiceTypes(v []string)`

SetServiceTypes sets ServiceTypes field to given value.

### HasServiceTypes

`func (o *ServiceAdvancedSettingDefinition) HasServiceTypes() bool`

HasServiceTypes returns a boolean if a field has been set.

### GetInheritsFrom

`func (o *ServiceAdvancedSettingDefinition) GetInheritsFrom() string`

GetInheritsFrom returns the InheritsFrom field if non-nil, zero value otherwise.

### GetInheritsFromOk

`func (o *ServiceAdvancedSettingDefinition) GetInheritsFromOk() (*string, bool)`

GetInheritsFromOk returns a tuple with the InheritsFrom field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInheritsFrom

`func (o *ServiceAdvancedSettingDefinition) SetInheritsFrom(v string)`

SetInheritsFrom sets InheritsFrom field to given value.

### HasInheritsFrom

`func (o *ServiceAdvancedSettingDefinition) HasInheritsFrom() bool`

HasInheritsFrom returns a boolean if a field has been set.

### SetInheritsFromNil

`func (o *ServiceAdvancedSettingDefinition) SetInheritsFromNil(b bool)`

 SetInheritsFromNil sets the value for InheritsFrom to be an explicit nil

### UnsetInheritsFrom
`func (o *ServiceAdvancedSettingDefinition) UnsetInheritsFrom()`

UnsetInheritsFrom ensures that no value is present for InheritsFrom, not even an explicit nil
### GetImpact

`func (o *ServiceAdvancedSettingDefinition) GetImpact() []AdvancedSettingImpact`

GetImpact returns the Impact field if non-nil, zero value otherwise.

### GetImpactOk

`func (o *ServiceAdvancedSettingDefinition) GetImpactOk() (*[]AdvancedSettingImpact, bool)`

GetImpactOk returns a tuple with the Impact field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImpact

`func (o *ServiceAdvancedSettingDefinition) SetImpact(v []AdvancedSettingImpact)`

SetImpact sets Impact field to given value.

### HasImpact

`func (o *ServiceAdvancedSettingDefinition) HasImpact() bool`

HasImpact returns a boolean if a field has been set.

### GetLocked

`func (o *ServiceAdvancedSettingDefinition) GetLocked() ClusterAdvancedSettingDefinitionLocked`

GetLocked returns the Locked field if non-nil, zero value otherwise.

### GetLockedOk

`func (o *ServiceAdvancedSettingDefinition) GetLockedOk() (*ClusterAdvancedSettingDefinitionLocked, bool)`

GetLockedOk returns a tuple with the Locked field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocked

`func (o *ServiceAdvancedSettingDefinition) SetLocked(v ClusterAdvancedSettingDefinitionLocked)`

SetLocked sets Locked field to given value.

### HasLocked

`func (o *ServiceAdvancedSettingDefinition) HasLocked() bool`

HasLocked returns a boolean if a field has been set.

### SetLockedNil

`func (o *ServiceAdvancedSettingDefinition) SetLockedNil(b bool)`

 SetLockedNil sets the value for Locked to be an explicit nil

### UnsetLocked
`func (o *ServiceAdvancedSettingDefinition) UnsetLocked()`

UnsetLocked ensures that no value is present for Locked, not even an explicit nil
### GetSecretFields

`func (o *ServiceAdvancedSettingDefinition) GetSecretFields() []string`

GetSecretFields returns the SecretFields field if non-nil, zero value otherwise.

### GetSecretFieldsOk

`func (o *ServiceAdvancedSettingDefinition) GetSecretFieldsOk() (*[]string, bool)`

GetSecretFieldsOk returns a tuple with the SecretFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecretFields

`func (o *ServiceAdvancedSettingDefinition) SetSecretFields(v []string)`

SetSecretFields sets SecretFields field to given value.

### HasSecretFields

`func (o *ServiceAdvancedSettingDefinition) HasSecretFields() bool`

HasSecretFields returns a boolean if a field has been set.

### GetShownElsewhere

`func (o *ServiceAdvancedSettingDefinition) GetShownElsewhere() string`

GetShownElsewhere returns the ShownElsewhere field if non-nil, zero value otherwise.

### GetShownElsewhereOk

`func (o *ServiceAdvancedSettingDefinition) GetShownElsewhereOk() (*string, bool)`

GetShownElsewhereOk returns a tuple with the ShownElsewhere field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShownElsewhere

`func (o *ServiceAdvancedSettingDefinition) SetShownElsewhere(v string)`

SetShownElsewhere sets ShownElsewhere field to given value.

### HasShownElsewhere

`func (o *ServiceAdvancedSettingDefinition) HasShownElsewhere() bool`

HasShownElsewhere returns a boolean if a field has been set.

### SetShownElsewhereNil

`func (o *ServiceAdvancedSettingDefinition) SetShownElsewhereNil(b bool)`

 SetShownElsewhereNil sets the value for ShownElsewhere to be an explicit nil

### UnsetShownElsewhere
`func (o *ServiceAdvancedSettingDefinition) UnsetShownElsewhere()`

UnsetShownElsewhere ensures that no value is present for ShownElsewhere, not even an explicit nil
### GetDocsUrl

`func (o *ServiceAdvancedSettingDefinition) GetDocsUrl() string`

GetDocsUrl returns the DocsUrl field if non-nil, zero value otherwise.

### GetDocsUrlOk

`func (o *ServiceAdvancedSettingDefinition) GetDocsUrlOk() (*string, bool)`

GetDocsUrlOk returns a tuple with the DocsUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDocsUrl

`func (o *ServiceAdvancedSettingDefinition) SetDocsUrl(v string)`

SetDocsUrl sets DocsUrl field to given value.

### HasDocsUrl

`func (o *ServiceAdvancedSettingDefinition) HasDocsUrl() bool`

HasDocsUrl returns a boolean if a field has been set.

### SetDocsUrlNil

`func (o *ServiceAdvancedSettingDefinition) SetDocsUrlNil(b bool)`

 SetDocsUrlNil sets the value for DocsUrl to be an explicit nil

### UnsetDocsUrl
`func (o *ServiceAdvancedSettingDefinition) UnsetDocsUrl()`

UnsetDocsUrl ensures that no value is present for DocsUrl, not even an explicit nil
### GetLegacy

`func (o *ServiceAdvancedSettingDefinition) GetLegacy() bool`

GetLegacy returns the Legacy field if non-nil, zero value otherwise.

### GetLegacyOk

`func (o *ServiceAdvancedSettingDefinition) GetLegacyOk() (*bool, bool)`

GetLegacyOk returns a tuple with the Legacy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLegacy

`func (o *ServiceAdvancedSettingDefinition) SetLegacy(v bool)`

SetLegacy sets Legacy field to given value.

### HasLegacy

`func (o *ServiceAdvancedSettingDefinition) HasLegacy() bool`

HasLegacy returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


