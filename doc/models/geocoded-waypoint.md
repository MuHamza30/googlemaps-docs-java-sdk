
# Geocoded Waypoint

## Structure

`GeocodedWaypoint`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `GeocoderStatus` | `String` | Required | - | String getGeocoderStatus() | setGeocoderStatus(String geocoderStatus) |
| `PlaceId` | `String` | Required | - | String getPlaceId() | setPlaceId(String placeId) |
| `Types` | `List<String>` | Required | - | List<String> getTypes() | setTypes(List<String> types) |

## Example (as JSON)

```json
{
  "geocoder_status": "OK",
  "place_id": "ChIJwZNMti1fawwRO2aVVVX2yKg",
  "types": [
    "locality",
    "political"
  ]
}
```

