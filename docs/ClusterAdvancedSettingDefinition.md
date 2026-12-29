# ClusterAdvancedSettingDefinition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | **string** | The setting&#39;s key, as in the cluster&#39;s advanced settings (&#x60;getClusterAdvancedSettings&#x60;), for example &#x60;envoy.gateway_api.http_request_timeout_seconds&#x60;. | 
**Label** | Pointer to **string** | Short name to show, for example \&quot;Request timeout\&quot;. | [optional] 
**Summary** | Pointer to **string** | One or two sentences on what the setting does. Can be empty. | [optional] 
**Details** | Pointer to **string** | The longer explanation, in plain text, with a blank line between paragraphs. Can be empty. | [optional] 
**UseCase** | Pointer to **string** | When to change the setting. Can be empty. | [optional] 
**Category** | Pointer to **string** | The &#x60;id&#x60; of its category in &#x60;categories&#x60;. Today &#x60;traffic&#x60;, &#x60;security_and_access&#x60;, &#x60;logs_and_audit&#x60;, &#x60;compute_and_cost&#x60; or &#x60;nginx_legacy&#x60;; more values can appear. | [optional] 
**Topic** | Pointer to **string** | The &#x60;id&#x60; of its topic, one of the &#x60;topics&#x60; of its category, for example &#x60;timeouts_and_retries&#x60;; more values can appear. | [optional] 
**Position** | Pointer to **int32** | Its place in the order to show the settings, from 1. | [optional] 
**Kind** | Pointer to **string** | The field to draw, which can differ from how the value is stored (&#x60;stored_as&#x60;). Today &#x60;TOGGLE&#x60;, &#x60;CHOICE&#x60;, &#x60;MULTI_CHOICE&#x60;, &#x60;NUMBER&#x60;, &#x60;DURATION&#x60;, &#x60;PERCENT&#x60; (a fraction from 0 to 1: 0.8 is 80 %), &#x60;TEXT&#x60;, &#x60;LONG_TEXT&#x60;, &#x60;IP_LIST&#x60;, &#x60;TEXT_LIST&#x60;, &#x60;STATUS_CODES&#x60;, &#x60;KEY_VALUE&#x60;, &#x60;COMMAND&#x60;, &#x60;CERTIFICATE&#x60; or &#x60;CERTIFICATE_LIST&#x60;; more values can appear. A client that doesn&#39;t know a kind can draw the field from &#x60;stored_as&#x60;. | [optional] 
**StoredAs** | Pointer to **string** | The value&#39;s shape on the wire, as the advanced settings routes, the CLI and Terraform send it. Today &#x60;BOOLEAN&#x60;, &#x60;BOOLEAN_TEXT&#x60; (a text holding one of the two &#x60;boolean_texts&#x60;), &#x60;NUMBER&#x60;, &#x60;TEXT&#x60;, &#x60;TEXT_LIST&#x60;, &#x60;NUMBER_LIST&#x60;, &#x60;COMMA_TEXT&#x60; (one text of comma-separated values), &#x60;MAP&#x60; (an object of texts), &#x60;OBJECT&#x60; or &#x60;OBJECT_LIST&#x60;; more values can appear. | [optional] 
**BooleanTexts** | Pointer to [**NullableClusterAdvancedSettingDefinitionBooleanTexts**](ClusterAdvancedSettingDefinitionBooleanTexts.md) |  | [optional] 
**Unit** | Pointer to **NullableString** | The unit of a number. Today &#x60;seconds&#x60;, &#x60;days&#x60;, &#x60;weeks&#x60;, &#x60;mCPU&#x60;, &#x60;MiB&#x60;, &#x60;GiB&#x60; or &#x60;percent&#x60; (a whole number: 80 is 80 %); more values can appear. Null when the value has no unit. | [optional] 
**Min** | Pointer to **NullableFloat32** | The smallest value the API accepts; on a list, for each entry. Null when the API checks no minimum. It holds on every cluster kind the setting applies to, and one of them may check a stricter one. | [optional] 
**Max** | Pointer to **NullableFloat32** | The largest value the API accepts; on a list, for each entry. Null when the API checks no maximum. It holds on every cluster kind the setting applies to, and one of them may check a stricter one. | [optional] 
**MaxItems** | Pointer to **NullableInt32** | The most entries a list setting accepts. Null when the API checks no limit. | [optional] 
**Pattern** | Pointer to **NullableString** | The Java regular expression the API matches a non-empty value against; on a list, each entry. Null when the API checks none. | [optional] 
**Default** | Pointer to **interface{}** | The default value: a boolean, a number, a text, a list, an object or null. Null when the setting is unset by default (&#x60;can_be_unset&#x60; true), or when Qovery sets the value per cluster (&#x60;can_be_unset&#x60; false, see &#x60;when_unset&#x60;). | [optional] 
**CanBeUnset** | Pointer to **bool** | Whether the setting accepts null, which leaves it unset (see &#x60;when_unset&#x60;). | [optional] 
**WhenUnset** | Pointer to **string** | What happens while the setting is null, or what Qovery picks when it sets the value per cluster. Can be empty. | [optional] 
**WhenEmpty** | Pointer to **string** | What an empty text or an empty list means. Can be empty. | [optional] 
**WhenZero** | Pointer to **string** | What 0 means. Empty on every cluster setting today. | [optional] 
**SpecialValues** | Pointer to [**[]AdvancedSettingSpecialValue**](AdvancedSettingSpecialValue.md) | Values with a meaning of their own, such as -1 for \&quot;No limit\&quot;. Empty on every cluster setting today. | [optional] 
**Choices** | Pointer to [**[]AdvancedSettingChoice**](AdvancedSettingChoice.md) | The values to offer, in the order to show them; on a list setting, each choice is one entry. Unless &#x60;accepts_other_values&#x60; is true, the API accepts no other value. Empty when the setting has no choices. | [optional] 
**AcceptsOtherValues** | Pointer to **bool** | True when &#x60;choices&#x60; are only suggestions, and other values are accepted too. | [optional] 
**CommonValues** | Pointer to [**[]AdvancedSettingCommonValue**](AdvancedSettingCommonValue.md) | Values people often pick, each with a short explanation, such as 60 for \&quot;One minute\&quot;. | [optional] 
**MostChosen** | Pointer to **interface{}** | The value most people pick, when it is known: a boolean, a number, a text, a list or an object. Null when it is not known. | [optional] 
**PopularRank** | Pointer to **NullableInt32** | From 1 to 10 for the settings people change most, 1 being the most. Null for the others. | [optional] 
**SearchWords** | Pointer to **[]string** | Words and error codes people type to find the setting, such as &#x60;504&#x60; or &#x60;timeout&#x60;. | [optional] 
**Requires** | Pointer to [**[]AdvancedSettingRequirement**](AdvancedSettingRequirement.md) | What other settings must hold while this one holds a value (on, set, not empty). The API refuses a change that breaks it. | [optional] 
**ConflictsWith** | Pointer to **[]string** | Keys of the cluster settings that can&#39;t be used at the same time as this one. The API refuses a change that uses both. | [optional] 
**CloudProviders** | Pointer to **[]string** | The cloud providers the setting works on. Today &#x60;AWS&#x60;, &#x60;SCW&#x60;, &#x60;GCP&#x60; or &#x60;AZURE&#x60;; more values can appear. Empty means every provider. | [optional] 
**ClusterKinds** | Pointer to **[]string** | The kinds of cluster the setting works on. Today &#x60;EKS&#x60;, &#x60;DOKS&#x60;, &#x60;SCW_KAPSULE&#x60;, &#x60;GKE&#x60;, &#x60;AKS&#x60;, &#x60;EKS_SELF_MANAGED&#x60;, &#x60;SCW_SELF_MANAGED&#x60;, &#x60;GKE_SELF_MANAGED&#x60;, &#x60;AKS_SELF_MANAGED&#x60;, &#x60;EKS_ANYWHERE&#x60; or &#x60;SELF_MANAGED&#x60;; more values can appear. Empty means every kind. | [optional] 
**Impact** | Pointer to [**[]AdvancedSettingImpact**](AdvancedSettingImpact.md) | What changing the setting causes, each with the sentence to show. Empty when it causes nothing to warn about. | [optional] 
**Locked** | Pointer to [**NullableClusterAdvancedSettingDefinitionLocked**](ClusterAdvancedSettingDefinitionLocked.md) |  | [optional] 
**SecretFields** | Pointer to **[]string** | The fields of the value that hold a secret: a client masks them, and never shows or logs them. Today only &#x60;tls_key&#x60;, on &#x60;envoy.custom_certificate&#x60;. | [optional] 
**DocsUrl** | Pointer to **NullableString** | A link to the setting&#39;s page on a Qovery documentation site. Null when there is none. | [optional] 
**Legacy** | Pointer to **bool** | True for a setting of the NGINX ingress, which Envoy Gateway replaces. | [optional] 

## Methods

### NewClusterAdvancedSettingDefinition

`func NewClusterAdvancedSettingDefinition(key string, ) *ClusterAdvancedSettingDefinition`

NewClusterAdvancedSettingDefinition instantiates a new ClusterAdvancedSettingDefinition object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewClusterAdvancedSettingDefinitionWithDefaults

`func NewClusterAdvancedSettingDefinitionWithDefaults() *ClusterAdvancedSettingDefinition`

NewClusterAdvancedSettingDefinitionWithDefaults instantiates a new ClusterAdvancedSettingDefinition object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *ClusterAdvancedSettingDefinition) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *ClusterAdvancedSettingDefinition) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *ClusterAdvancedSettingDefinition) SetKey(v string)`

SetKey sets Key field to given value.


### GetLabel

`func (o *ClusterAdvancedSettingDefinition) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *ClusterAdvancedSettingDefinition) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *ClusterAdvancedSettingDefinition) SetLabel(v string)`

SetLabel sets Label field to given value.

### HasLabel

`func (o *ClusterAdvancedSettingDefinition) HasLabel() bool`

HasLabel returns a boolean if a field has been set.

### GetSummary

`func (o *ClusterAdvancedSettingDefinition) GetSummary() string`

GetSummary returns the Summary field if non-nil, zero value otherwise.

### GetSummaryOk

`func (o *ClusterAdvancedSettingDefinition) GetSummaryOk() (*string, bool)`

GetSummaryOk returns a tuple with the Summary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSummary

`func (o *ClusterAdvancedSettingDefinition) SetSummary(v string)`

SetSummary sets Summary field to given value.

### HasSummary

`func (o *ClusterAdvancedSettingDefinition) HasSummary() bool`

HasSummary returns a boolean if a field has been set.

### GetDetails

`func (o *ClusterAdvancedSettingDefinition) GetDetails() string`

GetDetails returns the Details field if non-nil, zero value otherwise.

### GetDetailsOk

`func (o *ClusterAdvancedSettingDefinition) GetDetailsOk() (*string, bool)`

GetDetailsOk returns a tuple with the Details field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetails

`func (o *ClusterAdvancedSettingDefinition) SetDetails(v string)`

SetDetails sets Details field to given value.

### HasDetails

`func (o *ClusterAdvancedSettingDefinition) HasDetails() bool`

HasDetails returns a boolean if a field has been set.

### GetUseCase

`func (o *ClusterAdvancedSettingDefinition) GetUseCase() string`

GetUseCase returns the UseCase field if non-nil, zero value otherwise.

### GetUseCaseOk

`func (o *ClusterAdvancedSettingDefinition) GetUseCaseOk() (*string, bool)`

GetUseCaseOk returns a tuple with the UseCase field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseCase

`func (o *ClusterAdvancedSettingDefinition) SetUseCase(v string)`

SetUseCase sets UseCase field to given value.

### HasUseCase

`func (o *ClusterAdvancedSettingDefinition) HasUseCase() bool`

HasUseCase returns a boolean if a field has been set.

### GetCategory

`func (o *ClusterAdvancedSettingDefinition) GetCategory() string`

GetCategory returns the Category field if non-nil, zero value otherwise.

### GetCategoryOk

`func (o *ClusterAdvancedSettingDefinition) GetCategoryOk() (*string, bool)`

GetCategoryOk returns a tuple with the Category field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategory

`func (o *ClusterAdvancedSettingDefinition) SetCategory(v string)`

SetCategory sets Category field to given value.

### HasCategory

`func (o *ClusterAdvancedSettingDefinition) HasCategory() bool`

HasCategory returns a boolean if a field has been set.

### GetTopic

`func (o *ClusterAdvancedSettingDefinition) GetTopic() string`

GetTopic returns the Topic field if non-nil, zero value otherwise.

### GetTopicOk

`func (o *ClusterAdvancedSettingDefinition) GetTopicOk() (*string, bool)`

GetTopicOk returns a tuple with the Topic field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTopic

`func (o *ClusterAdvancedSettingDefinition) SetTopic(v string)`

SetTopic sets Topic field to given value.

### HasTopic

`func (o *ClusterAdvancedSettingDefinition) HasTopic() bool`

HasTopic returns a boolean if a field has been set.

### GetPosition

`func (o *ClusterAdvancedSettingDefinition) GetPosition() int32`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *ClusterAdvancedSettingDefinition) GetPositionOk() (*int32, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *ClusterAdvancedSettingDefinition) SetPosition(v int32)`

