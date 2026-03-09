# SynergiTech\Staffology\AeEmployeeAssessmentApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**assessAeEmployeeAssessment()**](AeEmployeeAssessmentApi.md#assessAeEmployeeAssessment) | **POST** /employers/{employerId}/aeassessments/employees/{employeeId}/assess | Process AE Assessment for Employee during PayRun |
| [**createAeEmployeeAssessmentAeEmployeeAssessment()**](AeEmployeeAssessmentApi.md#createAeEmployeeAssessmentAeEmployeeAssessment) | **POST** /employers/{employerId}/aeassessments/employees/{employeeId}/create | Create employee auto enrolment assessment |
| [**emailAeLetterAeEmployeeAssessment()**](AeEmployeeAssessmentApi.md#emailAeLetterAeEmployeeAssessment) | **POST** /employers/{employerId}/aeassessments/employees/{employeeId}/{id}/letter/email | Email AeLetter |
| [**getAeEmployeeAssessmentsAeEmployeeAssessment()**](AeEmployeeAssessmentApi.md#getAeEmployeeAssessmentsAeEmployeeAssessment) | **GET** /employers/{employerId}/aeassessments/employees/{employeeId}/aeEmployeeAssessments | List employee auto enrolment assessment |
| [**getAeLetterAeEmployeeAssessment()**](AeEmployeeAssessmentApi.md#getAeLetterAeEmployeeAssessment) | **GET** /employers/{employerId}/aeassessments/employees/{employeeId}/{id}/letter | Get AeLetter |
| [**getEmployeeAeAssessmentsHistoryAeEmployeeAssessment()**](AeEmployeeAssessmentApi.md#getEmployeeAeAssessmentsHistoryAeEmployeeAssessment) | **GET** /employers/{employerId}/aeassessments/employees/{employeeId}/assessments | Get Ae Assessments for an employee. |
| [**getEmployeeLettersAeEmployeeAssessment()**](AeEmployeeAssessmentApi.md#getEmployeeLettersAeEmployeeAssessment) | **GET** /employers/{employerId}/aeassessments/employees/{employeeId}/letters/{taxYear} | Get letters for an employee based on tax year |
| [**getLatestAeEmployeeAssessmentByRoleAeEmployeeAssessment()**](AeEmployeeAssessmentApi.md#getLatestAeEmployeeAssessmentByRoleAeEmployeeAssessment) | **GET** /employers/{employerId}/aeassessments/employees/{employeeId}/aeEmployeeAssessments/roles/{employeeRoleId} | Gets employee AE assessment for a specific role. |
| [**getPendingLettersAeEmployeeAssessment()**](AeEmployeeAssessmentApi.md#getPendingLettersAeEmployeeAssessment) | **GET** /employers/{employerId}/aeassessments/letters/pending | Get pending letters for an employer |
| [**getPendingLettersCountAeEmployeeAssessment()**](AeEmployeeAssessmentApi.md#getPendingLettersCountAeEmployeeAssessment) | **GET** /employers/{employerId}/aeassessments/letters/pending/count | Get count of pending pension letters for an employer |
| [**getReenrolmentDatesAeEmployeeAssessment()**](AeEmployeeAssessmentApi.md#getReenrolmentDatesAeEmployeeAssessment) | **GET** /employers/{employerId}/aeassessments/reenrolmentdates | Gets a list of re-enrolment dates for the employer |
| [**markAeLetterAsSentAeEmployeeAssessment()**](AeEmployeeAssessmentApi.md#markAeLetterAsSentAeEmployeeAssessment) | **PUT** /employers/{employerId}/aeassessments/employees/{employeeId}/{id}/letter/sent | Mark Letter as Sent |
| [**markAeLettersAsSentAeEmployeeAssessment()**](AeEmployeeAssessmentApi.md#markAeLettersAsSentAeEmployeeAssessment) | **PUT** /employers/{employerId}/aeassessments/letters/sent | Mark All Letters as Sent |


## `assessAeEmployeeAssessment()`

```php
assessAeEmployeeAssessment($employerId, $employeeId, $payRunId): \SynergiTech\Staffology\Model\ContractAeEmployeeAssessmentHistoryResponse[]
```

Process AE Assessment for Employee during PayRun

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: Basic
$config = SynergiTech\Staffology\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');


$apiInstance = new SynergiTech\Staffology\Api\AeEmployeeAssessmentApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$employerId = 'employerId_example'; // string | The Id of the Employer
$employeeId = 'employeeId_example'; // string | The Id of the Employee
$payRunId = 'payRunId_example'; // string | The Id of the PayRun being assessed

try {
    $result = $apiInstance->assessAeEmployeeAssessment($employerId, $employeeId, $payRunId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AeEmployeeAssessmentApi->assessAeEmployeeAssessment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **employerId** | **string**| The Id of the Employer | |
| **employeeId** | **string**| The Id of the Employee | |
| **payRunId** | **string**| The Id of the PayRun being assessed | [optional] |

### Return type

[**\SynergiTech\Staffology\Model\ContractAeEmployeeAssessmentHistoryResponse[]**](../Model/ContractAeEmployeeAssessmentHistoryResponse.md)

### Authorization

[Basic](../../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createAeEmployeeAssessmentAeEmployeeAssessment()`

```php
createAeEmployeeAssessmentAeEmployeeAssessment($employerId, $employeeId, $contractAeEmployeeAssessmentHistoryRequest): mixed
```

Create employee auto enrolment assessment

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: Basic
$config = SynergiTech\Staffology\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');


$apiInstance = new SynergiTech\Staffology\Api\AeEmployeeAssessmentApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$employerId = 'employerId_example'; // string | The Id of the Employer
$employeeId = 'employeeId_example'; // string | The Id of the Employee
$contractAeEmployeeAssessmentHistoryRequest = new \SynergiTech\Staffology\Model\ContractAeEmployeeAssessmentHistoryRequest(); // \SynergiTech\Staffology\Model\ContractAeEmployeeAssessmentHistoryRequest | The request containing all data required for the employee assessment

try {
    $result = $apiInstance->createAeEmployeeAssessmentAeEmployeeAssessment($employerId, $employeeId, $contractAeEmployeeAssessmentHistoryRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AeEmployeeAssessmentApi->createAeEmployeeAssessmentAeEmployeeAssessment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **employerId** | **string**| The Id of the Employer | |
| **employeeId** | **string**| The Id of the Employee | |
| **contractAeEmployeeAssessmentHistoryRequest** | [**\SynergiTech\Staffology\Model\ContractAeEmployeeAssessmentHistoryRequest**](../Model/ContractAeEmployeeAssessmentHistoryRequest.md)| The request containing all data required for the employee assessment | [optional] |

### Return type

**mixed**

### Authorization

[Basic](../../README.md#Basic)

### HTTP request headers

- **Content-Type**: `application/*+json`, `application/json`, `application/json-patch+json`, `text/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `emailAeLetterAeEmployeeAssessment()`

```php
emailAeLetterAeEmployeeAssessment($employerId, $employeeId, $id): \SynergiTech\Staffology\Model\EmployerEmail
```

Email AeLetter

Send via email letter that needs to be sent to an employee as a result of the assessment.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: Basic
$config = SynergiTech\Staffology\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');


$apiInstance = new SynergiTech\Staffology\Api\AeEmployeeAssessmentApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$employerId = 'employerId_example'; // string | The Id of the Employer to which the Employee belongs
$employeeId = 'employeeId_example'; // string | The Id of the Employee the assessment is for
$id = 'id_example'; // string | The Id of the AeEmployeeAssessmentHistory

try {
    $result = $apiInstance->emailAeLetterAeEmployeeAssessment($employerId, $employeeId, $id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AeEmployeeAssessmentApi->emailAeLetterAeEmployeeAssessment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **employerId** | **string**| The Id of the Employer to which the Employee belongs | |
| **employeeId** | **string**| The Id of the Employee the assessment is for | |
| **id** | **string**| The Id of the AeEmployeeAssessmentHistory | |

### Return type

[**\SynergiTech\Staffology\Model\EmployerEmail**](../Model/EmployerEmail.md)

### Authorization

[Basic](../../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAeEmployeeAssessmentsAeEmployeeAssessment()`

```php
getAeEmployeeAssessmentsAeEmployeeAssessment($employerId, $employeeId): \SynergiTech\Staffology\Model\ContractAeEmployeeAssessmentHistoryResponse[]
```

List employee auto enrolment assessment

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: Basic
$config = SynergiTech\Staffology\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');


$apiInstance = new SynergiTech\Staffology\Api\AeEmployeeAssessmentApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$employerId = 'employerId_example'; // string | The Id of the Employer
$employeeId = 'employeeId_example'; // string | The Id of the Employee

try {
    $result = $apiInstance->getAeEmployeeAssessmentsAeEmployeeAssessment($employerId, $employeeId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AeEmployeeAssessmentApi->getAeEmployeeAssessmentsAeEmployeeAssessment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **employerId** | **string**| The Id of the Employer | |
| **employeeId** | **string**| The Id of the Employee | |

### Return type

[**\SynergiTech\Staffology\Model\ContractAeEmployeeAssessmentHistoryResponse[]**](../Model/ContractAeEmployeeAssessmentHistoryResponse.md)

### Authorization

[Basic](../../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAeLetterAeEmployeeAssessment()`

```php
getAeLetterAeEmployeeAssessment($employerId, $employeeId, $id, $accept): \SynergiTech\Staffology\Model\ReportResponse
```

Get AeLetter

Returns PDF letter that needs to be sent to an employee as a result of the assessment.  The same ReportResponse model that is used for reports is used here.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: Basic
$config = SynergiTech\Staffology\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');


$apiInstance = new SynergiTech\Staffology\Api\AeEmployeeAssessmentApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$employerId = 'employerId_example'; // string | The Id of the Employer to which the Employee belongs
$employeeId = 'employeeId_example'; // string | The Id of the Employee the assessment is for
$id = 'id_example'; // string | The Id of the Assessment
$accept = 'accept_example'; // string

try {
    $result = $apiInstance->getAeLetterAeEmployeeAssessment($employerId, $employeeId, $id, $accept);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AeEmployeeAssessmentApi->getAeLetterAeEmployeeAssessment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **employerId** | **string**| The Id of the Employer to which the Employee belongs | |
| **employeeId** | **string**| The Id of the Employee the assessment is for | |
| **id** | **string**| The Id of the Assessment | |
| **accept** | **string**|  | [optional] |

### Return type

[**\SynergiTech\Staffology\Model\ReportResponse**](../Model/ReportResponse.md)

### Authorization

[Basic](../../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/octet-stream`, `application/pdf`, `text/html`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getEmployeeAeAssessmentsHistoryAeEmployeeAssessment()`

```php
getEmployeeAeAssessmentsHistoryAeEmployeeAssessment($employerId, $employeeId): \SynergiTech\Staffology\Model\AeEmployeeAssessment[]
```

Get Ae Assessments for an employee.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: Basic
$config = SynergiTech\Staffology\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');


$apiInstance = new SynergiTech\Staffology\Api\AeEmployeeAssessmentApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$employerId = 'employerId_example'; // string | The Id of the Employer
$employeeId = 'employeeId_example'; // string | The Id of the Employee

try {
    $result = $apiInstance->getEmployeeAeAssessmentsHistoryAeEmployeeAssessment($employerId, $employeeId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AeEmployeeAssessmentApi->getEmployeeAeAssessmentsHistoryAeEmployeeAssessment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **employerId** | **string**| The Id of the Employer | |
| **employeeId** | **string**| The Id of the Employee | |

### Return type

[**\SynergiTech\Staffology\Model\AeEmployeeAssessment[]**](../Model/AeEmployeeAssessment.md)

### Authorization

[Basic](../../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getEmployeeLettersAeEmployeeAssessment()`

```php
getEmployeeLettersAeEmployeeAssessment($employerId, $employeeId, $taxYear): \SynergiTech\Staffology\Model\ContractAeEmployeeLetterResponse[]
```

Get letters for an employee based on tax year

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: Basic
$config = SynergiTech\Staffology\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');


$apiInstance = new SynergiTech\Staffology\Api\AeEmployeeAssessmentApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$employerId = 'employerId_example'; // string | The Id of the Employer
$employeeId = 'employeeId_example'; // string | The Id of the Employee
$taxYear = new \SynergiTech\Staffology\Model\\SynergiTech\Staffology\Model\TaxYear(); // \SynergiTech\Staffology\Model\TaxYear | The TaxYear for which you want to list the pension letters

try {
    $result = $apiInstance->getEmployeeLettersAeEmployeeAssessment($employerId, $employeeId, $taxYear);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AeEmployeeAssessmentApi->getEmployeeLettersAeEmployeeAssessment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **employerId** | **string**| The Id of the Employer | |
| **employeeId** | **string**| The Id of the Employee | |
| **taxYear** | [**\SynergiTech\Staffology\Model\TaxYear**](../Model/.md)| The TaxYear for which you want to list the pension letters | |

### Return type

[**\SynergiTech\Staffology\Model\ContractAeEmployeeLetterResponse[]**](../Model/ContractAeEmployeeLetterResponse.md)

### Authorization

[Basic](../../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getLatestAeEmployeeAssessmentByRoleAeEmployeeAssessment()`

```php
getLatestAeEmployeeAssessmentByRoleAeEmployeeAssessment($employerId, $employeeId, $employeeRoleId): \SynergiTech\Staffology\Model\ContractAeEmployeeAssessmentHistoryResponse
```

Gets employee AE assessment for a specific role.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: Basic
$config = SynergiTech\Staffology\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');


$apiInstance = new SynergiTech\Staffology\Api\AeEmployeeAssessmentApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$employerId = 'employerId_example'; // string | The Id of the Employer
$employeeId = 'employeeId_example'; // string | The Id of the Employee
$employeeRoleId = 'employeeRoleId_example'; // string | The Id of the Employee Role

try {
    $result = $apiInstance->getLatestAeEmployeeAssessmentByRoleAeEmployeeAssessment($employerId, $employeeId, $employeeRoleId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AeEmployeeAssessmentApi->getLatestAeEmployeeAssessmentByRoleAeEmployeeAssessment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **employerId** | **string**| The Id of the Employer | |
| **employeeId** | **string**| The Id of the Employee | |
| **employeeRoleId** | **string**| The Id of the Employee Role | |

### Return type

[**\SynergiTech\Staffology\Model\ContractAeEmployeeAssessmentHistoryResponse**](../Model/ContractAeEmployeeAssessmentHistoryResponse.md)

### Authorization

[Basic](../../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPendingLettersAeEmployeeAssessment()`

```php
getPendingLettersAeEmployeeAssessment($employerId): \SynergiTech\Staffology\Model\ContractAeEmployeeLetterResponse[]
```

Get pending letters for an employer

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: Basic
$config = SynergiTech\Staffology\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');


$apiInstance = new SynergiTech\Staffology\Api\AeEmployeeAssessmentApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$employerId = 'employerId_example'; // string | The Id of the Employer

try {
    $result = $apiInstance->getPendingLettersAeEmployeeAssessment($employerId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AeEmployeeAssessmentApi->getPendingLettersAeEmployeeAssessment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **employerId** | **string**| The Id of the Employer | |

### Return type

[**\SynergiTech\Staffology\Model\ContractAeEmployeeLetterResponse[]**](../Model/ContractAeEmployeeLetterResponse.md)

### Authorization

[Basic](../../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPendingLettersCountAeEmployeeAssessment()`

```php
getPendingLettersCountAeEmployeeAssessment($employerId): int
```

Get count of pending pension letters for an employer

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: Basic
$config = SynergiTech\Staffology\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');


$apiInstance = new SynergiTech\Staffology\Api\AeEmployeeAssessmentApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$employerId = 'employerId_example'; // string | The Id of the Employer

try {
    $result = $apiInstance->getPendingLettersCountAeEmployeeAssessment($employerId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AeEmployeeAssessmentApi->getPendingLettersCountAeEmployeeAssessment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **employerId** | **string**| The Id of the Employer | |

### Return type

**int**

### Authorization

[Basic](../../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getReenrolmentDatesAeEmployeeAssessment()`

```php
getReenrolmentDatesAeEmployeeAssessment($employerId): \DateTime[]
```

Gets a list of re-enrolment dates for the employer

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: Basic
$config = SynergiTech\Staffology\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');


$apiInstance = new SynergiTech\Staffology\Api\AeEmployeeAssessmentApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$employerId = 'employerId_example'; // string | The Id of the Employer

try {
    $result = $apiInstance->getReenrolmentDatesAeEmployeeAssessment($employerId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AeEmployeeAssessmentApi->getReenrolmentDatesAeEmployeeAssessment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **employerId** | **string**| The Id of the Employer | |

### Return type

**\DateTime[]**

### Authorization

[Basic](../../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `markAeLetterAsSentAeEmployeeAssessment()`

```php
markAeLetterAsSentAeEmployeeAssessment($employerId, $employeeId, $id)
```

Mark Letter as Sent

Update an Assessment to mark the letter as sent.  This is done automatically if you send the letter via email so you'd  only need to use this is you are printing/posting the letter.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: Basic
$config = SynergiTech\Staffology\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');


$apiInstance = new SynergiTech\Staffology\Api\AeEmployeeAssessmentApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$employerId = 'employerId_example'; // string | The Id of the Employer to which the Employee belongs
$employeeId = 'employeeId_example'; // string | The Id of the Employee the assessment is for
$id = 'id_example'; // string | The Id of the Assessment

try {
    $apiInstance->markAeLetterAsSentAeEmployeeAssessment($employerId, $employeeId, $id);
} catch (Exception $e) {
    echo 'Exception when calling AeEmployeeAssessmentApi->markAeLetterAsSentAeEmployeeAssessment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **employerId** | **string**| The Id of the Employer to which the Employee belongs | |
| **employeeId** | **string**| The Id of the Employee the assessment is for | |
| **id** | **string**| The Id of the Assessment | |

### Return type

void (empty response body)

### Authorization

[Basic](../../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `markAeLettersAsSentAeEmployeeAssessment()`

```php
markAeLettersAsSentAeEmployeeAssessment($employerId)
```

Mark All Letters as Sent

Update an Assessments to mark all the letter as sent.  This is done automatically if you send the letter via email so you'd  only need to use this is you are printing/posting the letter.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: Basic
$config = SynergiTech\Staffology\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');


$apiInstance = new SynergiTech\Staffology\Api\AeEmployeeAssessmentApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$employerId = 'employerId_example'; // string | The Id of the Employer to which the Employee belongs

try {
    $apiInstance->markAeLettersAsSentAeEmployeeAssessment($employerId);
} catch (Exception $e) {
    echo 'Exception when calling AeEmployeeAssessmentApi->markAeLettersAsSentAeEmployeeAssessment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **employerId** | **string**| The Id of the Employer to which the Employee belongs | |

### Return type

void (empty response body)

### Authorization

[Basic](../../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
