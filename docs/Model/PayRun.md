# # PayRun

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**autoPilotCloseDate** | **\DateTime** | [readonly] If AutoPilot is enabled in the AutomationSettings for the Employer then this property will tell you when  the payrun will be automatically closed | [optional]
**dateClosed** | **\DateTime** |  | [optional]
**description** | **string** | Description of the current version of the PayRun. | [optional]
**employeeCount** | **int** | [readonly] The number of Employees included in this PayRun (including any CIS Subcontractors) | [optional]
**endDate** | **\DateTime** | [readonly] The end date of the period this PayRun covers | [optional]
**entries** | [**\SynergiTech\Staffology\Model\Item[]**](Item.md) | [readonly] The PayRunEntries that make up this PayRun.  This is populate automatically when you start a PayRun. | [optional]
**isClosed** | **bool** | [readonly] Set to True if the PayRun is Finalised and changes can no longer be made | [optional] [readonly]
**isCombinedPayRun** | **bool** | Indicates if the payRun is a combined pay run or not | [optional]
**isLatestVersion** | **bool** | [readonly] Indicates whether this is the latest version of the PayRun. | [optional]
**isRolledBack** | **bool** | [readonly] Set to True if the PayRun is currently rolled back | [optional]
**navigation** | [**\SynergiTech\Staffology\Model\PayRunEntryNavigation**](PayRunEntryNavigation.md) |  | [optional]
**nonRtiEmployeeCount** | **int** | [readonly] The number of employees excluded from the RTI submission in this PayRun | [optional]
**ordinal** | **int** | [readonly] Indicates whether this uses first, second, third (etc.) PaySchedule for this PayPeriod. | [optional]
**originalPayRunPaymentDate** | **\DateTime** | [readonly] If this PayRun is a supplementary PayRun then this will be the date of the original PayRun&#39;s Payment Date | [optional]
**payPeriod** | [**\SynergiTech\Staffology\Model\PayPeriods**](PayPeriods.md) |  | [optional]
**paymentDate** | **\DateTime** | [readonly] The intended date that Employees will be paid, although this can be changed on a per PayRunEntry basis | [optional]
**payslipScheduledDateTime** | **\DateTime** | The scheduled date time for sending payslips by email. | [optional]
**period** | **int** | [readonly] The period (i.e, Tax Week or Tax Month) that this PayRun is for. | [optional]
**previousVersionTotals** | [**\SynergiTech\Staffology\Model\PayRunTotals**](PayRunTotals.md) |  | [optional]
**startDate** | **\DateTime** | [readonly] The start date of the period this PayRun covers | [optional]
**state** | [**\SynergiTech\Staffology\Model\PayRunState**](PayRunState.md) |  | [optional]
**subContractorCount** | **int** | [readonly] The number of CIS Subcontractors included in this PayRun | [optional]
**taxMonth** | **int** | [readonly] The Tax Month that the Payment Date falls in | [optional]
**taxYear** | [**\SynergiTech\Staffology\Model\TaxYear**](TaxYear.md) |  | [optional]
**totals** | [**\SynergiTech\Staffology\Model\PayRunTotals**](PayRunTotals.md) |  | [optional]
**version** | **int** | [readonly] The version of this PayRun in case any supplementary pay runs have been created for the same period. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