SetPosition sets Position field to given value.

### HasPosition

`func (o *ClusterAdvancedSettingDefinition) HasPosition() bool`

HasPosition returns a boolean if a field has been set.

### GetKind

`func (o *ClusterAdvancedSettingDefinition) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *ClusterAdvancedSettingDefinition) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *ClusterAdvancedSettingDefinition) SetKind(v string)`

SetKind sets Kind field to given value.

### HasKind

`func (o *ClusterAdvancedSettingDefinition) HasKind() bool`

HasKind returns a boolean if a field has been set.

### GetStoredAs

`func (o *ClusterAdvancedSettingDefinition) GetStoredAs() string`

GetStoredAs returns the StoredAs field if non-nil, zero value otherwise.

### GetStoredAsOk

`func (o *ClusterAdvancedSettingDefinition) GetStoredAsOk() (*string, bool)`

GetStoredAsOk returns a tuple with the StoredAs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStoredAs

`func (o *ClusterAdvancedSettingDefinition) SetStoredAs(v string)`

SetStoredAs sets StoredAs field to given value.

### HasStoredAs

`func (o *ClusterAdvancedSettingDefinition) HasStoredAs() bool`

HasStoredAs returns a boolean if a field has been set.

### GetBooleanTexts

`func (o *ClusterAdvancedSettingDefinition) GetBooleanTexts() ClusterAdvancedSettingDefinitionBooleanTexts`

