# # PayOptions

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**autoAdjustForLeave** | **bool** | This sets whether the PayLine should be automatically adjusted or not for:  Leave Entries;  Starters/Leavers;  PayLine effectiveFrom and effectiveTo values falling mid-way through a PayRun | [optional]
**baseDailyRate** | **float** | This property is used to calculate values for PayCodes that are set as multiples of   the employees base daily rate. Eg sick.  If this is set as zero then we&#39;ll attempt to calculate a value based on the other fields | [optional]
**baseHourlyRate** | **float** | This property is used to calculate values for PayCodes that are set as multiples of   the employees base hourly rate. Eg Overtime.  If this is set as zero then we&#39;ll attempt to calculate a value based on the other fields | [optional]
**basicPay** | **float** | The amount of basic pay the Employee is regularly paid each period  This amount is the combined total of all pay elements that contribute to basic pay | [optional]
**basis** | [**\SynergiTech\Staffology\Model\PayBasis**](PayBasis.md) |  | [optional]
**excludedRegularPayLines** | [**\SynergiTech\Staffology\Model\PayLine[]**](PayLine.md) | These used to store the PayLines that have been excluded from RegularPaylines. | [optional]
**fpsFields** | [**\SynergiTech\Staffology\Model\FpsFields**](FpsFields.md) |  | [optional]
**mapsMiles** | **int** | The number of miles to pay for as Mileage Allowance Payments | [optional]
**method** | [**\SynergiTech\Staffology\Model\PayMethod**](PayMethod.md) |  | [optional]
**mileageVehicleType** | [**\SynergiTech\Staffology\Model\MileageVehicleType**](MileageVehicleType.md) |  | [optional]
**nationalMinimumWage** | **bool** |  | [optional]
**niTable** | **string** |  | [optional]
**ordinal** | **int** | Indicates whether to use first, second, third (etc) PaySchedule for this PayPeriod. | [optional]
**payAmount** | **float** | The amount the Employee is regularly paid each period | [optional]
**payAmountMultiplier** | **float** | This property is irrelevant if the basis is Monthly.  But if the basis is Daily or Hourly then this property sets how many days/hours the employee should be paid for in the period. | [optional]
**payCode** | **string** | If you want the Employees pay to be allocated to a code other than BASIC, specify it here | [optional]
**period** | [**\SynergiTech\Staffology\Model\PayPeriods**](PayPeriods.md) |  | [optional]
**regularPayLines** | [**\SynergiTech\Staffology\Model\PayLine[]**](PayLine.md) | These are used to make additions/deductions to the pay for this Employee.  You do not need to include Pension, Tax, NI,  Loan Repayments, etc as these will all be automatically created. | [optional]
**tags** | **string[]** |  | [optional]
**taxAndNi** | [**\SynergiTech\Staffology\Model\TaxAndNi**](TaxAndNi.md) |  | [optional]
**withholdTaxRefundIfPayIsZero** | **bool** | If you don&#39;t want negative PAYE values when the Gross pay is zero, set this to true | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
