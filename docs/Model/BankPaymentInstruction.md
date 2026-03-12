# # BankPaymentInstruction

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allowsMultiDate** | **bool** | Allows multiple payment dates in the file | [optional]
**bankPayments** | [**\SynergiTech\Staffology\Model\PayRunPayment[]**](PayRunPayment.md) |  | [optional]
**bureauNumber** | **string** | Bureau number to be used if available while sending payment instruction | [optional]
**link** | **string** | [readonly] If available, a link to the payments in an ExternalDataProvider | [optional]
**originator** | [**\SynergiTech\Staffology\Model\BankDetails**](BankDetails.md) |  | [optional]
**serviceUserNumber** | **string** | Service user number to be used while sending payment instruction | [optional]
**status** | [**\SynergiTech\Staffology\Model\BackgroundTaskStatus**](BackgroundTaskStatus.md) |  | [optional]
**statusMessage** | **string** | [readonly] A message to elaborate on the Status | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