GetBooleanTexts returns the BooleanTexts field if non-nil, zero value otherwise.

### GetBooleanTextsOk

`func (o *ClusterAdvancedSettingDefinition) GetBooleanTextsOk() (*ClusterAdvancedSettingDefinitionBooleanTexts, bool)`

GetBooleanTextsOk returns a tuple with the BooleanTexts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBooleanTexts

`func (o *ClusterAdvancedSettingDefinition) SetBooleanTexts(v ClusterAdvancedSettingDefinitionBooleanTexts)`

SetBooleanTexts sets BooleanTexts field to given value.

### HasBooleanTexts

`func (o *ClusterAdvancedSettingDefinition) HasBooleanTexts() bool`

HasBooleanTexts returns a boolean if a field has been set.

### SetBooleanTextsNil

`func (o *ClusterAdvancedSettingDefinition) SetBooleanTextsNil(b bool)`

 SetBooleanTextsNil sets the value for BooleanTexts to be an explicit nil

### UnsetBooleanTexts
`func (o *ClusterAdvancedSettingDefinition) UnsetBooleanTexts()`

UnsetBooleanTexts ensures that no value is present for BooleanTexts, not even an explicit nil
### GetUnit

`func (o *ClusterAdvancedSettingDefinition) GetUnit() string`

