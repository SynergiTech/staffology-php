# # BenefitDetailsCar

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availableFrom** | **\DateTime** |  | [optional]
**availableTo** | **\DateTime** |  | [optional]
**cashEquivalent** | **float** | [readonly] | [optional]
**cashEquivalentFuel** | **float** | [readonly] | [optional]
**chargeableValue** | **float** | [readonly] The chargeable value of the car | [optional] [readonly]
**co2Emissions** | **int** |  | [optional]
**daysUnavailable** | **int** |  | [optional]
**employeeCapitalContributions** | **float** |  | [optional]
**employeePrivateContributions** | **float** |  | [optional]
**engineSize** | **int** |  | [optional]
**firstRegistered** | **\DateTime** |  | [optional]
**freeFuel** | **bool** |  | [optional]
**freeFuelReinstated** | **bool** |  | [optional]
**fuelAvailableFrom** | **\DateTime** |  | [optional]
**fuelAvailableTo** | **\DateTime** |  | [optional]
**fuelType** | [**\SynergiTech\Staffology\Model\BenefitDetailsCarPowerType**](BenefitDetailsCarPowerType.md) |  | [optional]
**fullYearCharge** | **float** | [readonly] The charge for the car for a full year, not taking in to account available dates or EmployeePrivateContributions | [optional] [readonly]
**hasApprovedEmissionsValue** | **bool** |  | [optional]
**listPrice** | **float** |  | [optional]
**makeAndModel** | **string** |  | [optional]
**nonStandardAccessories** | **float** |  | [optional]
**rate** | **float** | [readonly] The applicable rate based on CO2Emissions and Engine Size | [optional]
**registeredPriorTo1998** | **bool** | [readonly] | [optional] [readonly]
**registration** | **string** |  | [optional]
**zeroEmissionsMileage** | **int** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
