
# Cash Purchase Savings

## Structure

`CashPurchaseSavings`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `OutOfPocketCost` | [`OutOfPocketCost`](../../doc/models/out-of-pocket-cost.md) | Required | - | OutOfPocketCost getOutOfPocketCost() | setOutOfPocketCost(OutOfPocketCost outOfPocketCost) |
| `UpfrontCost` | [`MonthlyBill`](../../doc/models/monthly-bill.md) | Required | - | MonthlyBill getUpfrontCost() | setUpfrontCost(MonthlyBill upfrontCost) |
| `RebateValue` | [`OutOfPocketCost`](../../doc/models/out-of-pocket-cost.md) | Required | - | OutOfPocketCost getRebateValue() | setRebateValue(OutOfPocketCost rebateValue) |
| `PaybackYears` | [`CashPurchaseSavingsPaybackYears`](../../doc/models/containers/cash-purchase-savings-payback-years.md) | Required | This is a container for one-of cases. | CashPurchaseSavingsPaybackYears getPaybackYears() | setPaybackYears(CashPurchaseSavingsPaybackYears paybackYears) |
| `Savings` | [`Savings`](../../doc/models/savings.md) | Required | - | Savings getSavings() | setSavings(Savings savings) |

## Example (as JSON)

```json
{
  "outOfPocketCost": {
    "currencyCode": "USD",
    "units": "7369",
    "nanos": 200195313
  },
  "upfrontCost": {
    "currencyCode": "USD",
    "units": "3701"
  },
  "rebateValue": {
    "currencyCode": "USD",
    "units": "3668",
    "nanos": 370117188
  },
  "paybackYears": 5.75,
  "savings": {
    "savingsYear1": {
      "currencyCode": "USD",
      "units": "603"
    },
    "savingsYear20": {
      "currencyCode": "USD",
      "units": "14249"
    },
    "presentValueOfSavingsYear20": {
      "currencyCode": "USD",
      "units": "6006",
      "nanos": 564453125
    },
    "financiallyViable": true,
    "savingsLifetime": {
      "currencyCode": "USD",
      "units": "14249"
    },
    "presentValueOfSavingsLifetime": {
      "currencyCode": "USD",
      "units": "6006",
      "nanos": 564453125
    }
  }
}
```

