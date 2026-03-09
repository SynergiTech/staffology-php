# # WorkerGroup

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**additionalVoluntaryContribution** | **float** | Any additional voluntary amount the employee contributes towards the pension. Could be a percentage or a fixed amount depending on AvcIsPercentage. | [optional]
**assumedPensionablePay** | [**\SynergiTech\Staffology\Model\AssumedPensionablePay**](AssumedPensionablePay.md) |  | [optional]
**avcIsPercentage** | **bool** | Determines whether the Value of the Additional Voluntary Contribution is a fixed amount or a percentage, | [optional]
**contributionLevelType** | [**\SynergiTech\Staffology\Model\PensionContributionLevelType**](PensionContributionLevelType.md) |  | [optional]
**customThreshold** | **bool** |  | [optional]
**employeeContribution** | **float** |  | [optional]
**employeeContributionIsPercentage** | **bool** |  | [optional]
**employerContribution** | **float** |  | [optional]
**employerContributionIncludesNiSaving** | **bool** | Employer Contribution includes the Employers NI saving | [optional]
**employerContributionIsPercentage** | **bool** |  | [optional]
**employerContributionNiSaving** | **float** | Employers NI Saving | [optional]
**employerContributionNiSavingPercentage** | **float** | Increase Employer Contribution by this percentage of the Employers NI saving | [optional]
**employerContributionTopUpPercentage** | **float** | Increase Employer Contribution by this percentage of the Employee Contribution | [optional]
**employerReference** | **string** |  | [optional]
**id** | **string** | [readonly] The unique id of the object | [optional] [readonly]
**isAvc** | **bool** | Determines whether the workergroup uses additonal voluntary contributions.  This property will automatically be set to true for the following Contribution Level Types: TpFasterAccrual, TpAdditionalPensionContributions, TpActuariallyAdjustedBenefits, TpFamilyBenefits, tpPastAddedYears, tpHigherSalaries, tpPreston, tpElectedFurtherEmployment, LgpsAdditionalPensionContributions, LgpsSharedAdditionalPensionContributions, LgpsAdditionalRegularContributions, LgpsAddedYearsContributions, LgpsSharedAdditionalPensionLumpSump, LgpsPartTimeBuyBack, PrudentialAVC. | [optional]
**lgpsFund** | [**\SynergiTech\Staffology\Model\LgpsFund**](LgpsFund.md) |  | [optional]
**localAuthorityNumber** | **string** | Only applicable if ContributionLevelType is TeachersPensionEnglandAndWales | [optional]
**lowerLimit** | **float** |  | [optional]
**matIdentifier** | **string** | Only applicable if ContributionLevelType is TeachersPensionEnglandAndWales | [optional]
**matUniqueNumber** | **string** | Only applicable if ContributionLevelType is TeachersPensionEnglandAndWales | [optional]
**name** | **string** |  |
**papdisGroup** | **string** |  | [optional]
**papdisSubGroup** | **string** |  | [optional]
**payslipDescription** | **string** | Used for overwriting the pension description that is displayed on the payslip | [optional]
**pensionablePayDefinition** | [**\SynergiTech\Staffology\Model\PensionablePayDefinition**](PensionablePayDefinition.md) |  | [optional]
**schoolEmployerType** | **string** | Only applicable if ContributionLevelType is TeachersPensionEnglandAndWales | [optional]
**upperLimit** | **float** |  | [optional]
**workerGroupId** | **string** | [readonly] | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
