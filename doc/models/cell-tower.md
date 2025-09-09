
# Cell Tower

## Structure

`CellTower`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CellId` | `String` | Required | - | String getCellId() | setCellId(String cellId) |
| `LocationAreaCode` | `String` | Required | - | String getLocationAreaCode() | setLocationAreaCode(String locationAreaCode) |
| `MobileCountryCode` | `String` | Required | - | String getMobileCountryCode() | setMobileCountryCode(String mobileCountryCode) |
| `MobileNetworkCode` | `String` | Required | - | String getMobileNetworkCode() | setMobileNetworkCode(String mobileNetworkCode) |
| `Age` | `String` | Required | - | String getAge() | setAge(String age) |
| `SignalStrength` | `String` | Required | - | String getSignalStrength() | setSignalStrength(String signalStrength) |
| `TimingAdvance` | `String` | Required | - | String getTimingAdvance() | setTimingAdvance(String timingAdvance) |

## Example (as JSON)

```json
{
  "cellId": "<integer>",
  "locationAreaCode": "<integer>",
  "mobileCountryCode": "<integer>",
  "mobileNetworkCode": "<integer>",
  "age": "<integer>",
  "signalStrength": "<number>",
  "timingAdvance": "<number>"
}
```

