# Geolocation API

```java
GeolocationAPIController geolocationAPIController = client.getGeolocationAPIController();
```

## Class Name

`GeolocationAPIController`


# Geolocate

Geolocation API returns a location and accuracy radius based on information about cell towers and WiFi nodes that the mobile client can detect. This document describes the protocol used to send this data to the server and to return a response to the client.

Communication is done over HTTPS using POST. Both request and response are formatted as JSON, and the content type of both is `application/json`.

You must specify a key in your request, included as the value of a`key` parameter. A `key` is your application's  API key. This key identifies your application for purposes of quota management. Learn how to [get a key](https://developers.google.com/maps/documentation/geolocation/get-api-key).

```java
CompletableFuture<M200OK14> geolocateAsync(
    final String accept,
    final Geolocaterequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `String` | Header, Required | - |
| `body` | [`Geolocaterequest`](../../doc/models/geolocaterequest.md) | Body, Required | - |

## Response Type

[`M200OK14`](../../doc/models/m200-ok14.md)

## Example Usage

```java
String accept = "application/json";
Geolocaterequest body = new Geolocaterequest.Builder(
    "<integer>",
    "<integer>",
    "<string>",
    "<string>",
    "<string>",
    Arrays.asList(
        new CellTower.Builder(
            "<integer>",
            "<integer>",
            "<integer>",
            "<integer>",
            "<integer>",
            "<number>",
            "<number>"
        )
        .build(),
        new CellTower.Builder(
            "<integer>",
            "<integer>",
            "<integer>",
            "<integer>",
            "<integer>",
            "<number>",
            "<number>"
        )
        .build()
    ),
    Arrays.asList(
        new WifiAccessPoint.Builder(
            "<string>",
            "<integer>",
            "<integer>",
            "<integer>",
            "<integer>"
        )
        .build(),
        new WifiAccessPoint.Builder(
            "<string>",
            "<integer>",
            "<integer>",
            "<integer>",
            "<integer>"
        )
        .build()
    )
)
.build();

geolocationAPIController.geolocateAsync(accept, body).thenAccept(result -> {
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
  "location": {
    "lat": 37.421925,
    "lng": -122.0841293
  },
  "accuracy": 30
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`Geolocate400ErrorException`](../../doc/models/geolocate-400-error-exception.md) |
| 404 | Not Found | [`Geolocate404ErrorException`](../../doc/models/geolocate-404-error-exception.md) |

