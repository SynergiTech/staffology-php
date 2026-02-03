# # PapdisEmployee

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**aeStateDate** | **\DateTime** |  | [optional]
**assessment** | [**\SynergiTech\Staffology\Model\PapdisEmployeeAssessment**](PapdisEmployeeAssessment.md) |  | [optional]
**contact** | [**\SynergiTech\Staffology\Model\PapdisEmployeeContact**](PapdisEmployeeContact.md) |  | [optional]
**contractualJoinerIndicator** | **bool** |  | [optional]
**contribution** | [**\SynergiTech\Staffology\Model\PapdisEmployeeContribution**](PapdisEmployeeContribution.md) |  | [optional]
**employeeId** | **string** | [readonly] | [optional]
**employeeRoleUniqueId** | **string** |  | [optional]
**exit** | [**\SynergiTech\Staffology\Model\PapdisEmployeeExit**](PapdisEmployeeExit.md) |  | [optional]
**hasPrevioulyLeftPension** | **bool** | Flag indicating the employee has previously left the pension | [optional]
**id** | **int** | [readonly] | [optional]
**identity** | [**\SynergiTech\Staffology\Model\PapdisEmployeeIdentity**](PapdisEmployeeIdentity.md) |  | [optional]
**isPreviousTaxYearRefund** | **bool** | Indicates whether the employee has a pension refund from the previous tax year. | [optional]
**jobTitle** | **string** |  | [optional]
**lastPaymentDate** | **\DateTime** | The last time the employee was paid | [optional]
**leaveDate** | **\DateTime** |  | [optional]
**name** | [**\SynergiTech\Staffology\Model\PapdisEmployeeName**](PapdisEmployeeName.md) |  | [optional]
**pay** | [**\SynergiTech\Staffology\Model\PapdisEmployeePay**](PapdisEmployeePay.md) |  | [optional]
**payrollCode** | **string** | [readonly] | [optional]
**pensionMemberReference** | **string** |  | [optional]
**pensionUniqueId** | **string** |  | [optional]
**pensionablePayDefinition** | [**\SynergiTech\Staffology\Model\PensionablePayDefinition**](PensionablePayDefinition.md) |  | [optional]
**statePensionAge** | **int** |  | [optional]
**totalPreviousTaxYearRefundEmployeeAmount** | **float** | The total amount of pension refunds paid to the employee,  calculated as the sum of all EmployeeRefund values from applicable PensionRefunds (when IsPreviousTaxYearRefund is enabled). | [optional]
**totalPreviousTaxYearRefundEmployeeAvcAmount** | **float** | The total amount of AVC (Additional Voluntary Contributions) refunds paid to the employee,  calculated as the sum of all AdditionalVoluntaryContribution values from applicable PensionRefunds (when IsPreviousTaxYearRefund is enabled). | [optional]
**totalPreviousTaxYearRefundEmployerAmount** | **float** | The total amount of employer pension refunds,  calculated as the sum of all EmployerRefund values from applicable PensionRefunds (when IsPreviousTaxYearRefund is enabled). | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
