# # UsageBill

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accountingCustomerId** | **string** |  | [optional]
**accountingInvoiceId** | **string** |  | [optional]
**accountingInvoiceLink** | **string** |  | [optional]
**discount** | **float** |  | [optional]
**id** | **string** | [readonly] The unique id of the object | [optional] [readonly]
**month** | **int** |  | [optional]
**monthlyMinimum** | **float** | This is actually an offset against the NetCost and doesn&#39;t contain the full MonthlyMinimum. | [optional]
**netCost** | **float** | Net cost of any payslips, or the Pricing Table minimum, whichever is greater. | [optional]
**paid** | **bool** |  | [optional]
**partnerDiscountAmount** | **float** |  | [optional]
**payslipCount** | **int** |  | [optional]
**previouslyBilledPayslipCount** | **int** | The number of payslips that appear in the usage, but were billed in a previous period | [optional]
**total** | **float** |  | [optional] [readonly]
**usage** | [**\SynergiTech\Staffology\Model\Item[]**](Item.md) |  | [optional]
**useNetSuite** | **bool** |  | [optional]
**year** | **int** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
