
# Period 11

## Structure

`Period11`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Open` | [`Open3`](../../doc/models/open-3.md) | Required | - | Open3 getOpen() | setOpen(Open3 open) |
| `Close` | [`Close11`](../../doc/models/close-11.md) | Required | - | Close11 getClose() | setClose(Close11 close) |

## Example (as JSON)

```json
{
  "open": {
    "day": 0,
    "hour": 10,
    "minute": 0,
    "date": {
      "year": 2024,
      "month": 8,
      "day": 25
    }
  },
  "close": {
    "day": 0,
    "hour": 21,
    "minute": 0,
    "date": {
      "year": 2024,
      "month": 8,
      "day": 25
    }
  }
}
```