GetUnit returns the Unit field if non-nil, zero value otherwise.

### GetUnitOk

`func (o *ClusterAdvancedSettingDefinition) GetUnitOk() (*string, bool)`

GetUnitOk returns a tuple with the Unit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnit

`func (o *ClusterAdvancedSettingDefinition) SetUnit(v string)`

SetUnit sets Unit field to given value.

### HasUnit

`func (o *ClusterAdvancedSettingDefinition) HasUnit() bool`

HasUnit returns a boolean if a field has been set.

### SetUnitNil

`func (o *ClusterAdvancedSettingDefinition) SetUnitNil(b bool)`

 SetUnitNil sets the value for Unit to be an explicit nil

### UnsetUnit
`func (o *ClusterAdvancedSettingDefinition) UnsetUnit()`

UnsetUnit ensures that no value is present for Unit, not even an explicit nil
### GetMin

`func (o *ClusterAdvancedSettingDefinition) GetMin() float32`

GetMin returns the Min field if non-nil, zero value otherwise.

### GetMinOk

`func (o *ClusterAdvancedSettingDefinition) GetMinOk() (*float32, bool)`

GetMinOk returns a tuple with the Min field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMin

`func (o *ClusterAdvancedSettingDefinition) SetMin(v float32)`

SetMin sets Min field to given value.

### HasMin

`func (o *ClusterAdvancedSettingDefinition) HasMin() bool`

HasMin returns a boolean if a field has been set.

### SetMinNil

`func (o *ClusterAdvancedSettingDefinition) SetMinNil(b bool)`

 SetMinNil sets the value for Min to be an explicit nil

### UnsetMin
`func (o *ClusterAdvancedSettingDefinition) UnsetMin()`

UnsetMin ensures that no value is present for Min, not even an explicit nil
### GetMax

`func (o *ClusterAdvancedSettingDefinition) GetMax() float32`

GetMax returns the Max field if non-nil, zero value otherwise.

### GetMaxOk

`func (o *ClusterAdvancedSettingDefinition) GetMaxOk() (*float32, bool)`

GetMaxOk returns a tuple with the Max field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMax

`func (o *ClusterAdvancedSettingDefinition) SetMax(v float32)`

SetMax sets Max field to given value.

### HasMax

`func (o *ClusterAdvancedSettingDefinition) HasMax() bool`

HasMax returns a boolean if a field has been set.

### SetMaxNil

`func (o *ClusterAdvancedSettingDefinition) SetMaxNil(b bool)`

 SetMaxNil sets the value for Max to be an explicit nil

### UnsetMax
`func (o *ClusterAdvancedSettingDefinition) UnsetMax()`

UnsetMax ensures that no value is present for Max, not even an explicit nil
### GetMaxItems

`func (o *ClusterAdvancedSettingDefinition) GetMaxItems() int32`

GetMaxItems returns the MaxItems field if non-nil, zero value otherwise.

### GetMaxItemsOk

