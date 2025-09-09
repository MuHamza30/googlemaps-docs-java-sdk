
# Savings

## Structure

`Savings`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `SavingsYear1` | [`MonthlyBill`](../../doc/models/monthly-bill.md) | Required | - | MonthlyBill getSavingsYear1() | setSavingsYear1(MonthlyBill savingsYear1) |
| `SavingsYear20` | [`MonthlyBill`](../../doc/models/monthly-bill.md) | Required | - | MonthlyBill getSavingsYear20() | setSavingsYear20(MonthlyBill savingsYear20) |
| `PresentValueOfSavingsYear20` | [`AnnualLeasingCost`](../../doc/models/annual-leasing-cost.md) | Required | - | AnnualLeasingCost getPresentValueOfSavingsYear20() | setPresentValueOfSavingsYear20(AnnualLeasingCost presentValueOfSavingsYear20) |
| `FinanciallyViable` | `boolean` | Required | - | boolean getFinanciallyViable() | setFinanciallyViable(boolean financiallyViable) |
| `SavingsLifetime` | [`MonthlyBill`](../../doc/models/monthly-bill.md) | Required | - | MonthlyBill getSavingsLifetime() | setSavingsLifetime(MonthlyBill savingsLifetime) |
| `PresentValueOfSavingsLifetime` | [`AnnualLeasingCost`](../../doc/models/annual-leasing-cost.md) | Required | - | AnnualLeasingCost getPresentValueOfSavingsLifetime() | setPresentValueOfSavingsLifetime(AnnualLeasingCost presentValueOfSavingsLifetime) |

## Example (as JSON)

```json
{
  "savingsYear1": {
    "currencyCode": "USD",
    "units": "310"
  },
  "savingsYear20": {
    "currencyCode": "USD",
    "units": "8394"
  },
  "presentValueOfSavingsYear20": {
    "currencyCode": "USD",
    "units": "5569",
    "nanos": 946289063
  },
  "financiallyViable": true,
  "savingsLifetime": {
    "currencyCode": "USD",
    "units": "8394"
  },
  "presentValueOfSavingsLifetime": {
    "currencyCode": "USD",
    "units": "5569",
    "nanos": 946289063
  }
}
```

