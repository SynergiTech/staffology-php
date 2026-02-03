# # Benefit

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**assetType** | [**\SynergiTech\Staffology\Model\BenefitDetailsAssetType**](BenefitDetailsAssetType.md) |  | [optional]
**benefitPayrolled** | [**\SynergiTech\Staffology\Model\BenefitPayrolled[]**](BenefitPayrolled.md) |  | [optional]
**bikOutstanding** | **float** | [readonly] | [optional] [readonly]
**car** | [**\SynergiTech\Staffology\Model\BenefitDetailsCar**](BenefitDetailsCar.md) |  | [optional]
**cashEquivalent** | **float** | [readonly] | [optional] [readonly]
**cashEquivalentFuel** | **float** | Only relevant to Benefits with Type Vans | [optional]
**class1AType** | [**\SynergiTech\Staffology\Model\BenefitDetailsClass1AType**](BenefitDetailsClass1AType.md) |  | [optional]
**declarationType** | [**\SynergiTech\Staffology\Model\BenefitDeclarationType**](BenefitDeclarationType.md) |  | [optional]
**description** | **string** | A description of this benefit | [optional]
**employee** | [**\SynergiTech\Staffology\Model\Item**](Item.md) |  | [optional]
**employeeContribution** | **float** |  | [optional]
**endDate** | **\DateTime** | The date the benefits ends if different to the end date of the TaxYear | [optional]
**id** | **string** | [readonly] The unique id of the object | [optional] [readonly]
**isPeriodValue** | **bool** | To be used for the benefit period | [optional]
**loan** | [**\SynergiTech\Staffology\Model\BenefitDetailsLoan**](BenefitDetailsLoan.md) |  | [optional]
**nonClass1AType** | [**\SynergiTech\Staffology\Model\BenefitDetailsNonClass1AType**](BenefitDetailsNonClass1AType.md) |  | [optional]
**openingBalance** | **float** | The amount of benefit paid YTD when setting up a benefit | [optional]
**overrideOpeningBalance** | **bool** | To be used to change the opening balance if the benefit has been payrolled | [optional]
**paid** | **float** | [readonly] | [optional] [readonly]
**paymentType** | [**\SynergiTech\Staffology\Model\BenefitDetailsPaymentType**](BenefitDetailsPaymentType.md) |  | [optional]
**startDate** | **\DateTime** | The date the benefits starts if different to the start date of the TaxYear | [optional]
**taxYear** | [**\SynergiTech\Staffology\Model\TaxYear**](TaxYear.md) |  | [optional]
**tradingOrganisation** | **bool** | Only relevant to Benefits with Type Entertainment | [optional]
**type** | [**\SynergiTech\Staffology\Model\BenefitType**](BenefitType.md) |  | [optional]
**useOfAssetType** | [**\SynergiTech\Staffology\Model\BenefitDetailsUseOfAssetType**](BenefitDetailsUseOfAssetType.md) |  | [optional]
**useProRata** | **bool** | Benefit calculation should be done on pro rata rules | [optional]
**value** | **float** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
