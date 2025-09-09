
# Result

## Structure

`Result`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Verdict` | [`Verdict`](../../doc/models/verdict.md) | Required | - | Verdict getVerdict() | setVerdict(Verdict verdict) |
| `Address` | [`Address1`](../../doc/models/address-1.md) | Required | - | Address1 getAddress() | setAddress(Address1 address) |
| `Geocode` | [`Geocode`](../../doc/models/geocode.md) | Required | - | Geocode getGeocode() | setGeocode(Geocode geocode) |
| `Metadata` | [`Metadata`](../../doc/models/metadata.md) | Required | - | Metadata getMetadata() | setMetadata(Metadata metadata) |
| `UspsData` | [`UspsData`](../../doc/models/usps-data.md) | Required | - | UspsData getUspsData() | setUspsData(UspsData uspsData) |

## Example (as JSON)

```json
{
  "verdict": {
    "inputGranularity": "PREMISE",
    "validationGranularity": "PREMISE",
    "geocodeGranularity": "PREMISE",
    "addressComplete": true,
    "hasInferredComponents": true
  },
  "address": {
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
  },
  "geocode": {
    "location": {
      "latitude": 37.422535,
      "longitude": -122.0847281
    },
    "plusCode": {
      "globalCode": "849VCWF8+24"
    },
    "bounds": {
      "low": {
        "latitude": 37.422535,
        "longitude": -122.0847281
      },
      "high": {
        "latitude": 37.422535,
        "longitude": -122.0847281
      }
    },
    "placeId": "ChIJF4Yf2Ry7j4AR__1AkytDyAE",
    "placeTypes": [
      "street_address"
    ]
  },
  "metadata": {
    "business": true,
    "residential": false
  },
  "uspsData": {
    "standardizedAddress": {
      "firstAddressLine": "1600 AMPHITHEATRE PKWY",
      "cityStateZipAddressLine": "MOUNTAIN VIEW CA 94043-1351",
      "city": "MOUNTAIN VIEW",
      "state": "CA",
      "zipCode": "94043",
      "zipCodeExtension": "1351"
    },
    "deliveryPointCode": "00",
    "deliveryPointCheckDigit": "0",
    "dpvConfirmation": "Y",
    "dpvFootnote": "AABB",
    "dpvCmra": "N",
    "dpvVacant": "N",
    "dpvNoStat": "Y",
    "carrierRouteIndicator": "D",
    "postOfficeCity": "MOUNTAIN VIEW",
    "postOfficeState": "CA",
    "fipsCountyCode": "085",
    "county": "SANTA CLARA",
    "elotNumber": "0103",
    "elotFlag": "A",
    "addressRecordType": "S",
    "dpvNoStatReasonCode": 5,
    "dpvDrop": "N",
    "dpvThrowback": "N",
    "dpvNonDeliveryDays": "N",
    "dpvNoSecureLocation": "N",
    "dpvPbsa": "N",
    "dpvDoorNotAccessible": "N",
    "dpvEnhancedDeliveryCode": "Y"
  }
}
```

