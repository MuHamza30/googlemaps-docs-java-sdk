
# Rebate Value

## Structure

`RebateValue`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CurrencyCode` | `String` | Required | - | String getCurrencyCode() | setCurrencyCode(String currencyCode) |
| `Units` | `String` | Required | - | String getUnits() | setUnits(String units) |
| `Nanos` | `Integer` | Optional | - | Integer getNanos() | setNanos(Integer nanos) |

## Example (as JSON)

```json
{
  "currencyCode": "USD",
  "units": "3668",
  "nanos": 370117188
}
```

