# # PayRunJournal

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**csvFormat** | [**\SynergiTech\Staffology\Model\JournalCsvFormat**](JournalCsvFormat.md) |  | [optional]
**date** | **\DateTime** | [readonly] The PaymentDate from the PayRun | [optional]
**lines** | [**\SynergiTech\Staffology\Model\PayRunSummaryLine[]**](PayRunSummaryLine.md) |  | [optional]
**link** | **string** | [readonly] If available, a link to the journal in the ExternalDataProvider | [optional]
**mergeMatchingNominals** | **bool** | [readonly] | [optional]
**ordinal** | **int** | [readonly] | [optional]
**payPeriod** | [**\SynergiTech\Staffology\Model\PayPeriods**](PayPeriods.md) |  | [optional]
**period** | **int** | [readonly] | [optional]
**status** | [**\SynergiTech\Staffology\Model\BackgroundTaskStatus**](BackgroundTaskStatus.md) |  | [optional]
**statusMessage** | **string** | [readonly] A message to elaborate on the Status | [optional]
**taxYear** | [**\SynergiTech\Staffology\Model\TaxYear**](TaxYear.md) |  | [optional]
**title** | **string** | [readonly] The status of the task for posting this journal to an ExternalDataProvider | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
