
# Financial Details

## Structure

`FinancialDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `InitialAcKwhPerYear` | `double` | Required | - | double getInitialAcKwhPerYear() | setInitialAcKwhPerYear(double initialAcKwhPerYear) |
| `RemainingLifetimeUtilityBill` | [`MonthlyBill`](../../doc/models/monthly-bill.md) | Required | - | MonthlyBill getRemainingLifetimeUtilityBill() | setRemainingLifetimeUtilityBill(MonthlyBill remainingLifetimeUtilityBill) |
| `FederalIncentive` | [`MonthlyBill`](../../doc/models/monthly-bill.md) | Required | - | MonthlyBill getFederalIncentive() | setFederalIncentive(MonthlyBill federalIncentive) |
| `StateIncentive` | [`MonthlyBill`](../../doc/models/monthly-bill.md) | Required | - | MonthlyBill getStateIncentive() | setStateIncentive(MonthlyBill stateIncentive) |
| `UtilityIncentive` | [`MonthlyBill`](../../doc/models/monthly-bill.md) | Required | - | MonthlyBill getUtilityIncentive() | setUtilityIncentive(MonthlyBill utilityIncentive) |
| `LifetimeSrecTotal` | [`LifetimeSrecTotal`](../../doc/models/lifetime-srec-total.md) | Required | - | LifetimeSrecTotal getLifetimeSrecTotal() | setLifetimeSrecTotal(LifetimeSrecTotal lifetimeSrecTotal) |
| `CostOfElectricityWithoutSolar` | [`MonthlyBill`](../../doc/models/monthly-bill.md) | Required | - | MonthlyBill getCostOfElectricityWithoutSolar() | setCostOfElectricityWithoutSolar(MonthlyBill costOfElectricityWithoutSolar) |
| `NetMeteringAllowed` | `boolean` | Required | - | boolean getNetMeteringAllowed() | setNetMeteringAllowed(boolean netMeteringAllowed) |
| `SolarPercentage` | `double` | Required | - | double getSolarPercentage() | setSolarPercentage(double solarPercentage) |
| `PercentageExportedToGrid` | `int` | Required | - | int getPercentageExportedToGrid() | setPercentageExportedToGrid(int percentageExportedToGrid) |

## Example (as JSON)

```json
{
  "initialAcKwhPerYear": 1959.802,
  "remainingLifetimeUtilityBill": {
    "currencyCode": "USD",
    "units": "5578"
  },
  "federalIncentive": {
    "currencyCode": "USD",
    "units": "2114"
  },
  "stateIncentive": {
    "currencyCode": "USD",
    "units": "1233"
  },
  "utilityIncentive": {
    "currencyCode": "USD",
    "units": "320"
  },
  "lifetimeSrecTotal": {
    "currencyCode": "USD"
  },
  "costOfElectricityWithoutSolar": {
    "currencyCode": "USD",
    "units": "19826"
  },
  "netMeteringAllowed": true,
  "solarPercentage": 99.8461,
  "percentageExportedToGrid": 0
}
```

