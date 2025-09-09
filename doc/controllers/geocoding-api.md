# Geocoding API

```java
GeocodingAPIController geocodingAPIController = client.getGeocodingAPIController();
```

## Class Name

`GeocodingAPIController`


# Geocode

The Geocoding API is a service that provides geocoding and reverse geocoding of addresses.

**Geocoding** is the process of converting addresses (like a street address) into geographic coordinates (like latitude and longitude), which you can use to place markers on a map, or position the map.

**Reverse geocoding** is the process of converting geographic coordinates into a human-readable address.

You can also use the Geocoding API to find the address for a given place ID.

To see countries currently supported by the Google Maps Platform Geocoding API, please consult the [Google Maps coverage data](https://developers.google.com/maps/coverage). The accuracy of geocoded locations may vary per country, so you should consider using the returned `location_type` field to determine if a good enough match has been found for the purposes of your application. Please note that the availability of geocoding data depends on our contracts with data providers, so it is subject to change.

```java
CompletableFuture<M200OK12> geocodeAsync(
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `String` | Header, Required | - |

## Response Type

[`M200OK12`](../../doc/models/m200-ok12.md)

## Example Usage

```java
String accept = "application/json";

geocodingAPIController.geocodeAsync(accept).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "results": [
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
  ],
  "status": "OK"
}
```

