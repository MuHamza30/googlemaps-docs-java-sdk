
# Geocode

## Structure

`Geocode`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Location` | [`Location`](../../doc/models/location.md) | Required | - | Location getLocation() | setLocation(Location location) |
| `PlusCode` | [`PlusCode`](../../doc/models/plus-code.md) | Required | - | PlusCode getPlusCode() | setPlusCode(PlusCode plusCode) |
| `Bounds` | [`Bounds`](../../doc/models/bounds.md) | Required | - | Bounds getBounds() | setBounds(Bounds bounds) |
| `PlaceId` | `String` | Required | - | String getPlaceId() | setPlaceId(String placeId) |
| `PlaceTypes` | `List<String>` | Required | - | List<String> getPlaceTypes() | setPlaceTypes(List<String> placeTypes) |

## Example (as JSON)

```json
{
  "location": {
    "latitude": 37.422535,
    "longitude": -122.0847281
  },
  "plusCode": {
    "globalCode": "849VCWF8+24"
  },
  "bounds": {
    "low": {
      "latitude": 37.422535,
      "longitude": -122.0847281
    },
    "high": {
      "latitude": 37.422535,
      "longitude": -122.0847281
    }
  },
  "placeId": "ChIJF4Yf2Ry7j4AR__1AkytDyAE",
  "placeTypes": [
    "street_address"
  ]
}
```

