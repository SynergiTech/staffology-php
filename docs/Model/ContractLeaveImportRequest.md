# # ContractLeaveImportRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**assumedPensionablePay** | **float** | Assumed Pensionable Pay (APP) is an average figure, calculated as the average pay in the 3 months  (or 12 weeks if weekly/fortnightly/fourweekly paid) before the absence | [optional]
**automaticAPPCalculation** | **bool** | If set to True then we&#39;ll automatically calculate the AssumedPensionablePay.   Set it to false if you want to manually provide a figure that overrides our calculations | [optional]
**automaticAWECalculation** | **bool** | Automatic Average Weekly Earnings. | [optional]
**averageWeeklyEarnings** | **float** | The employees average weekly earnings. | [optional]
**calculationType** | [**\SynergiTech\Staffology\Model\LeaveCalculationType**](LeaveCalculationType.md) |  | [optional]
**from** | **\DateTime** | The first day of Leave. | [optional]
**historicLeaveRequiresProcessing** | **bool** | Only used during the creation of historical SSP.  When creating historical SSP, this will determine whether to pay that leave in the next PayRun. | [optional]
**offsetPay** | **bool** | Top-up pay to usual amongst (offsetting) | [optional]
**openEndedAbsence** | **bool** | Open Ended Absence | [optional]
**pay** | [**\SynergiTech\Staffology\Model\LeavePayType**](LeavePayType.md) |  | [optional]
**paySSPInAddition** | **bool** | Only provided when the leave type is &#39;Sick&#39; and the payment type is &#39;Custom&#39;. | [optional]
**payrollCode** | **string** | Payroll Code | [optional]
**percentOfPay** | **float** | Only provided when the leave type is &#39;Sick&#39; and the payment type is &#39;Custom&#39;. | [optional]
**strikeHoursToDeduct** | **float** | Only provided when the leave type is &#39;StrikeAction&#39; and the calculation type is &#39;SpecifyHours&#39;. | [optional]
**to** | **\DateTime** | The last day of Leave. | [optional]
**type** | [**\SynergiTech\Staffology\Model\LeaveType**](LeaveType.md) |  | [optional]
**useAssumedPensionablePay** | **bool** | Only provided when the leave type is &#39;Sick&#39; and the payment type is &#39;Custom&#39;, &#39;Occupational Policy&#39; or &#39;Statutory Pay&#39;. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
