
# Solar Panel Config

## Structure

`SolarPanelConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PanelsCount` | `int` | Required | - | int getPanelsCount() | setPanelsCount(int panelsCount) |
| `YearlyEnergyDcKwh` | [`SolarPanelConfigYearlyEnergyDcKwh`](../../doc/models/containers/solar-panel-config-yearly-energy-dc-kwh.md) | Required | This is a container for one-of cases. | SolarPanelConfigYearlyEnergyDcKwh getYearlyEnergyDcKwh() | setYearlyEnergyDcKwh(SolarPanelConfigYearlyEnergyDcKwh yearlyEnergyDcKwh) |
| `RoofSegmentSummaries` | [`List<RoofSegmentSummary>`](../../doc/models/roof-segment-summary.md) | Required | - | List<RoofSegmentSummary> getRoofSegmentSummaries() | setRoofSegmentSummaries(List<RoofSegmentSummary> roofSegmentSummaries) |

## Example (as JSON)

```json
{
  "panelsCount": 78,
  "yearlyEnergyDcKwh": 85.08,
  "roofSegmentSummaries": [
    {
      "pitchDegrees": 89.76,
      "azimuthDegrees": 50,
      "panelsCount": 242,
      "yearlyEnergyDcKwh": 97.62,
      "segmentIndex": 180
    }
  ]
}
```

