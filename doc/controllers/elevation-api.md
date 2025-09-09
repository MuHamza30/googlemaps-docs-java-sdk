# Elevation API

```java
ElevationAPIController elevationAPIController = client.getElevationAPIController();
```

## Class Name

`ElevationAPIController`


# Elevation

The Elevation API provides a simple interface to query locations on the earth for elevation data. Additionally, you may request sampled elevation data along paths, allowing you to calculate elevation changes along routes. With the Elevation API, you can develop hiking and biking applications, positioning applications, or low resolution surveying applications.

Elevation data is available for all locations on the surface of the earth, including depth locations on the ocean floor (which return negative values). In those cases where Google does not possess exact elevation measurements at the precise location you request, the service interpolates and returns an averaged value using the four nearest locations. Elevation values are expressed relative to local mean sea level (LMSL).

Requests to the Elevation API utilize different parameters based on whether the request is for discrete locations or for an ordered path. For discrete locations, requests for elevation return data on the specific locations passed in the request; for paths, elevation requests are instead sampled along the given path.

```java
CompletableFuture<M200OK10> elevationAsync(
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `String` | Header, Required | - |

## Response Type

[`M200OK10`](../../doc/models/m200-ok10.md)

## Example Usage

```java
String accept = "application/json";

elevationAPIController.elevationAsync(accept).thenAccept(result -> {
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
      "elevation": 1608.637939453125,
      "location": {
        "lat": 39.7391536,
        "lng": -104.9847034
      },
      "resolution": 4.771975994110107
    }
  ],
  "status": "OK"
}
```

