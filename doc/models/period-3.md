
# Period 3

## Structure

`Period3`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Open` | [`Open3`](../../doc/models/open-3.md) | Required | - | Open3 getOpen() | setOpen(Open3 open) |
| `Close` | [`Close3`](../../doc/models/close-3.md) | Required | - | Close3 getClose() | setClose(Close3 close) |

## Example (as JSON)

```json
{
  "open": {
    "day": 0,
    "hour": 9,
    "minute": 0,
    "date": {
      "year": 2024,
      "month": 8,
      "day": 25
    }
  },
  "close": {
    "day": 1,
    "hour": 0,
    "minute": 0,
    "date": {
      "year": 2024,
      "month": 8,
      "day": 26
    },
    "truncated": false
  }
}
```

