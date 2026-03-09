# SynergiTech\Staffology\AeAssessmentApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**assessAeAssessment()**](AeAssessmentApi.md#assessAeAssessment) | **POST** /aeemployeeassessment | Assess an employee |


## `assessAeAssessment()`

```php
assessAeAssessment($contractAeEmployeeAssessmentRequest): \SynergiTech\Staffology\Model\ContractAeEmployeeAssessmentResponse[]
```

Assess an employee

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: Basic
$config = SynergiTech\Staffology\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');


$apiInstance = new SynergiTech\Staffology\Api\AeAssessmentApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$contractAeEmployeeAssessmentRequest = new \SynergiTech\Staffology\Model\ContractAeEmployeeAssessmentRequest(); // \SynergiTech\Staffology\Model\ContractAeEmployeeAssessmentRequest | The request containing all of the data required to perform an assessment

try {
    $result = $apiInstance->assessAeAssessment($contractAeEmployeeAssessmentRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AeAssessmentApi->assessAeAssessment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **contractAeEmployeeAssessmentRequest** | [**\SynergiTech\Staffology\Model\ContractAeEmployeeAssessmentRequest**](../Model/ContractAeEmployeeAssessmentRequest.md)| The request containing all of the data required to perform an assessment | [optional] |

### Return type

[**\SynergiTech\Staffology\Model\ContractAeEmployeeAssessmentResponse[]**](../Model/ContractAeEmployeeAssessmentResponse.md)

### Authorization

[Basic](../../README.md#Basic)

### HTTP request headers

- **Content-Type**: `application/*+json`, `application/json`, `application/json-patch+json`, `text/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