`func (o *ClusterAdvancedSettingDefinition) GetMaxItemsOk() (*int32, bool)`

GetMaxItemsOk returns a tuple with the MaxItems field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxItems

`func (o *ClusterAdvancedSettingDefinition) SetMaxItems(v int32)`

SetMaxItems sets MaxItems field to given value.

### HasMaxItems

`func (o *ClusterAdvancedSettingDefinition) HasMaxItems() bool`

HasMaxItems returns a boolean if a field has been set.

### SetMaxItemsNil

`func (o *ClusterAdvancedSettingDefinition) SetMaxItemsNil(b bool)`

 SetMaxItemsNil sets the value for MaxItems to be an explicit nil

### UnsetMaxItems
`func (o *ClusterAdvancedSettingDefinition) UnsetMaxItems()`

UnsetMaxItems ensures that no value is present for MaxItems, not even an explicit nil
### GetPattern

`func (o *ClusterAdvancedSettingDefinition) GetPattern() string`

GetPattern returns the Pattern field if non-nil, zero value otherwise.

### GetPatternOk

`func (o *ClusterAdvancedSettingDefinition) GetPatternOk() (*string, bool)`

GetPatternOk returns a tuple with the Pattern field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPattern

`func (o *ClusterAdvancedSettingDefinition) SetPattern(v string)`

SetPattern sets Pattern field to given value.

### HasPattern

`func (o *ClusterAdvancedSettingDefinition) HasPattern() bool`

HasPattern returns a boolean if a field has been set.

### SetPatternNil

`func (o *ClusterAdvancedSettingDefinition) SetPatternNil(b bool)`

 SetPatternNil sets the value for Pattern to be an explicit nil

### UnsetPattern
`func (o *ClusterAdvancedSettingDefinition) UnsetPattern()`

UnsetPattern ensures that no value is present for Pattern, not even an explicit nil
### GetDefault

`func (o *ClusterAdvancedSettingDefinition) GetDefault() interface{}`

GetDefault returns the Default field if non-nil, zero value otherwise.

### GetDefaultOk

`func (o *ClusterAdvancedSettingDefinition) GetDefaultOk() (*interface{}, bool)`

GetDefaultOk returns a tuple with the Default field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefault

`func (o *ClusterAdvancedSettingDefinition) SetDefault(v interface{})`

SetDefault sets Default field to given value.

### HasDefault

`func (o *ClusterAdvancedSettingDefinition) HasDefault() bool`

HasDefault returns a boolean if a field has been set.

### SetDefaultNil

`func (o *ClusterAdvancedSettingDefinition) SetDefaultNil(b bool)`

 SetDefaultNil sets the value for Default to be an explicit nil

### UnsetDefault
`func (o *ClusterAdvancedSettingDefinition) UnsetDefault()`

UnsetDefault ensures that no value is present for Default, not even an explicit nil
### GetCanBeUnset

`func (o *ClusterAdvancedSettingDefinition) GetCanBeUnset() bool`

GetCanBeUnset returns the CanBeUnset field if non-nil, zero value otherwise.

### GetCanBeUnsetOk

`func (o *ClusterAdvancedSettingDefinition) GetCanBeUnsetOk() (*bool, bool)`

GetCanBeUnsetOk returns a tuple with the CanBeUnset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCanBeUnset

`func (o *ClusterAdvancedSettingDefinition) SetCanBeUnset(v bool)`

SetCanBeUnset sets CanBeUnset field to given value.

### HasCanBeUnset

`func (o *ClusterAdvancedSettingDefinition) HasCanBeUnset() bool`

HasCanBeUnset returns a boolean if a field has been set.

### GetWhenUnset

`func (o *ClusterAdvancedSettingDefinition) GetWhenUnset() string`

GetWhenUnset returns the WhenUnset field if non-nil, zero value otherwise.

### GetWhenUnsetOk

`func (o *ClusterAdvancedSettingDefinition) GetWhenUnsetOk() (*string, bool)`

GetWhenUnsetOk returns a tuple with the WhenUnset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWhenUnset

`func (o *ClusterAdvancedSettingDefinition) SetWhenUnset(v string)`

SetWhenUnset sets WhenUnset field to given value.

### HasWhenUnset

`func (o *ClusterAdvancedSettingDefinition) HasWhenUnset() bool`

HasWhenUnset returns a boolean if a field has been set.

### GetWhenEmpty

`func (o *ClusterAdvancedSettingDefinition) GetWhenEmpty() string`

GetWhenEmpty returns the WhenEmpty field if non-nil, zero value otherwise.

### GetWhenEmptyOk

`func (o *ClusterAdvancedSettingDefinition) GetWhenEmptyOk() (*string, bool)`

GetWhenEmptyOk returns a tuple with the WhenEmpty field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWhenEmpty

