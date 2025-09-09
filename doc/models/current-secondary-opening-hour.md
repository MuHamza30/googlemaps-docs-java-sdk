
# Current Secondary Opening Hour

## Structure

`CurrentSecondaryOpeningHour`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `OpenNow` | `boolean` | Required | - | boolean getOpenNow() | setOpenNow(boolean openNow) |
| `Periods` | [`List<Period11>`](../../doc/models/period-11.md) | Required | - | List<Period11> getPeriods() | setPeriods(List<Period11> periods) |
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
        "hour": 11,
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
        "hour": 11,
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
        "hour": 11,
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
        "hour": 11,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 22
        }
      },
      "close": {
        "day": 4,
        "hour": 21,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 22
        }
      }
    },
    {
      "open": {
        "day": 5,
        "hour": 11,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 23
        }
      },
      "close": {
        "day": 5,
        "hour": 21,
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
        "day": 6,
        "hour": 11,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 24
        }
      },
      "close": {
        "day": 6,
        "hour": 21,
        "minute": 0,
        "date": {
          "year": 2024,
          "month": 8,
          "day": 24
        }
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

