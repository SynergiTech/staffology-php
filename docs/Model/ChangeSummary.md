# # ChangeSummary

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**actionPerformed** | [**\SynergiTech\Staffology\Model\AuditEventAction**](AuditEventAction.md) |  | [optional]
**actionPerformedBy** | **string** |  | [optional]
**actionPerformedOn** | **string** |  | [optional]
**auditId** | **string** |  | [optional]
**changeType** | **string** |  | [optional]
**date** | **\DateTime** |  | [optional]
**displayName** | **string** |  | [optional]
**employeeFirstName** | **string** |  | [optional]
**employeeLastName** | **string** |  | [optional]
**employeeUniqueId** | **string** | Unique id of the employee this operation belongs to | [optional]
**employerUniqueId** | **string** | Unique id of the employer this operation belongs to | [optional]
**entityId** | **string** | Id of the underlying entity | [optional]
**entityType** | [**\SynergiTech\Staffology\Model\EntityType**](EntityType.md) |  | [optional]
**id** | **string** |  | [optional]
**modifications** | [**\SynergiTech\Staffology\Model\FieldModification[]**](FieldModification.md) |  | [optional]
**name** | **string** |  | [optional] [readonly]
**parentEventType** | **string** |  | [optional]
**payRunPeriod** | **int** |  | [optional]
**previousAuditId** | **string** | This Id is used to delete the previous audit entry once the change summary entry is created  for the modifications between the current and the previous audit entry. | [optional]
**uniqueId** | **string** | Unique id of the owner this request belongs to | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
