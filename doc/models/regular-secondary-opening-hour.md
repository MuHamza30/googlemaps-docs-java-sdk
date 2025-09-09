
# Regular Secondary Opening Hour

## Structure

`RegularSecondaryOpeningHour`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `OpenNow` | `boolean` | Required | - | boolean getOpenNow() | setOpenNow(boolean openNow) |
| `Periods` | [`List<Period2>`](../../doc/models/period-2.md) | Required | - | List<Period2> getPeriods() | setPeriods(List<Period2> periods) |
| `WeekdayDescriptions` | `List<String>` | Required | - | List<String> getWeekdayDescriptions() | setWeekdayDescriptions(List<String> weekdayDescriptions) |
| `SecondaryHoursType` | `String` | Optional | - | String getSecondaryHoursType() | setSecondaryHoursType(String secondaryHoursType) |

## Example (as JSON)

```json
{
  "openNow": false,
  "periods": [
    {
      "open": {
        "day": 0,
        "hour": 11,
        "minute": 0
      },
      "close": {
        "day": 0,
        "hour": 21,
        "minute": 0
      }
    },
    {
      "open": {
        "day": 1,
        "hour": 11,
        "minute": 0
      },
      "close": {
        "day": 1,
        "hour": 21,
        "minute": 0
      }
    },
    {
      "open": {
        "day": 2,
        "hour": 11,
        "minute": 0
      },
      "close": {
        "day": 2,
        "hour": 21,
        "minute": 0
      }
    },
    {
      "open": {
        "day": 3,
        "hour": 11,
        "minute": 0
      },
      "close": {
        "day": 3,
        "hour": 21,
        "minute": 0
      }
    },
    {
      "open": {
        "day": 4,
        "hour": 11,
        "minute": 0
      },
      "close": {
        "day": 4,
        "hour": 21,
        "minute": 0
      }
    },
    {
      "open": {
        "day": 5,
        "hour": 11,
        "minute": 0
      },
      "close": {
        "day": 5,
        "hour": 21,
        "minute": 0
      }
    },
    {
      "open": {
        "day": 6,
        "hour": 11,
        "minute": 0
      },
      "close": {
        "day": 6,
        "hour": 21,
        "minute": 0
      }
    }
  ],
  "weekdayDescriptions": [
    "Monday: 11:00 AM – 9:00 PM",
    "Tuesday: 11:00 AM – 9:00 PM",
    "Wednesday: 11:00 AM – 9:00 PM",
    "Thursday: 11:00 AM – 9:00 PM",
    "Friday: 11:00 AM – 9:00 PM",
    "Saturday: 11:00 AM – 9:00 PM",
    "Sunday: 11:00 AM – 9:00 PM"
  ],
  "secondaryHoursType": "DELIVERY"
}
```