`func (o *ClusterAdvancedSettingDefinition) SetWhenEmpty(v string)`

SetWhenEmpty sets WhenEmpty field to given value.

### HasWhenEmpty

`func (o *ClusterAdvancedSettingDefinition) HasWhenEmpty() bool`

HasWhenEmpty returns a boolean if a field has been set.

### GetWhenZero

`func (o *ClusterAdvancedSettingDefinition) GetWhenZero() string`

GetWhenZero returns the WhenZero field if non-nil, zero value otherwise.

### GetWhenZeroOk

`func (o *ClusterAdvancedSettingDefinition) GetWhenZeroOk() (*string, bool)`

GetWhenZeroOk returns a tuple with the WhenZero field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWhenZero

`func (o *ClusterAdvancedSettingDefinition) SetWhenZero(v string)`

SetWhenZero sets WhenZero field to given value.

### HasWhenZero

`func (o *ClusterAdvancedSettingDefinition) HasWhenZero() bool`

HasWhenZero returns a boolean if a field has been set.

### GetSpecialValues

`func (o *ClusterAdvancedSettingDefinition) GetSpecialValues() []AdvancedSettingSpecialValue`

GetSpecialValues returns the SpecialValues field if non-nil, zero value otherwise.

### GetSpecialValuesOk

`func (o *ClusterAdvancedSettingDefinition) GetSpecialValuesOk() (*[]AdvancedSettingSpecialValue, bool)`

GetSpecialValuesOk returns a tuple with the SpecialValues field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSpecialValues

`func (o *ClusterAdvancedSettingDefinition) SetSpecialValues(v []AdvancedSettingSpecialValue)`

SetSpecialValues sets SpecialValues field to given value.

### HasSpecialValues

`func (o *ClusterAdvancedSettingDefinition) HasSpecialValues() bool`

HasSpecialValues returns a boolean if a field has been set.

### GetChoices

`func (o *ClusterAdvancedSettingDefinition) GetChoices() []AdvancedSettingChoice`

GetChoices returns the Choices field if non-nil, zero value otherwise.

### GetChoicesOk

`func (o *ClusterAdvancedSettingDefinition) GetChoicesOk() (*[]AdvancedSettingChoice, bool)`

GetChoicesOk returns a tuple with the Choices field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChoices

`func (o *ClusterAdvancedSettingDefinition) SetChoices(v []AdvancedSettingChoice)`

SetChoices sets Choices field to given value.

### HasChoices

`func (o *ClusterAdvancedSettingDefinition) HasChoices() bool`

HasChoices returns a boolean if a field has been set.

### GetAcceptsOtherValues

`func (o *ClusterAdvancedSettingDefinition) GetAcceptsOtherValues() bool`

GetAcceptsOtherValues returns the AcceptsOtherValues field if non-nil, zero value otherwise.

### GetAcceptsOtherValuesOk

`func (o *ClusterAdvancedSettingDefinition) GetAcceptsOtherValuesOk() (*bool, bool)`

GetAcceptsOtherValuesOk returns a tuple with the AcceptsOtherValues field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcceptsOtherValues

`func (o *ClusterAdvancedSettingDefinition) SetAcceptsOtherValues(v bool)`

SetAcceptsOtherValues sets AcceptsOtherValues field to given value.

### HasAcceptsOtherValues

`func (o *ClusterAdvancedSettingDefinition) HasAcceptsOtherValues() bool`

HasAcceptsOtherValues returns a boolean if a field has been set.

### GetCommonValues

`func (o *ClusterAdvancedSettingDefinition) GetCommonValues() []AdvancedSettingCommonValue`

GetCommonValues returns the CommonValues field if non-nil, zero value otherwise.

### GetCommonValuesOk

`func (o *ClusterAdvancedSettingDefinition) GetCommonValuesOk() (*[]AdvancedSettingCommonValue, bool)`

GetCommonValuesOk returns a tuple with the CommonValues field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommonValues

`func (o *ClusterAdvancedSettingDefinition) SetCommonValues(v []AdvancedSettingCommonValue)`

SetCommonValues sets CommonValues field to given value.

### HasCommonValues

`func (o *ClusterAdvancedSettingDefinition) HasCommonValues() bool`

HasCommonValues returns a boolean if a field has been set.

### GetMostChosen

`func (o *ClusterAdvancedSettingDefinition) GetMostChosen() interface{}`

GetMostChosen returns the MostChosen field if non-nil, zero value otherwise.

### GetMostChosenOk

`func (o *ClusterAdvancedSettingDefinition) GetMostChosenOk() (*interface{}, bool)`

GetMostChosenOk returns a tuple with the MostChosen field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMostChosen

`func (o *ClusterAdvancedSettingDefinition) SetMostChosen(v interface{})`

SetMostChosen sets MostChosen field to given value.

