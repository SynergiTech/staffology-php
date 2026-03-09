# # Tenant

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**appName** | **string** |  | [optional]
**approveNewUsers** | **bool** |  | [optional]
**billingSettings** | [**\SynergiTech\Staffology\Model\TenantBillingSettings**](TenantBillingSettings.md) |  | [optional]
**brandCode** | **string** | [readonly] | [optional]
**cssColorsFile** | **string** | [readonly] | [optional]
**cssFile** | **string** | [readonly] | [optional]
**disableEvc** | **bool** | Indicates whether FPS should be submitted to EVC for employees/employers under this tenant. | [optional]
**enableAdminsToManageReportWriter** | **bool** | Indicates whether all Admin users of a tenant can manage report templates. | [optional]
**enableBureauFeatures** | **bool** |  | [optional]
**enableReportWriterFeature** | **bool** | Indicates if the Report Writer feature is enabled for the tenant. | [optional]
**favIcon** | **string** | [readonly] | [optional]
**headContent** | **string** |  | [optional]
**helpUrl** | **string** |  | [optional]
**homeImgUrl** | **string** | [readonly] | [optional]
**homeUrl** | **string** |  | [optional]
**htmlInsertions** | [**\SynergiTech\Staffology\Model\TenantHtmlInsertion[]**](TenantHtmlInsertion.md) |  | [optional]
**id** | **string** | [readonly] The unique id of the object | [optional] [readonly]
**logOutUrl** | **string** |  | [optional]
**loginImgUrl** | **string** | [readonly] | [optional]
**mailSettings** | [**\SynergiTech\Staffology\Model\MailSettings**](MailSettings.md) |  | [optional]
**mailingList** | **bool** |  | [optional]
**newUserSignupEmail** | **string** |  | [optional]
**requireDdMandateBeforeAllowingBillableActivity** | **bool** |  | [optional]
**signupUrl** | **string** |  | [optional]
**supportEmail** | **string** |  | [optional]
**tenantOwnsBilling** | **bool** | [readonly] | [optional]
**termsUrl** | **string** |  | [optional]
**usersCanManageAccountSecuritySettings** | **bool** | If the users are allowed manage their own account security settings through a page or portal defined by their current authentication provider | [optional]
**whiteLabelMode** | **bool** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
