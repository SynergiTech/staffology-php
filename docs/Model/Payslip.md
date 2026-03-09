# # Payslip

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allowanceNote** | **string** | [readonly] Details of remaining allowance to show on payslip | [optional]
**costCentres** | [**\SynergiTech\Staffology\Model\StringDecimalKeyValuePair[]**](StringDecimalKeyValuePair.md) | The employees Cost Centre Membership(s) only populated when creating journals | [optional]
**departmentMemberships** | [**\SynergiTech\Staffology\Model\DepartmentMembership[]**](DepartmentMembership.md) | The Employee Department Membership(s) by role only populated when creating journals | [optional]
**depts** | [**\SynergiTech\Staffology\Model\StringDecimalKeyValuePair[]**](StringDecimalKeyValuePair.md) | The employees Department Membership(s) at the time the payrun was finalised | [optional]
**employee** | [**\SynergiTech\Staffology\Model\Item**](Item.md) |  | [optional]
**employeeCostCentres** | [**\SynergiTech\Staffology\Model\EmployeeCostCentre[]**](EmployeeCostCentre.md) | The Employee Cost Centre Membership(s) by role only populated when creating journals | [optional]
**employeePensionContributions** | [**array<string,\SynergiTech\Staffology\Model\DecimalDecimalBooleanPensionRuleValueTuple>**](DecimalDecimalBooleanPensionRuleValueTuple.md) | Dictionary of Pension Contributions(s) Keyed on PensionId containing Employee Pension and AVC Contribution(s) Bfd, AVC indicator and pension rule | [optional]
**employeeRoleAnalysisCategoryCodes** | [**\SynergiTech\Staffology\Model\EmployeeRoleAnalysisCategoryCode[]**](EmployeeRoleAnalysisCategoryCode.md) | The EmployeeRoleAnalysisCategoryCodes only populated when creating journals | [optional]
**employer** | [**\SynergiTech\Staffology\Model\Item**](Item.md) |  | [optional]
**employerAddress** | [**\SynergiTech\Staffology\Model\Address**](Address.md) |  | [optional]
**employerNi** | **float** | [readonly] The Employer NI Contribution amount | [optional]
**employerPensionContribs** | **float** | [readonly] The Employer Pension Contribution Amount | [optional]
**employerPensionContributions** | [**\SynergiTech\Staffology\Model\EmployerPensionContribution[]**](EmployerPensionContribution.md) | [readonly] The list of Employer Pension Contribution(s) | [optional]
**employmentDetails** | [**\SynergiTech\Staffology\Model\EmploymentDetails**](EmploymentDetails.md) |  | [optional]
**from** | **\DateTime** | [readonly] The start date of the period this Payslip covers. | [optional]
**hmrcDetails** | [**\SynergiTech\Staffology\Model\HmrcDetails**](HmrcDetails.md) |  | [optional]
**isClosed** | **bool** | [readonly] Indicates if the Payrun has been finalised | [optional]
**isSupplementary** | **bool** | Indicates if this payslip is for a supplementary pay run | [optional]
**lines** | [**\SynergiTech\Staffology\Model\PayslipLine[]**](PayslipLine.md) | [readonly] The lines to display on the Payslip | [optional]
**logoUrl** | **string** | [readonly] The Logo to include on the payslip | [optional]
**note** | **string** | [readonly] Any note that should appear on the payslip | [optional]
**originalPayRunPaymentDate** | **\DateTime** | Original PayRun&#39;s Payment Date | [optional]
**payOptions** | [**\SynergiTech\Staffology\Model\PayOptions**](PayOptions.md) |  | [optional]
**payPeriod** | [**\SynergiTech\Staffology\Model\PayPeriods**](PayPeriods.md) |  | [optional]
**paymentDate** | **\DateTime** | [readonly] The date the Employee will be paid on | [optional]
**pensionContributionsByRole** | [**\SynergiTech\Staffology\Model\Item[]**](Item.md) | The Pension Employer contribution by role only populated when creating journals | [optional]
**period** | **string** | [readonly] A description of the period that Payslip relates to. | [optional]
**periodNumber** | **int** |  | [optional]
**personalDetails** | [**\SynergiTech\Staffology\Model\PersonalDetails**](PersonalDetails.md) |  | [optional]
**taxYear** | [**\SynergiTech\Staffology\Model\TaxYear**](TaxYear.md) |  | [optional]
**to** | **\DateTime** | [readonly] The end date of the period this Payslip covers. | [optional]
**totals** | [**\SynergiTech\Staffology\Model\PayRunTotals**](PayRunTotals.md) |  | [optional]
**totalsYtd** | [**\SynergiTech\Staffology\Model\PayRunTotals**](PayRunTotals.md) |  | [optional]
**umbrellaPayment** | [**\SynergiTech\Staffology\Model\UmbrellaPayment**](UmbrellaPayment.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
