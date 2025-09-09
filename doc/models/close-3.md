
# Close 3

## Structure

`Close3`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Day` | `int` | Required | - | int getDay() | setDay(int day) |
| `Hour` | `int` | Required | - | int getHour() | setHour(int hour) |
| `Minute` | `int` | Required | - | int getMinute() | setMinute(int minute) |
| `Date` | [`Date`](../../doc/models/date.md) | Required | - | Date getDate() | setDate(Date date) |
| `Truncated` | `Boolean` | Optional | - | Boolean getTruncated() | setTruncated(Boolean truncated) |

## Example (as JSON)

```json
{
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
```

