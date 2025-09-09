
# Financed Purchase Savings

## Structure

`FinancedPurchaseSavings`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AnnualLoanPayment` | [`AnnualLeasingCost`](../../doc/models/annual-leasing-cost.md) | Required | - | AnnualLeasingCost getAnnualLoanPayment() | setAnnualLoanPayment(AnnualLeasingCost annualLoanPayment) |
| `RebateValue` | [`LifetimeSrecTotal`](../../doc/models/lifetime-srec-total.md) | Required | - | LifetimeSrecTotal getRebateValue() | setRebateValue(LifetimeSrecTotal rebateValue) |
| `LoanInterestRate` | `double` | Required | - | double getLoanInterestRate() | setLoanInterestRate(double loanInterestRate) |
| `Savings` | [`Savings`](../../doc/models/savings.md) | Required | - | Savings getSavings() | setSavings(Savings savings) |

## Example (as JSON)

```json
{
  "annualLoanPayment": {
    "currencyCode": "USD",
    "units": "257",
    "nanos": 73425293
  },
  "rebateValue": {
    "currencyCode": "USD"
  },
  "loanInterestRate": 0.0349,
  "savings": {
    "savingsYear1": {
      "currencyCode": "USD",
      "units": "346"
    },
    "savingsYear20": {
      "currencyCode": "USD",
      "units": "9107"
    },
    "presentValueOfSavingsYear20": {
      "currencyCode": "USD",
      "units": "6073",
      "nanos": 933593750
    },
    "financiallyViable": true,
    "savingsLifetime": {
      "currencyCode": "USD",
      "units": "9107"
    },
    "presentValueOfSavingsLifetime": {
      "currencyCode": "USD",
      "units": "6073",
      "nanos": 933593750
    }
  }
}
```

