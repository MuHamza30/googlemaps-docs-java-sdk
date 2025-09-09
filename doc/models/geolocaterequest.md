
# Geolocaterequest

## Structure

`Geolocaterequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `HomeMobileCountryCode` | `String` | Required | - | String getHomeMobileCountryCode() | setHomeMobileCountryCode(String homeMobileCountryCode) |
| `HomeMobileNetworkCode` | `String` | Required | - | String getHomeMobileNetworkCode() | setHomeMobileNetworkCode(String homeMobileNetworkCode) |
| `RadioType` | `String` | Required | - | String getRadioType() | setRadioType(String radioType) |
| `Carrier` | `String` | Required | - | String getCarrier() | setCarrier(String carrier) |
| `ConsiderIp` | `String` | Required | - | String getConsiderIp() | setConsiderIp(String considerIp) |
| `CellTowers` | [`List<CellTower>`](../../doc/models/cell-tower.md) | Required | - | List<CellTower> getCellTowers() | setCellTowers(List<CellTower> cellTowers) |
| `WifiAccessPoints` | [`List<WifiAccessPoint>`](../../doc/models/wifi-access-point.md) | Required | - | List<WifiAccessPoint> getWifiAccessPoints() | setWifiAccessPoints(List<WifiAccessPoint> wifiAccessPoints) |

## Example (as JSON)

```json
{
  "homeMobileCountryCode": "<integer>",
  "homeMobileNetworkCode": "<integer>",
  "radioType": "<string>",
  "carrier": "<string>",
  "considerIp": "<string>",
  "cellTowers": [
    {
      "cellId": "<integer>",
      "locationAreaCode": "<integer>",
      "mobileCountryCode": "<integer>",
      "mobileNetworkCode": "<integer>",
      "age": "<integer>",
      "signalStrength": "<number>",
      "timingAdvance": "<number>"
    },
    {
      "cellId": "<integer>",
      "locationAreaCode": "<integer>",
      "mobileCountryCode": "<integer>",
      "mobileNetworkCode": "<integer>",
      "age": "<integer>",
      "signalStrength": "<number>",
      "timingAdvance": "<number>"
    }
  ],
  "wifiAccessPoints": [
    {
      "macAddress": "<string>",
      "signalStrength": "<integer>",
      "signalToNoiseRatio": "<integer>",
      "age": "<integer>",
      "channel": "<integer>"
    },
    {
      "macAddress": "<string>",
      "signalStrength": "<integer>",
      "signalToNoiseRatio": "<integer>",
      "age": "<integer>",
      "channel": "<integer>"
    }
  ]
}
```