### HasMostChosen

`func (o *ClusterAdvancedSettingDefinition) HasMostChosen() bool`

HasMostChosen returns a boolean if a field has been set.

### SetMostChosenNil

`func (o *ClusterAdvancedSettingDefinition) SetMostChosenNil(b bool)`

 SetMostChosenNil sets the value for MostChosen to be an explicit nil

### UnsetMostChosen
`func (o *ClusterAdvancedSettingDefinition) UnsetMostChosen()`

UnsetMostChosen ensures that no value is present for MostChosen, not even an explicit nil
### GetPopularRank

`func (o *ClusterAdvancedSettingDefinition) GetPopularRank() int32`

GetPopularRank returns the PopularRank field if non-nil, zero value otherwise.

### GetPopularRankOk

`func (o *ClusterAdvancedSettingDefinition) GetPopularRankOk() (*int32, bool)`

GetPopularRankOk returns a tuple with the PopularRank field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPopularRank

`func (o *ClusterAdvancedSettingDefinition) SetPopularRank(v int32)`

SetPopularRank sets PopularRank field to given value.

### HasPopularRank

`func (o *ClusterAdvancedSettingDefinition) HasPopularRank() bool`

HasPopularRank returns a boolean if a field has been set.

### SetPopularRankNil

`func (o *ClusterAdvancedSettingDefinition) SetPopularRankNil(b bool)`

 SetPopularRankNil sets the value for PopularRank to be an explicit nil

### UnsetPopularRank
`func (o *ClusterAdvancedSettingDefinition) UnsetPopularRank()`

UnsetPopularRank ensures that no value is present for PopularRank, not even an explicit nil
### GetSearchWords

`func (o *ClusterAdvancedSettingDefinition) GetSearchWords() []string`

GetSearchWords returns the SearchWords field if non-nil, zero value otherwise.

### GetSearchWordsOk

`func (o *ClusterAdvancedSettingDefinition) GetSearchWordsOk() (*[]string, bool)`

GetSearchWordsOk returns a tuple with the SearchWords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSearchWords

`func (o *ClusterAdvancedSettingDefinition) SetSearchWords(v []string)`

SetSearchWords sets SearchWords field to given value.

### HasSearchWords

`func (o *ClusterAdvancedSettingDefinition) HasSearchWords() bool`

HasSearchWords returns a boolean if a field has been set.

### GetRequires

`func (o *ClusterAdvancedSettingDefinition) GetRequires() []AdvancedSettingRequirement`

GetRequires returns the Requires field if non-nil, zero value otherwise.

### GetRequiresOk

`func (o *ClusterAdvancedSettingDefinition) GetRequiresOk() (*[]AdvancedSettingRequirement, bool)`

GetRequiresOk returns a tuple with the Requires field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequires

`func (o *ClusterAdvancedSettingDefinition) SetRequires(v []AdvancedSettingRequirement)`

SetRequires sets Requires field to given value.

### HasRequires

`func (o *ClusterAdvancedSettingDefinition) HasRequires() bool`

HasRequires returns a boolean if a field has been set.

### GetConflictsWith

`func (o *ClusterAdvancedSettingDefinition) GetConflictsWith() []string`

GetConflictsWith returns the ConflictsWith field if non-nil, zero value otherwise.

### GetConflictsWithOk

`func (o *ClusterAdvancedSettingDefinition) GetConflictsWithOk() (*[]string, bool)`

GetConflictsWithOk returns a tuple with the ConflictsWith field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConflictsWith

`func (o *ClusterAdvancedSettingDefinition) SetConflictsWith(v []string)`

SetConflictsWith sets ConflictsWith field to given value.

### HasConflictsWith

`func (o *ClusterAdvancedSettingDefinition) HasConflictsWith() bool`

HasConflictsWith returns a boolean if a field has been set.

### GetCloudProviders

`func (o *ClusterAdvancedSettingDefinition) GetCloudProviders() []string`

GetCloudProviders returns the CloudProviders field if non-nil, zero value otherwise.

### GetCloudProvidersOk

`func (o *ClusterAdvancedSettingDefinition) GetCloudProvidersOk() (*[]string, bool)`

GetCloudProvidersOk returns a tuple with the CloudProviders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloudProviders

`func (o *ClusterAdvancedSettingDefinition) SetCloudProviders(v []string)`

SetCloudProviders sets CloudProviders field to given value.

### HasCloudProviders

`func (o *ClusterAdvancedSettingDefinition) HasCloudProviders() bool`

HasCloudProviders returns a boolean if a field has been set.

### GetClusterKinds

`func (o *ClusterAdvancedSettingDefinition) GetClusterKinds() []string`

GetClusterKinds returns the ClusterKinds field if non-nil, zero value otherwise.

### GetClusterKindsOk

