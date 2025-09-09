
# Current Opening Hours 4

## Structure

`CurrentOpeningHours4`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `OpenNow` | `boolean` | Required | - | boolean getOpenNow() | setOpenNow(boolean openNow) |
| `Periods` | [`List<Period11>`](../../doc/models/period-11.md) | Required | - | List<Period11> getPeriods() | setPeriods(List<Period11> periods) |
| `WeekdayDescriptions` | `List<String>` | Required | - | List<String> getWeekdayDescriptions() | setWeekdayDescriptions(List<String> weekdayDescriptions) |
| `SpecialDays` | [`List<SpecialDay>`](../../doc/models/special-day.md) | Optional | - | List<SpecialDay> getSpecialDays() | setSpecialDays(List<SpecialDay> specialDays) |

## Example (as JSON)

```json
{
  "openNow": true,
  "periods": [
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
    },
    {
      "open": {
        "day": 1,
        "hour": 10,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 26
        }
      },
      "close": {
        "day": 1,
        "hour": 21,
        "minute": 0,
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
        "hour": 10,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 20
        }
      },
      "close": {
        "day": 2,
        "hour": 21,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 20
        }
      }
    },
    {
      "open": {
        "day": 3,
        "hour": 10,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 21
        }
      },
      "close": {
        "day": 3,
        "hour": 21,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 21
        }
      }
    },
    {
      "open": {
        "day": 4,
        "hour": 10,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 22
        }
      },
      "close": {
        "day": 5,
        "hour": 2,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 23
        }
      }
    },
    {
      "open": {
        "day": 5,
        "hour": 10,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 23
        }
      },
      "close": {
        "day": 6,
        "hour": 2,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 24
        }
      }
    },
    {
      "open": {
        "day": 6,
        "hour": 10,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 24
        }
      },
      "close": {
        "day": 0,
        "hour": 2,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 25
        }
      }
    }
  ],
  "weekdayDescriptions": [
    "Monday: 10:00 AM – 9:00 PM",
    "Tuesday: 10:00 AM – 9:00 PM",
    "Wednesday: 10:00 AM – 9:00 PM",
    "Thursday: 10:00 AM – 2:00 AM",
    "Friday: 10:00 AM – 2:00 AM",
    "Saturday: 10:00 AM – 2:00 AM",
    "Sunday: 10:00 AM – 9:00 PM"
  ],
  "specialDays": [
    {
      "date": {
        "year": 74,
        "month": 42,
        "day": 250
      }
    },
    {
      "date": {
        "year": 74,
        "month": 42,
        "day": 250
      }
    }
  ]
}
```

