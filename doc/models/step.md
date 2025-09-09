
# Step

## Structure

`Step`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Distance` | [`Distance`](../../doc/models/distance.md) | Required | - | Distance getDistance() | setDistance(Distance distance) |
| `Duration` | [`Distance`](../../doc/models/distance.md) | Required | - | Distance getDuration() | setDuration(Distance duration) |
| `EndLocation` | [`Northeast`](../../doc/models/northeast.md) | Required | - | Northeast getEndLocation() | setEndLocation(Northeast endLocation) |
| `HtmlInstructions` | `String` | Required | - | String getHtmlInstructions() | setHtmlInstructions(String htmlInstructions) |
| `Polyline` | [`Polyline`](../../doc/models/polyline.md) | Required | - | Polyline getPolyline() | setPolyline(Polyline polyline) |
| `StartLocation` | [`Northeast`](../../doc/models/northeast.md) | Required | - | Northeast getStartLocation() | setStartLocation(Northeast startLocation) |
| `TravelMode` | `String` | Required | - | String getTravelMode() | setTravelMode(String travelMode) |
| `Maneuver` | `String` | Optional | - | String getManeuver() | setManeuver(String maneuver) |

## Example (as JSON)

```json
{
  "distance": {
    "text": "64 m",
    "value": 64
  },
  "duration": {
    "text": "1 min",
    "value": 9
  },
  "end_location": {
    "lat": 27.7550564,
    "lng": -18.0089896
  },
  "html_instructions": "Head <b>northeast</b> on <b>C. el Rumbaso</b> toward <b>C. Cruz Alta</b>/<wbr/><b>C. Frontera Dos</b>",
  "polyline": {
    "points": "ozkhDxn|lBIWi@{A"
  },
  "start_location": {
    "lat": 27.7548015,
    "lng": -18.0095701
  },
  "travel_mode": "DRIVING",
  "maneuver": "maneuver8"
}
```

