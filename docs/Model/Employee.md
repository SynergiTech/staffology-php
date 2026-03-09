# # Employee

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**aeNotEnroledWarning** | **bool** | [readonly] If true then the employee should be enrolled in an Auto Enrolment Qualifying pension but isn&#39;t | [optional] [readonly]
**aggregatedServiceDate** | **\DateTime** |  | [optional]
**autoEnrolment** | [**\SynergiTech\Staffology\Model\AutoEnrolment**](AutoEnrolment.md) |  | [optional]
**bankDetails** | [**\SynergiTech\Staffology\Model\BankDetails**](BankDetails.md) |  | [optional]
**defaultPensionSchemeName** | **string** |  | [optional]
**defaultPensionSchemeUniqueId** | **string** |  | [optional]
**defaultWorkerGroupName** | **string** |  | [optional]
**defaultWorkerGroupUniqueId** | **string** |  | [optional]
**employmentDetails** | [**\SynergiTech\Staffology\Model\EmploymentDetails**](EmploymentDetails.md) |  | [optional]
**evcId** | **string** | If set then this will be used as the EmployeeIDFromProduct sent to EVC in place of the standard EmployeeId. | [optional]
**holidaySchemeUniqueId** | **string** |  | [optional]
**id** | **string** | [readonly] The unique id of the object | [optional] [readonly]
**leaveHolidayAccrualDefaultRateType** | [**\SynergiTech\Staffology\Model\HolidayAccrualDefaultRateType**](HolidayAccrualDefaultRateType.md) |  | [optional]
**leaveSettings** | [**\SynergiTech\Staffology\Model\LeaveSettings**](LeaveSettings.md) |  | [optional]
**payOptions** | [**\SynergiTech\Staffology\Model\PayOptions**](PayOptions.md) |  | [optional]
**personalDetails** | [**\SynergiTech\Staffology\Model\PersonalDetails**](PersonalDetails.md) |  | [optional]
**rightToWork** | [**\SynergiTech\Staffology\Model\RightToWork**](RightToWork.md) |  | [optional]
**sourceSystemId** | **string** | [readonly] Can only be given a value when the employee is created. It can then never be changed.  Used by external systems so they can store an immutable reference | [optional]
**status** | [**\SynergiTech\Staffology\Model\EmployeeStatus**](EmployeeStatus.md) |  | [optional]
**tags** | **string[]** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
