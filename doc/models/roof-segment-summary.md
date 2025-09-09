
# Roof Segment Summary

## Structure

`RoofSegmentSummary`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PitchDegrees` | `double` | Required | - | double getPitchDegrees() | setPitchDegrees(double pitchDegrees) |
| `AzimuthDegrees` | [`RoofSegmentSummaryAzimuthDegrees`](../../doc/models/containers/roof-segment-summary-azimuth-degrees.md) | Required | This is a container for one-of cases. | RoofSegmentSummaryAzimuthDegrees getAzimuthDegrees() | setAzimuthDegrees(RoofSegmentSummaryAzimuthDegrees azimuthDegrees) |
| `PanelsCount` | `int` | Required | - | int getPanelsCount() | setPanelsCount(int panelsCount) |
| `YearlyEnergyDcKwh` | `double` | Required | - | double getYearlyEnergyDcKwh() | setYearlyEnergyDcKwh(double yearlyEnergyDcKwh) |
| `SegmentIndex` | `int` | Required | - | int getSegmentIndex() | setSegmentIndex(int segmentIndex) |

## Example (as JSON)

```json
{
  "pitchDegrees": 109.5,
  "azimuthDegrees": 124,
  "panelsCount": 60,
  "yearlyEnergyDcKwh": 178.12,
  "segmentIndex": 254
}
```

