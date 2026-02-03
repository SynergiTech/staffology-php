# # ContractBenefitImportRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**assetType** | [**\SynergiTech\Staffology\Model\BenefitDetailsAssetType**](BenefitDetailsAssetType.md) |  | [optional]
**car** | [**\SynergiTech\Staffology\Model\ContractBenefitCarImportRequest**](ContractBenefitCarImportRequest.md) |  | [optional]
**cashEquivalentFuel** | **float** | Only relevant to Benefits with Type Vans | [optional]
**class1AType** | [**\SynergiTech\Staffology\Model\BenefitDetailsClass1AType**](BenefitDetailsClass1AType.md) |  | [optional]
**declarationType** | [**\SynergiTech\Staffology\Model\BenefitDeclarationType**](BenefitDeclarationType.md) |  | [optional]
**description** | **string** | A description of this benefit | [optional]
**employeeContribution** | **float** | Amount contributed by the employee. | [optional]
**endDate** | **\DateTime** | End date for imported benefit | [optional]
**isPeriodValue** | **bool** | To be used for the benefit period | [optional]
**loan** | [**\SynergiTech\Staffology\Model\ContractBenefitLoanImportRequest**](ContractBenefitLoanImportRequest.md) |  | [optional]
**nonClass1AType** | [**\SynergiTech\Staffology\Model\BenefitDetailsNonClass1AType**](BenefitDetailsNonClass1AType.md) |  | [optional]
**openingBalance** | **float** | The amount of benefit paid YTD when setting up a benefit | [optional]
**overrideOpeningBalance** | **bool** | To be used to change the opening balance if the benefit has been payrolled | [optional]
**paymentType** | [**\SynergiTech\Staffology\Model\BenefitDetailsPaymentType**](BenefitDetailsPaymentType.md) |  | [optional]
**payrollCode** | **string** | The payroll code of the employee to update | [optional]
**startDate** | **\DateTime** | Start date for imported benefit | [optional]
**taxYear** | [**\SynergiTech\Staffology\Model\TaxYear**](TaxYear.md) |  | [optional]
**tradingOrganisation** | **bool** | Only relevant to Benefits with Type Entertainment | [optional]
**type** | [**\SynergiTech\Staffology\Model\BenefitType**](BenefitType.md) |  | [optional]
**uniqueId** | **string** | Optional. If value is provided then update else create benefit. | [optional]
**useOfAssetType** | [**\SynergiTech\Staffology\Model\BenefitDetailsUseOfAssetType**](BenefitDetailsUseOfAssetType.md) |  | [optional]
**useProRata** | **bool** | Benefit calculation should be done on pro rata rules | [optional]
**value** | **float** | The total value of the benefit. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
