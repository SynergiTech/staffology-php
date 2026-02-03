# # ContractPaymentImportRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | **float** | The amount regularly paid to the Employee | [optional]
**contributesToBasicPay** | **bool** | ContributesToBasicPay for imported pay lines  Only import if &#39;Effective date salary changes&#39; is enabled | [optional]
**costCentre** | **string** | Associated costcentre of the employee | [optional]
**days** | **float** | Payment Days | [optional]
**department** | **string** | Associated department of the employee | [optional]
**description** | **string** | Description | [optional]
**effectiveFrom** | **\DateTime** | EffectiveFrom date for imported pay lines | [optional]
**effectiveTo** | **\DateTime** | EffectiveTo date for imported pay lines | [optional]
**hours** | **float** | Payment Hours | [optional]
**isAlreadyPaid** | **bool** | IsAlreadyPaid  Only import if &#39;Effective date salary changes&#39; is enabled | [optional]
**isAutomaticBackPay** | **bool** | IsAutomaticBackPay for imported pay lines   Only import if &#39;Effective date salary changes&#39; is enabled | [optional]
**isNetToGross** | **bool** | IsNetToGross (True/False) | [optional]
**londonAllowance** | [**\SynergiTech\Staffology\Model\LondonAllowanceType**](LondonAllowanceType.md) |  | [optional]
**payCode** | **string** | If you want to override the PayCode used for the Basic Pay then set the code here, otherwise leave this blank and the default will be used. | [optional]
**payGrade** | **string** | PayGrade for imported pay lines   Only import if Pay Spines exist | [optional]
**paySpine** | **string** | PaySpine for imported pay lines  Only import if Pay Spines exist | [optional]
**payrollCode** | **string** | The payroll code of the employee to update | [optional]
**percentage** | **float** | Perentage | [optional]
**proRataAdjustments** | **bool** | ProRataAdjustments (True/False) | [optional]
**roleReference** | **string** | This is the unique reference of the Role that the employee is assigned to.  Only import if &#39;Multi-Role Settings&#39; are enabled | [optional]
**spinalPoint** | **string** | SpinePoint for imported pay lines  Only import if Pay Spines exist | [optional]
**treatAsWhenPaid** | **bool** | Only import if &#39;Education settings&#39; are enabled | [optional]
**uniqueId** | **string** | Optional. If value is provided then update else create payline. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
