# # ContractPersonalDetailsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | [**\SynergiTech\Staffology\Model\ContractAddress**](ContractAddress.md) |  | [optional]
**alternativeEmail** | **string** |  | [optional]
**dateOfBirth** | **\DateTime** |  |
**email** | **string** |  | [optional]
**emailPayslip** | **bool** | If set to true then the employees Payslip will be sent by email when a PayRun is finalised. | [optional]
**emailStatement** | **bool** | Only applicable to CIS Subcontractors. If set to true then we will automatically email a CIS Statement when a CIS300 is accepted. | [optional]
**firstName** | **string** |  | [optional]
**gender** | [**\SynergiTech\Staffology\Model\Gender**](Gender.md) |  |
**lastName** | **string** |  | [optional]
**maritalStatus** | [**\SynergiTech\Staffology\Model\MaritalStatus**](MaritalStatus.md) |  |
**middleName** | **string** |  | [optional]
**mobile** | **string** |  | [optional]
**niNumber** | **string** |  | [optional]
**partnerDetails** | [**\SynergiTech\Staffology\Model\ContractPartnerDetails**](ContractPartnerDetails.md) |  | [optional]
**passportNumber** | **string** |  | [optional]
**pdfPassword** | **string** | Set the password to be used on PDFs. If blank then we&#39;ll create a password based on the PdfPasswordType property. | [optional]
**pdfPasswordType** | [**\SynergiTech\Staffology\Model\PdfPasswordType**](PdfPasswordType.md) |  | [optional]
**photoSasUrl** | **string** |  | [optional]
**photoUrl** | **string** |  | [optional]
**previousSurName** | **string** |  | [optional]
**statePensionAge** | **int** | Automatically calculated. | [optional]
**telephone** | **string** |  | [optional]
**title** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
