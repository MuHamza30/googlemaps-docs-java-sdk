
# Address 1

## Structure

`Address1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `FormattedAddress` | `String` | Required | - | String getFormattedAddress() | setFormattedAddress(String formattedAddress) |
| `PostalAddress` | [`PostalAddress`](../../doc/models/postal-address.md) | Required | - | PostalAddress getPostalAddress() | setPostalAddress(PostalAddress postalAddress) |
| `AddressComponents` | [`List<AddressComponent>`](../../doc/models/address-component.md) | Required | - | List<AddressComponent> getAddressComponents() | setAddressComponents(List<AddressComponent> addressComponents) |

## Example (as JSON)

```json
{
  "formattedAddress": "1600 Amphitheatre Parkway, Mountain View, CA 94043-1351, USA",
  "postalAddress": {
    "regionCode": "US",
    "languageCode": "en",
    "postalCode": "94043-1351",
    "administrativeArea": "CA",
    "locality": "Mountain View",
    "addressLines": [
      "1600 Amphitheatre Pkwy"
    ]
  },
  "addressComponents": [
    {
      "componentName": {
        "text": "1600",
        "languageCode": "languageCode8"
      },
      "componentType": "street_number",
      "confirmationLevel": "CONFIRMED",
      "inferred": false
    },
    {
      "componentName": {
        "text": "Amphitheatre Parkway",
        "languageCode": "en"
      },
      "componentType": "route",
      "confirmationLevel": "CONFIRMED",
      "inferred": false
    },
    {
      "componentName": {
        "text": "Mountain View",
        "languageCode": "en"
      },
      "componentType": "locality",
      "confirmationLevel": "CONFIRMED",
      "inferred": false
    },
    {
      "componentName": {
        "text": "USA",
        "languageCode": "en"
      },
      "componentType": "country",
      "confirmationLevel": "CONFIRMED",
      "inferred": false
    },
    {
      "componentName": {
        "text": "94043",
        "languageCode": "languageCode8"
      },
      "componentType": "postal_code",
      "confirmationLevel": "CONFIRMED",
      "inferred": true
    },
    {
      "componentName": {
        "text": "CA",
        "languageCode": "en"
      },
      "componentType": "administrative_area_level_1",
      "confirmationLevel": "CONFIRMED",
      "inferred": true
    },
    {
      "componentName": {
        "text": "1351",
        "languageCode": "languageCode8"
      },
      "componentType": "postal_code_suffix",
      "confirmationLevel": "CONFIRMED",
      "inferred": true
    }
  ]
}
```

