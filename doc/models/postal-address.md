
# Postal Address

## Structure

`PostalAddress`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `RegionCode` | `String` | Required | - | String getRegionCode() | setRegionCode(String regionCode) |
| `LanguageCode` | `String` | Required | - | String getLanguageCode() | setLanguageCode(String languageCode) |
| `PostalCode` | `String` | Required | - | String getPostalCode() | setPostalCode(String postalCode) |
| `AdministrativeArea` | `String` | Required | - | String getAdministrativeArea() | setAdministrativeArea(String administrativeArea) |
| `Locality` | `String` | Required | - | String getLocality() | setLocality(String locality) |
| `AddressLines` | `List<String>` | Required | - | List<String> getAddressLines() | setAddressLines(List<String> addressLines) |

## Example (as JSON)

```json
{
  "regionCode": "US",
  "languageCode": "en",
  "postalCode": "94043-1351",
  "administrativeArea": "CA",
  "locality": "Mountain View",
  "addressLines": [
    "1600 Amphitheatre Pkwy"
  ]
}
```

