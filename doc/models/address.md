
# Address

## Structure

`Address`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `RegionCode` | `String` | Required | - | String getRegionCode() | setRegionCode(String regionCode) |
| `Locality` | `String` | Required | - | String getLocality() | setLocality(String locality) |
| `AddressLines` | `List<String>` | Required | - | List<String> getAddressLines() | setAddressLines(List<String> addressLines) |

## Example (as JSON)

```json
{
  "regionCode": "US",
  "locality": "Mountain View",
  "addressLines": [
    "1600 Amphitheatre Pkwy"
  ]
}
```

