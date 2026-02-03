# # PensionScheme

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**administrator** | [**\SynergiTech\Staffology\Model\PensionAdministrator**](PensionAdministrator.md) |  | [optional]
**bankDetails** | [**\SynergiTech\Staffology\Model\BankDetails**](BankDetails.md) |  | [optional]
**customPayCodes** | **string[]** | If UseCustomPayCodes is set to true then this contains a list of PayCodes.Code  that we&#39;ll treat as being pensionable. | [optional]
**deficitValue** | **float** | The Defict value that will be deducted in a PaySchedule | [optional]
**deficitValueOrdinal** | **int** | The Ordinal used to identify the PaySchedule which the Deficit will be against | [optional]
**deficitValuePayPeriod** | [**\SynergiTech\Staffology\Model\PayPeriods**](PayPeriods.md) |  | [optional]
**disableAeLetters** | **bool** | Set to true if the provider deals with AutoEnrolment Letters and therefore the system should not generate them | [optional]
**externalDataCompany** | [**\SynergiTech\Staffology\Model\ExternalDataCompany**](ExternalDataCompany.md) |  | [optional]
**externalDataProviderId** | [**\SynergiTech\Staffology\Model\ExternalDataProviderId**](ExternalDataProviderId.md) |  | [optional]
**id** | **string** | [readonly] The unique id of the object | [optional] [readonly]
**includeDeficitValue** | **bool** | Set to true if this a Deficit Payment needs to be assigned to a PaySchedule | [optional]
**initialEnrolmentType** | [**\SynergiTech\Staffology\Model\PensionInitialEnrolmentType**](PensionInitialEnrolmentType.md) |  | [optional]
**name** | **string** |  |
**nominalCodeMappings** | [**\SynergiTech\Staffology\Model\PensionSchemeNominalCodeMapping[]**](PensionSchemeNominalCodeMapping.md) | The PensionSchemeNominalCodeMappings used to map the PayCodes to a PensionScheme for the journal configuration | [optional]
**payCodeSetUniqueId** | **string** |  | [optional]
**payCodeType** | [**\SynergiTech\Staffology\Model\PensionPayCode**](PensionPayCode.md) |  | [optional]
**payMethod** | [**\SynergiTech\Staffology\Model\PayMethod**](PayMethod.md) |  | [optional]
**paymentDateDayOfMonth** | **int** |  | [optional]
**paymentDateDayOfWeek** | [**\SynergiTech\Staffology\Model\DayOfWeek**](DayOfWeek.md) |  | [optional]
**paymentDateRule** | [**\SynergiTech\Staffology\Model\PaymentDateRule**](PaymentDateRule.md) |  | [optional]
**pensionRule** | [**\SynergiTech\Staffology\Model\PensionRule**](PensionRule.md) |  | [optional]
**provider** | [**\SynergiTech\Staffology\Model\PensionProvider**](PensionProvider.md) |  | [optional]
**qualifyingScheme** | **bool** | Set to true if this is a Qualifying Scheme for Auto Enrolment | [optional]
**reportOptionsLgpsCivicaUpm** | [**\SynergiTech\Staffology\Model\PensionSchemeReportOptionsLgpsCivicaUpm**](PensionSchemeReportOptionsLgpsCivicaUpm.md) |  | [optional]
**reportOptionsLgpsIConnect** | [**\SynergiTech\Staffology\Model\PensionSchemeReportOptionsLgpsIConnect**](PensionSchemeReportOptionsLgpsIConnect.md) |  | [optional]
**singleEmploymentRelationship** | [**\SynergiTech\Staffology\Model\PensionSingleEmploymentRelationship**](PensionSingleEmploymentRelationship.md) |  | [optional]
**subtractBasicRateTax** | **bool** |  | [optional]
**tierablePayCustomPayCodes** | **string[]** | If UseCustomPayCodesForTierablePay is set to true then this contains a list of PayCodes.Code  that we&#39;ll treat as being tierable. | [optional]
**tierablePayPayCodeSetUniqueId** | **string** |  | [optional]
**tierablePayPayCodeType** | [**\SynergiTech\Staffology\Model\PensionPayCode**](PensionPayCode.md) |  | [optional]
**useCustomPayCodes** | **bool** | If set to true then rather than using the setting on the PayCode to determine if the pay is pensionable  we&#39;ll instead treat it as pensionable if the Code is included in CustomPayCodes | [optional]
**useCustomPayCodesForTierablePay** | **bool** | If set to true then rather than using the setting on the PayCode to determine if the pay is tierable  we&#39;ll instead treat it as tierable if the Code is included in TierablePayCustomPayCodes | [optional]
**workerGroups** | [**\SynergiTech\Staffology\Model\WorkerGroup[]**](WorkerGroup.md) | A list of WorkerGroups for this Pension. There must always be at least one WorkerGroup | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
