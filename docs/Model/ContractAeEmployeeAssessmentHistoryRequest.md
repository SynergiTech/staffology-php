# # ContractAeEmployeeAssessmentHistoryRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | [**\SynergiTech\Staffology\Model\AeAction**](AeAction.md) |  | [optional]
**actionDate** | **\DateTime** | The date when the action was applied, if applicable. | [optional]
**age** | **int** | The employee&#39;s age at the time of assessment. | [optional]
**assessmentDate** | **\DateTime** | The actual date the assessment was performed. | [optional]
**isJointAssessment** | **bool** | Is this a joint assessment with another role | [optional]
**isLatestVersion** | **bool** | Is the latest version of this assessment | [optional]
**isNewPension** | **bool** | Is this assessment resulting in a new pension | [optional]
**letter** | [**\SynergiTech\Staffology\Model\AeLetter**](AeLetter.md) |  | [optional]
**letterExternalDataProviderId** | [**\SynergiTech\Staffology\Model\ExternalDataProviderId**](ExternalDataProviderId.md) |  | [optional]
**letterSentDate** | **\DateTime** | The date the letter was sent to employee, if applicable. | [optional]
**letterSentType** | [**\SynergiTech\Staffology\Model\AeLetterSentType**](AeLetterSentType.md) |  | [optional]
**lowerEarningsThreshold** | **float** | The Lower Earnings Threshold applicable for the assessment period. | [optional]
**payRunId** | **string** | The unique identifier of the Pay Run associated with this assessment. | [optional]
**pensionId** | **string** | The unique identifier of the pension associated with this assessment, if applicable. | [optional]
**pensionSchemeId** | **string** | The unique identifier of the pension scheme associated with this assessment, if applicable. | [optional]
**periodEndDate** | **\DateTime** | The end date of the pay reference period for which this assessment applies. | [optional]
**periodStartDate** | **\DateTime** | The start date of the pay reference period for which this assessment applies. | [optional]
**qualifyingThreshold** | **float** | The Qualifying Earnings Threshold (or Auto-Enrolment Trigger) applicable for the assessment period. | [optional]
**reason** | [**\SynergiTech\Staffology\Model\AeReason**](AeReason.md) |  | [optional]
**reenrolmentDate** | **\DateTime** | Re-enrolment date if assessment occurs during re-enrolment period | [optional]
**roleId** | **string** | The unique identifier of the Role associated with this assessment. | [optional]
**status** | [**\SynergiTech\Staffology\Model\AeStatus**](AeStatus.md) |  | [optional]
**version** | **int** | The version of this assessment in the current pay run | [optional]
**workerGroupId** | **string** | The unique identifier of the worker group with this assessment, if applicable. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
