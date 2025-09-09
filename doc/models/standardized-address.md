
# Standardized Address

## Structure

`StandardizedAddress`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `FirstAddressLine` | `String` | Required | - | String getFirstAddressLine() | setFirstAddressLine(String firstAddressLine) |
| `CityStateZipAddressLine` | `String` | Required | - | String getCityStateZipAddressLine() | setCityStateZipAddressLine(String cityStateZipAddressLine) |
| `City` | `String` | Required | - | String getCity() | setCity(String city) |
| `State` | `String` | Required | - | String getState() | setState(String state) |
| `ZipCode` | `String` | Required | - | String getZipCode() | setZipCode(String zipCode) |
| `ZipCodeExtension` | `String` | Required | - | String getZipCodeExtension() | setZipCodeExtension(String zipCodeExtension) |

## Example (as JSON)

```json
{
  "firstAddressLine": "1600 AMPHITHEATRE PKWY",
  "cityStateZipAddressLine": "MOUNTAIN VIEW CA 94043-1351",
  "city": "MOUNTAIN VIEW",
  "state": "CA",
  "zipCode": "94043",
  "zipCodeExtension": "1351"
}
```

