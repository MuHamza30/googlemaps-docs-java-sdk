
# Building Stats

## Structure

`BuildingStats`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AreaMeters2` | `double` | Required | - | double getAreaMeters2() | setAreaMeters2(double areaMeters2) |
| `SunshineQuantiles` | `List<Double>` | Required | - | List<Double> getSunshineQuantiles() | setSunshineQuantiles(List<Double> sunshineQuantiles) |
| `GroundAreaMeters2` | `double` | Required | - | double getGroundAreaMeters2() | setGroundAreaMeters2(double groundAreaMeters2) |

## Example (as JSON)

```json
{
  "areaMeters2": 9572.702,
  "sunshineQuantiles": [
    319.86185,
    494.22192,
    655.2574,
    746.3806,
    814.26886,
    870.823,
    933.4919,
    1003.16547,
    1056.7181,
    1156.305,
    1546.4452
  ],
  "groundAreaMeters2": 7729.45
}
```

