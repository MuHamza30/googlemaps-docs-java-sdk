
# Current Opening Hours

## Structure

`CurrentOpeningHours`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `OpenNow` | `boolean` | Required | - | boolean getOpenNow() | setOpenNow(boolean openNow) |
| `Periods` | [`List<Period3>`](../../doc/models/period-3.md) | Required | - | List<Period3> getPeriods() | setPeriods(List<Period3> periods) |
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
    },
    {
      "open": {
        "day": 1,
        "hour": 9,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 26
        }
      },
      "close": {
        "day": 1,
        "hour": 23,
        "minute": 59,
        "truncated": true,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 26
        }
      }
    },
    {
      "open": {
        "day": 2,
        "hour": 9,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 20
        }
      },
      "close": {
        "day": 3,
        "hour": 0,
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
        "day": 3,
        "hour": 9,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 21
        }
      },
      "close": {
        "day": 4,
        "hour": 0,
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
        "day": 4,
        "hour": 9,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 22
        }
      },
      "close": {
        "day": 5,
        "hour": 0,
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
        "day": 5,
        "hour": 9,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 23
        }
      },
      "close": {
        "day": 6,
        "hour": 0,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 24
        },
        "truncated": false
      }
    },
    {
      "open": {
        "day": 6,
        "hour": 9,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 24
        }
      },
      "close": {
        "day": 0,
        "hour": 0,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 25
        },
        "truncated": false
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

