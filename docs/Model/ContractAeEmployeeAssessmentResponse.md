# # ContractAeEmployeeAssessmentResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | [**\SynergiTech\Staffology\Model\AeAction**](AeAction.md) |  | [optional]
**actionDate** | **\DateTime** | The date the action will happen | [optional]
**assessmentDate** | **\DateTime** | The date of the assessment | [optional]
**earnings** | **float** | The earnings used in the assessment | [optional]
**explanation** | **string** | The optional explanation for the assessment | [optional]
**isCurrentPayRun** | **bool** | If it is an assessment for the current pay run | [optional]
**isJointAssessment** | **bool** | If it is an assessment joint with another role | [optional]
**isNewPension** | **bool** | The pension the role will be enrolled into is a new pension | [optional]
**isPreviousPayRun** | **bool** | If it is an assessment for the previous pay run | [optional]
**letter** | [**\SynergiTech\Staffology\Model\AeLetter**](AeLetter.md) |  | [optional]
**letterExternalDataProviderId** | [**\SynergiTech\Staffology\Model\ExternalDataProviderId**](ExternalDataProviderId.md) |  | [optional]
**letterSentDate** | **\DateTime** | The Date the letter was sent, if applicable | [optional]
**letterSentType** | [**\SynergiTech\Staffology\Model\AeLetterSentType**](AeLetterSentType.md) |  | [optional]
**pensionId** | **string** | The pension the role will be enrolled into, if applicable | [optional]
**pensionSchemeId** | **string** | The pension scheme the role will be enrolled into, if applicable | [optional]
**qualifyingEarnings** | **float** | The qualifying earnings used in the assessment | [optional]
**reason** | [**\SynergiTech\Staffology\Model\AeReason**](AeReason.md) |  | [optional]
**reenrolmentDate** | **\DateTime** | Re-enrolment date if a re-enrolment period | [optional]
**roleId** | **string** | The employee role the assessment relates to, if applicable | [optional]
**status** | [**\SynergiTech\Staffology\Model\AeStatus**](AeStatus.md) |  | [optional]
**version** | **int** | The version of this assessment in the current pay run | [optional]
**workerGroupId** | **string** | The worker group the role will be enrolled into, if applicable | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
