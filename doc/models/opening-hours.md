
# Opening Hours

## Structure

`OpeningHours`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `OpenNow` | `boolean` | Required | - | boolean getOpenNow() | setOpenNow(boolean openNow) |
| `Periods` | [`List<Period>`](../../doc/models/period.md) | Required | - | List<Period> getPeriods() | setPeriods(List<Period> periods) |
| `WeekdayText` | `List<String>` | Required | - | List<String> getWeekdayText() | setWeekdayText(List<String> weekdayText) |

## Example (as JSON)

```json
{
  "open_now": false,
  "periods": [
    {
      "close": {
        "day": 1,
        "time": "1700"
      },
      "open": {
        "day": 1,
        "time": "0900"
      }
    },
    {
      "close": {
        "day": 2,
        "time": "1700"
      },
      "open": {
        "day": 2,
        "time": "0900"
      }
    },
    {
      "close": {
        "day": 3,
        "time": "1700"
      },
      "open": {
        "day": 3,
        "time": "0900"
      }
    },
    {
      "close": {
        "day": 4,
        "time": "1700"
      },
      "open": {
        "day": 4,
        "time": "0900"
      }
    },
    {
      "close": {
        "day": 5,
        "time": "1700"
      },
      "open": {
        "day": 5,
        "time": "0900"
      }
    }
  ],
  "weekday_text": [
    "Monday: 9:00 AM – 5:00 PM",
    "Tuesday: 9:00 AM – 5:00 PM",
    "Wednesday: 9:00 AM – 5:00 PM",
    "Thursday: 9:00 AM – 5:00 PM",
    "Friday: 9:00 AM – 5:00 PM",
    "Saturday: Closed",
    "Sunday: Closed"
  ]
}
```