`func (o *ClusterAdvancedSettingDefinition) GetClusterKindsOk() (*[]string, bool)`

GetClusterKindsOk returns a tuple with the ClusterKinds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterKinds

`func (o *ClusterAdvancedSettingDefinition) SetClusterKinds(v []string)`

SetClusterKinds sets ClusterKinds field to given value.

### HasClusterKinds

`func (o *ClusterAdvancedSettingDefinition) HasClusterKinds() bool`

HasClusterKinds returns a boolean if a field has been set.

### GetImpact

`func (o *ClusterAdvancedSettingDefinition) GetImpact() []AdvancedSettingImpact`

GetImpact returns the Impact field if non-nil, zero value otherwise.

### GetImpactOk

`func (o *ClusterAdvancedSettingDefinition) GetImpactOk() (*[]AdvancedSettingImpact, bool)`

GetImpactOk returns a tuple with the Impact field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImpact

`func (o *ClusterAdvancedSettingDefinition) SetImpact(v []AdvancedSettingImpact)`

SetImpact sets Impact field to given value.

### HasImpact

`func (o *ClusterAdvancedSettingDefinition) HasImpact() bool`

HasImpact returns a boolean if a field has been set.

### GetLocked

`func (o *ClusterAdvancedSettingDefinition) GetLocked() ClusterAdvancedSettingDefinitionLocked`

GetLocked returns the Locked field if non-nil, zero value otherwise.

### GetLockedOk

`func (o *ClusterAdvancedSettingDefinition) GetLockedOk() (*ClusterAdvancedSettingDefinitionLocked, bool)`

GetLockedOk returns a tuple with the Locked field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocked

`func (o *ClusterAdvancedSettingDefinition) SetLocked(v ClusterAdvancedSettingDefinitionLocked)`

SetLocked sets Locked field to given value.

### HasLocked

`func (o *ClusterAdvancedSettingDefinition) HasLocked() bool`

HasLocked returns a boolean if a field has been set.

### SetLockedNil

`func (o *ClusterAdvancedSettingDefinition) SetLockedNil(b bool)`

 SetLockedNil sets the value for Locked to be an explicit nil

### UnsetLocked
`func (o *ClusterAdvancedSettingDefinition) UnsetLocked()`

UnsetLocked ensures that no value is present for Locked, not even an explicit nil
### GetSecretFields

`func (o *ClusterAdvancedSettingDefinition) GetSecretFields() []string`

GetSecretFields returns the SecretFields field if non-nil, zero value otherwise.

### GetSecretFieldsOk

`func (o *ClusterAdvancedSettingDefinition) GetSecretFieldsOk() (*[]string, bool)`

GetSecretFieldsOk returns a tuple with the SecretFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecretFields

`func (o *ClusterAdvancedSettingDefinition) SetSecretFields(v []string)`

SetSecretFields sets SecretFields field to given value.

### HasSecretFields

`func (o *ClusterAdvancedSettingDefinition) HasSecretFields() bool`

HasSecretFields returns a boolean if a field has been set.

### GetDocsUrl

`func (o *ClusterAdvancedSettingDefinition) GetDocsUrl() string`

GetDocsUrl returns the DocsUrl field if non-nil, zero value otherwise.

### GetDocsUrlOk

`func (o *ClusterAdvancedSettingDefinition) GetDocsUrlOk() (*string, bool)`

GetDocsUrlOk returns a tuple with the DocsUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDocsUrl

`func (o *ClusterAdvancedSettingDefinition) SetDocsUrl(v string)`

SetDocsUrl sets DocsUrl field to given value.

### HasDocsUrl

`func (o *ClusterAdvancedSettingDefinition) HasDocsUrl() bool`

HasDocsUrl returns a boolean if a field has been set.

### SetDocsUrlNil

`func (o *ClusterAdvancedSettingDefinition) SetDocsUrlNil(b bool)`

 SetDocsUrlNil sets the value for DocsUrl to be an explicit nil

### UnsetDocsUrl
`func (o *ClusterAdvancedSettingDefinition) UnsetDocsUrl()`

UnsetDocsUrl ensures that no value is present for DocsUrl, not even an explicit nil
### GetLegacy

`func (o *ClusterAdvancedSettingDefinition) GetLegacy() bool`

GetLegacy returns the Legacy field if non-nil, zero value otherwise.

### GetLegacyOk

`func (o *ClusterAdvancedSettingDefinition) GetLegacyOk() (*bool, bool)`

GetLegacyOk returns a tuple with the Legacy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLegacy

`func (o *ClusterAdvancedSettingDefinition) SetLegacy(v bool)`

SetLegacy sets Legacy field to given value.

### HasLegacy

`func (o *ClusterAdvancedSettingDefinition) HasLegacy() bool`

HasLegacy returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


