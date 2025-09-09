
# Candidate

## Structure

`Candidate`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `FormattedAddress` | `String` | Required | - | String getFormattedAddress() | setFormattedAddress(String formattedAddress) |
| `Geometry` | [`Geometry2`](../../doc/models/geometry-2.md) | Required | - | Geometry2 getGeometry() | setGeometry(Geometry2 geometry) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `OpeningHours` | [`OpeningHours2`](../../doc/models/opening-hours-2.md) | Required | - | OpeningHours2 getOpeningHours() | setOpeningHours(OpeningHours2 openingHours) |
| `Rating` | `double` | Required | - | double getRating() | setRating(double rating) |

## Example (as JSON)

```json
{
  "formatted_address": "140 George St, The Rocks NSW 2000, Australia",
  "geometry": {
    "location": {
      "lat": -33.8599358,
      "lng": 151.2090295
    },
    "viewport": {
      "northeast": {
        "lat": -33.85824377010728,
        "lng": 151.2104386798927
      },
      "southwest": {
        "lat": -33.86094342989272,
        "lng": 151.2077390201073
      }
    }
  },
  "name": "Museum of Contemporary Art Australia",
  "opening_hours": {
    "open_now": false
  },
  "rating": 4.4
}
```

