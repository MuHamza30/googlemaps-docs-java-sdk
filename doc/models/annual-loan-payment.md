
# Annual Loan Payment

## Structure

`AnnualLoanPayment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CurrencyCode` | `String` | Required | - | String getCurrencyCode() | setCurrencyCode(String currencyCode) |
| `Units` | `String` | Required | - | String getUnits() | setUnits(String units) |
| `Nanos` | `int` | Required | - | int getNanos() | setNanos(int nanos) |

## Example (as JSON)

```json
{
  "currencyCode": "USD",
  "units": "257",
  "nanos": 73425293
}
```

