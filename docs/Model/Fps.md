# # Fps

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**correctionEmployees** | **int[]** |  | [optional]
**employeeCount** | **int** |  | [optional]
**employerReferences** | [**\SynergiTech\Staffology\Model\EmpRefs**](EmpRefs.md) |  | [optional]
**fullPaymentSubmission** | [**\SynergiTech\Staffology\Model\FullPaymentSubmission**](FullPaymentSubmission.md) |  | [optional]
**govTalkSubmission** | [**\SynergiTech\Staffology\Model\GovTalkSubmission**](GovTalkSubmission.md) |  | [optional]
**iRmark** | **string** |  | [optional]
**id** | **string** | [readonly] The unique id of the object | [optional] [readonly]
**isCorrection** | **bool** |  | [optional]
**lateReason** | [**\SynergiTech\Staffology\Model\FpsLateReason**](FpsLateReason.md) |  | [optional]
**overridePaymentDate** | **\DateTime** | If a value if provided here then it will be used in place of the actual PaymentDate on the FPS.  The value must fall in to the same Tax Period as the PaymentDate | [optional]
**payRunVersion** | **int** | The supplementary pay run version of this FPS. | [optional]
**paymentDate** | **\DateTime** |  | [optional]
**supersededCount** | **int** | The number of payments on this FPS that have been superseded by later versions | [optional]
**taxYear** | [**\SynergiTech\Staffology\Model\TaxYear**](TaxYear.md) |  | [optional]
**validationWarnings** | [**\SynergiTech\Staffology\Model\RtiValidationWarning[]**](RtiValidationWarning.md) |  | [optional] [readonly]
**versions** | [**\SynergiTech\Staffology\Model\FpsPriorVersion[]**](FpsPriorVersion.md) | If any of the payments on this FPS appear on another FPS then  then there will be an entry here for each of them.  If there is an entry where the FpsId matches this FPS then that means the FpsEmployee on this Fps  is itself a prior version (ie, it&#39;s been superseded) | [optional]
**xml** | **string** | This property will soon be removed and should not be used.  There is now a dedicated API endpoint for retrieving the XML for a submission. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
