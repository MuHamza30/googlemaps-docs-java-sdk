
# Roof Segment Stat

## Structure

`RoofSegmentStat`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PitchDegrees` | `double` | Required | - | double getPitchDegrees() | setPitchDegrees(double pitchDegrees) |
| `AzimuthDegrees` | [`RoofSegmentStatAzimuthDegrees`](../../doc/models/containers/roof-segment-stat-azimuth-degrees.md) | Required | This is a container for one-of cases. | RoofSegmentStatAzimuthDegrees getAzimuthDegrees() | setAzimuthDegrees(RoofSegmentStatAzimuthDegrees azimuthDegrees) |
| `Stats` | [`WholeRoofStats`](../../doc/models/whole-roof-stats.md) | Required | - | WholeRoofStats getStats() | setStats(WholeRoofStats stats) |
| `Center` | [`Location`](../../doc/models/location.md) | Required | - | Location getCenter() | setCenter(Location center) |
| `BoundingBox` | [`BoundingBox`](../../doc/models/bounding-box.md) | Required | - | BoundingBox getBoundingBox() | setBoundingBox(BoundingBox boundingBox) |
| `PlaneHeightAtCenterMeters` | `double` | Required | - | double getPlaneHeightAtCenterMeters() | setPlaneHeightAtCenterMeters(double planeHeightAtCenterMeters) |

## Example (as JSON)

```json
{
  "pitchDegrees": 113.04,
  "azimuthDegrees": 26,
  "stats": {
    "areaMeters2": 5409.6367,
    "sunshineQuantiles": [
      319.89764,
      638.455,
      746.8264,
      812.5826,
      864.35657,
      921.9141,
      977.22064,
      1031.4049,
      1069.7876,
      1166.144,
      1546.4452
    ],
    "groundAreaMeters2": 5277.29
  },
  "center": {
    "latitude": 37.422535,
    "longitude": -122.0847281
  },
  "boundingBox": {
    "sw": {
      "latitude": 40.7480842,
      "longitude": -73.9854016
    },
    "ne": {
      "latitude": 40.7484383,
      "longitude": -73.985073
    }
  },
  "planeHeightAtCenterMeters": 211.08
}
```

