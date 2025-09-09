
# Solar Panel

## Structure

`SolarPanel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Center` | [`Location`](../../doc/models/location.md) | Required | - | Location getCenter() | setCenter(Location center) |
| `Orientation` | `String` | Required | - | String getOrientation() | setOrientation(String orientation) |
| `YearlyEnergyDcKwh` | `double` | Required | - | double getYearlyEnergyDcKwh() | setYearlyEnergyDcKwh(double yearlyEnergyDcKwh) |
| `SegmentIndex` | `int` | Required | - | int getSegmentIndex() | setSegmentIndex(int segmentIndex) |

## Example (as JSON)

```json
{
  "center": {
    "latitude": 40.7484044,
    "longitude": -73.9856702
  },
  "orientation": "LANDSCAPE",
  "yearlyEnergyDcKwh": 590.1452,
  "segmentIndex": 23
}
```

