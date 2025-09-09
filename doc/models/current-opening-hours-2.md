
# Current Opening Hours 2

## Structure

`CurrentOpeningHours2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `OpenNow` | `boolean` | Required | - | boolean getOpenNow() | setOpenNow(boolean openNow) |
| `Periods` | [`List<Period7>`](../../doc/models/period-7.md) | Required | - | List<Period7> getPeriods() | setPeriods(List<Period7> periods) |
| `WeekdayDescriptions` | `List<String>` | Required | - | List<String> getWeekdayDescriptions() | setWeekdayDescriptions(List<String> weekdayDescriptions) |

## Example (as JSON)

```json
{
  "openNow": true,
  "periods": [
    {
      "open": {
        "day": 0,
        "hour": 7,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 25
        },
        "truncated": false
      },
      "close": {
        "day": 0,
        "hour": 23,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 25
        },
        "truncated": false
      }
    },
    {
      "open": {
        "day": 1,
        "hour": 7,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 26
        },
        "truncated": false
      },
      "close": {
        "day": 1,
        "hour": 23,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 26
        },
        "truncated": false
      }
    },
    {
      "open": {
        "day": 2,
        "hour": 7,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 20
        },
        "truncated": false
      },
      "close": {
        "day": 2,
        "hour": 23,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 20
        },
        "truncated": false
      }
    },
    {
      "open": {
        "day": 3,
        "hour": 7,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 21
        },
        "truncated": false
      },
      "close": {
        "day": 3,
        "hour": 23,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 21
        },
        "truncated": false
      }
    },
    {
      "open": {
        "day": 4,
        "hour": 7,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 22
        },
        "truncated": false
      },
      "close": {
        "day": 4,
        "hour": 23,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 22
        },
        "truncated": false
      }
    },
    {
      "open": {
        "day": 5,
        "hour": 7,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 23
        },
        "truncated": false
      },
      "close": {
        "day": 5,
        "hour": 23,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 23
        },
        "truncated": false
      }
    },
    {
      "open": {
        "day": 6,
        "hour": 7,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 24
        },
        "truncated": false
      },
      "close": {
        "day": 6,
        "hour": 23,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 24
        },
        "truncated": false
      }
    }
  ],
  "weekdayDescriptions": [
    "Monday: 7:00 AM – 11:00 PM",
    "Tuesday: 7:00 AM – 11:00 PM",
    "Wednesday: 7:00 AM – 11:00 PM",
    "Thursday: 7:00 AM – 11:00 PM",
    "Friday: 7:00 AM – 11:00 PM",
    "Saturday: 7:00 AM – 11:00 PM",
    "Sunday: 7:00 AM – 11:00 PM"
  ]
}
```

