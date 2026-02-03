# # PaymentsCsvMappingColumn

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **string** |  | [optional]
**colIndex** | **int** |  | [optional]
**isMultiplier** | **bool** |  | [optional]
**isNetToGross** | **bool** |  | [optional]
**isReferenceOnly** | **bool** | If set to true then no PayCode is mapped and this column is just for on-screen refernece only | [optional]
**rateColIndex** | **int** | If the mapping IsMultiplier, then this optionally specifies another column from which to get the value | [optional]
**shouldSerializeRateColIndex** | **bool** |  | [optional] [readonly]
**title** | **string** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
