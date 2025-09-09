
# Regular Opening Hours

## Structure

`RegularOpeningHours`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `OpenNow` | `boolean` | Required | - | boolean getOpenNow() | setOpenNow(boolean openNow) |
| `Periods` | [`List<Period2>`](../../doc/models/period-2.md) | Required | - | List<Period2> getPeriods() | setPeriods(List<Period2> periods) |
| `WeekdayDescriptions` | `List<String>` | Required | - | List<String> getWeekdayDescriptions() | setWeekdayDescriptions(List<String> weekdayDescriptions) |

## Example (as JSON)

```json
{
  "openNow": true,
  "periods": [
    {
      "open": {
        "day": 0,
        "hour": 9,
        "minute": 0
      },
      "close": {
        "day": 1,
        "hour": 0,
        "minute": 0
      }
    },
    {
      "open": {
        "day": 1,
        "hour": 9,
        "minute": 0
      },
      "close": {
        "day": 2,
        "hour": 0,
        "minute": 0
      }
    },
    {
      "open": {
        "day": 2,
        "hour": 9,
        "minute": 0
      },
      "close": {
        "day": 3,
        "hour": 0,
        "minute": 0
      }
    },
    {
      "open": {
        "day": 3,
        "hour": 9,
        "minute": 0
      },
      "close": {
        "day": 4,
        "hour": 0,
        "minute": 0
      }
    },
    {
      "open": {
        "day": 4,
        "hour": 9,
        "minute": 0
      },
      "close": {
        "day": 5,
        "hour": 0,
        "minute": 0
      }
    },
    {
      "open": {
        "day": 5,
        "hour": 9,
        "minute": 0
      },
      "close": {
        "day": 6,
        "hour": 0,
        "minute": 0
      }
    },
    {
      "open": {
        "day": 6,
        "hour": 9,
        "minute": 0
      },
      "close": {
        "day": 0,
        "hour": 0,
        "minute": 0
      }
    }
  ],
  "weekdayDescriptions": [
    "Monday: 9:00 AM – 12:00 AM",
    "Tuesday: 9:00 AM – 12:00 AM",
    "Wednesday: 9:00 AM – 12:00 AM",
    "Thursday: 9:00 AM – 12:00 AM",
    "Friday: 9:00 AM – 12:00 AM",
    "Saturday: 9:00 AM – 12:00 AM",
    "Sunday: 9:00 AM – 12:00 AM"
  ]
}
```

