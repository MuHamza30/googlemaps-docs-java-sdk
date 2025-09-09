
# Out of Pocket Cost

## Structure

`OutOfPocketCost`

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
  "units": "7369",
  "nanos": 200195313
}
```

