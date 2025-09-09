
# Wifi Access Point

## Structure

`WifiAccessPoint`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MacAddress` | `String` | Required | - | String getMacAddress() | setMacAddress(String macAddress) |
| `SignalStrength` | `String` | Required | - | String getSignalStrength() | setSignalStrength(String signalStrength) |
| `SignalToNoiseRatio` | `String` | Required | - | String getSignalToNoiseRatio() | setSignalToNoiseRatio(String signalToNoiseRatio) |
| `Age` | `String` | Required | - | String getAge() | setAge(String age) |
| `Channel` | `String` | Required | - | String getChannel() | setChannel(String channel) |

## Example (as JSON)

```json
{
  "macAddress": "<string>",
  "signalStrength": "<integer>",
  "signalToNoiseRatio": "<integer>",
  "age": "<integer>",
  "channel": "<integer>"
}
```

