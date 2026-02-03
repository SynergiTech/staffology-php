# # ContractWorkingPatternResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bankHolidayDates** | **\DateTime[]** | [readonly] The dates that are classed as Bank Holidays for this Working Pattern | [optional]
**bankHolidays** | [**\SynergiTech\Staffology\Model\BankHolidayCollection**](BankHolidayCollection.md) |  | [optional]
**contractedWeeks** | **float** | The amount of weeks an employee works, utilise for employees who aren&#39;t working full time.  If Null then the default is used. | [optional]
**displayName** | **string** |  | [optional] [readonly]
**effectiveFrom** | **\DateTime** |  | [optional]
**fri** | **float** |  | [optional]
**fullTimeContractedHours** | **float** | The amount of hours an employee works (Full Time). If Null then the default is used. | [optional]
**fullTimeContractedWeeks** | **float** | The amount of weeks an employee works (Full Time). If Null then the default is used. | [optional]
**id** | **string** |  | [optional]
**isDefault** | **bool** |  | [optional]
**mon** | **float** |  | [optional]
**proRataRule** | [**\SynergiTech\Staffology\Model\ProRataRule**](ProRataRule.md) |  | [optional]
**sat** | **float** |  | [optional]
**shiftWorkingPatternDays** | [**\SynergiTech\Staffology\Model\ContractShiftWorkingPatternDayResponse[]**](ContractShiftWorkingPatternDayResponse.md) |  | [optional]
**sun** | **float** |  | [optional]
**thu** | **float** |  | [optional]
**title** | **string** |  |
**totalHours** | **float** |  | [optional] [readonly]
**tue** | **float** |  | [optional]
**wed** | **float** |  | [optional]
**workingPatternHoursType** | [**\SynergiTech\Staffology\Model\WorkingPatternHoursType**](WorkingPatternHoursType.md) |  | [optional]
**workingPatternType** | [**\SynergiTech\Staffology\Model\WorkingPatternType**](WorkingPatternType.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
