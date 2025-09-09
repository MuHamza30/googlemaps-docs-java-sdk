
# Result 4

## Structure

`Result4`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AddressComponents` | [`List<AddressComponent2>`](../../doc/models/address-component-2.md) | Required | - | List<AddressComponent2> getAddressComponents() | setAddressComponents(List<AddressComponent2> addressComponents) |
| `FormattedAddress` | `String` | Required | - | String getFormattedAddress() | setFormattedAddress(String formattedAddress) |
| `Geometry` | [`Geometry`](../../doc/models/geometry.md) | Required | - | Geometry getGeometry() | setGeometry(Geometry geometry) |
| `PlaceId` | `String` | Required | - | String getPlaceId() | setPlaceId(String placeId) |
| `Types` | `List<String>` | Required | - | List<String> getTypes() | setTypes(List<String> types) |

## Example (as JSON)

```json
{
  "address_components": [
    {
      "long_name": "High Street",
      "short_name": "High St",
      "types": [
        "route"
      ]
    },
    {
      "long_name": "Hastings",
      "short_name": "Hastings",
      "types": [
        "postal_town"
      ]
    },
    {
      "long_name": "East Sussex",
      "short_name": "East Sussex",
      "types": [
        "administrative_area_level_2",
        "political"
      ]
    },
    {
      "long_name": "England",
      "short_name": "England",
      "types": [
        "administrative_area_level_1",
        "political"
      ]
    },
    {
      "long_name": "United Kingdom",
      "short_name": "GB",
      "types": [
        "country",
        "political"
      ]
    },
    {
      "long_name": "TN34",
      "short_name": "TN34",
      "types": [
        "postal_code",
        "postal_code_prefix"
      ]
    }
  ],
  "formatted_address": "High St, Hastings TN34, UK",
  "geometry": {
    "bounds": {
      "northeast": {
        "lat": 50.86038139999999,
        "lng": 0.596206
      },
      "southwest": {
        "lat": 50.8558471,
        "lng": 0.5904904
      }
    },
    "location": {
      "lat": 50.8584228,
      "lng": 0.5926006
    },
    "location_type": "GEOMETRIC_CENTER",
    "viewport": {
      "northeast": {
        "lat": 50.86038139999999,
        "lng": 0.596206
      },
      "southwest": {
        "lat": 50.8558471,
        "lng": 0.5904904
      }
    }
  },
  "place_id": "ChIJ-Ws929sa30cRKgsMNVkPyws",
  "types": [
    "route"
  ]
}
```

