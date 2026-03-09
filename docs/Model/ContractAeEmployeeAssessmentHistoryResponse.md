# # ContractAeEmployeeAssessmentHistoryResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | [**\SynergiTech\Staffology\Model\AeAction**](AeAction.md) |  | [optional]
**actionDate** | **\DateTime** | The date when the action was created | [optional]
**age** | **int** | Employee&#39;s age at the time of assessment | [optional]
**assessmentDate** | **\DateTime** | Assessment date | [optional]
**employeeId** | **string** | The employee ID associated with this assessment | [optional]
**employeeRoleId** | **string** | Employee role ID associated with this assessment, if applicable | [optional]
**endDate** | **\DateTime** | End date of assessment period | [optional]
**isJointAssessment** | **bool** | Is this a joint assessment with another role | [optional]
**isNewPension** | **bool** | Is this assessment resulting in a new pension | [optional]
**letter** | [**\SynergiTech\Staffology\Model\AeLetter**](AeLetter.md) |  | [optional]
**letterExternalDataProviderId** | [**\SynergiTech\Staffology\Model\ExternalDataProviderId**](ExternalDataProviderId.md) |  | [optional]
**letterSentDate** | **\DateTime** | The Date the letter was sent, if applicable | [optional]
**letterSentType** | [**\SynergiTech\Staffology\Model\AeLetterSentType**](AeLetterSentType.md) |  | [optional]
**lowerEarningsThreshold** | **float** | Lower earnings threshold for the assessment period | [optional]
**payRunId** | **string** | The pay run ID that triggered this assessment (optional) | [optional]
**pensionId** | **string** | The unique identifier of the pension associated with this assessment, if applicable. | [optional]
**pensionSchemeId** | **string** | The unique identifier of the pension scheme associated with this assessment, if applicable. | [optional]
**qualifyingThreshold** | **float** | Qualifying threshold for the assessment period | [optional]
**reEnrolmentDate** | **\DateTime** | Re-enrolment date if assessment occurs during re-enrolment period | [optional]
**reason** | [**\SynergiTech\Staffology\Model\AeReason**](AeReason.md) |  | [optional]
**startDate** | **\DateTime** | Start date of assessment period | [optional]
**status** | [**\SynergiTech\Staffology\Model\AeStatus**](AeStatus.md) |  | [optional]
**workerGroupId** | **string** | The worker group ID associated with this assessment, if applicable. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
