
# Step 2

## Structure

`Step2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `DistanceMeters` | `int` | Required | - | int getDistanceMeters() | setDistanceMeters(int distanceMeters) |
| `StaticDuration` | `String` | Required | - | String getStaticDuration() | setStaticDuration(String staticDuration) |
| `Polyline` | [`Polyline2`](../../doc/models/polyline-2.md) | Required | - | Polyline2 getPolyline() | setPolyline(Polyline2 polyline) |
| `StartLocation` | [`StartLocation4`](../../doc/models/start-location-4.md) | Required | - | StartLocation4 getStartLocation() | setStartLocation(StartLocation4 startLocation) |
| `EndLocation` | [`StartLocation4`](../../doc/models/start-location-4.md) | Required | - | StartLocation4 getEndLocation() | setEndLocation(StartLocation4 endLocation) |
| `NavigationInstruction` | [`NavigationInstruction`](../../doc/models/navigation-instruction.md) | Required | - | NavigationInstruction getNavigationInstruction() | setNavigationInstruction(NavigationInstruction navigationInstruction) |
| `LocalizedValues` | [`LocalizedValues`](../../doc/models/localized-values.md) | Required | - | LocalizedValues getLocalizedValues() | setLocalizedValues(LocalizedValues localizedValues) |
| `TravelMode` | `String` | Required | - | String getTravelMode() | setTravelMode(String travelMode) |

## Example (as JSON)

```json
{
  "distanceMeters": 61,
  "staticDuration": "13s",
  "polyline": {
    "encodedPolyline": "y`nlFtgeuMTW@EBI?s@AYAG"
  },
  "startLocation": {
    "latLng": {
      "latitude": 38.9071651,
      "longitude": -77.036915
    }
  },
  "endLocation": {
    "latLng": {
      "latitude": 38.9070545,
      "longitude": -77.0362754
    }
  },
  "navigationInstruction": {
    "maneuver": "DEPART",
    "instructions": "Head southeast on Scott Cir NW toward Rhode Island Ave NW"
  },
  "localizedValues": {
    "distance": {
      "text": "200 ft"
    },
    "staticDuration": {
      "text": "1 min"
    }
  },
  "travelMode": "DRIVE"
}
```

