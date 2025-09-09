# Roads API

```java
RoadsAPIController roadsAPIController = client.getRoadsAPIController();
```

## Class Name

`RoadsAPIController`

## Methods

* [Snaptoroads](../../doc/controllers/roads-api.md#snaptoroads)
* [Nearestroads](../../doc/controllers/roads-api.md#nearestroads)


# Snaptoroads

This service returns the best-fit road geometry for a given set of GPS coordinates. This service takes up to 100 GPS points collected along a route, and returns a similar set of data with the points snapped to the most likely roads the vehicle was traveling along. Optionally, you can request that the points be interpolated, resulting in a path that smoothly follows the geometry of the road.

```java
CompletableFuture<M200OK36> snaptoroadsAsync(
    final String path,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `path` | `String` | Query, Required | (Required) The path to be snapped. The path parameter accepts a list of latitude/longitude pairs. Latitude and longitude values should be separated by commas. Coordinates should be separated by the pipe character: "\|". For example: `path=60.170880,24.942795\|60.170879,24.942796\|60.170877,24.942796`.<br><br><div class="note">Note: The snapping algorithm works best for points that are not too far apart. If you observe odd snapping behavior, try creating paths that have points closer together. To ensure the best snap-to-road quality, you should aim to provide paths on which consecutive pairs of points are within 300m of each other. This will also help in handling any isolated, long jumps between consecutive points caused by GPS signal loss, or noise.</div><br> |
| `accept` | `String` | Header, Required | - |

## Response Type

[`M200OK36`](../../doc/models/m200-ok36.md)

## Example Usage

```java
String path = "<string>|<string>";
String accept = "application/json";

roadsAPIController.snaptoroadsAsync(path, accept).thenAccept(result -> {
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
  "snappedPoints": [
    {
      "location": {
        "latitude": -35.27800489993019,
        "longitude": 149.129531998742
      },
      "originalIndex": 0,
      "placeId": "ChIJr_xl0GdNFmsRsUtUbW7qABM"
    },
    {
      "location": {
        "latitude": -35.280323564795005,
        "longitude": 149.1290903128365
      },
      "originalIndex": 1,
      "placeId": "ChIJOyypT2hNFmsRZBtscGL0htw"
    },
    {
      "location": {
        "latitude": -35.28101395754623,
        "longitude": 149.1292430025548
      },
      "originalIndex": 2,
      "placeId": "ChIJv5r0smlNFmsR5nunau79Fv4"
    },
    {
      "location": {
        "latitude": -35.28146506991143,
        "longitude": 149.12978858234607
      },
      "originalIndex": 3,
      "placeId": "ChIJ601MoWlNFmsR5mvkfPp2ovA"
    },
    {
      "location": {
        "latitude": -35.28194399606459,
        "longitude": 149.1299842294294
      },
      "originalIndex": 4,
      "placeId": "ChIJ601MoWlNFmsR5mvkfPp2ovA"
    },
    {
      "location": {
        "latitude": -35.28282136229385,
        "longitude": 149.12956142620385
      },
      "originalIndex": 5,
      "placeId": "ChIJaUpThGlNFmsRMHWxoH7EOsc"
    },
    {
      "location": {
        "latitude": -35.28313383700836,
        "longitude": 149.12893500604946
      },
      "originalIndex": 6,
      "placeId": "ChIJWSb8ImpNFmsRp_4JAxJFE1A"
    },
    {
      "location": {
        "latitude": -35.284728747199374,
        "longitude": 149.12834860726772
      },
      "originalIndex": 7,
      "placeId": "ChIJtWxAZmpNFmsRlbUCkc6VtnA"
    }
  ]
}
```


# Nearestroads

This service returns individual road segments for a given set of GPS coordinates. This services takes up to 100 GPS points and returns the closest road segment for each point. The points passed do not need to be part of a continuous path.

```java
CompletableFuture<M200OK38> nearestroadsAsync(
    final String points,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `points` | `String` | Query, Required | (Required) The path to be snapped. The path parameter accepts a list of latitude/longitude pairs. Latitude and longitude values should be separated by commas. Coordinates should be separated by the pipe character: "\|". For example: `path=60.170880,24.942795\|60.170879,24.942796\|60.170877,24.942796`.<br><br><div class="note">Note: The snapping algorithm works best for points that are not too far apart. If you observe odd snapping behavior, try creating paths that have points closer together. To ensure the best snap-to-road quality, you should aim to provide paths on which consecutive pairs of points are within 300m of each other. This will also help in handling any isolated, long jumps between consecutive points caused by GPS signal loss, or noise.</div><br> |
| `accept` | `String` | Header, Required | - |

## Response Type

[`M200OK38`](../../doc/models/m200-ok38.md)

## Example Usage

```java
String points = "<string>|<string>";
String accept = "application/json";

roadsAPIController.nearestroadsAsync(points, accept).thenAccept(result -> {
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
  "snappedPoints": [
    {
      "location": {
        "latitude": 88441122.26690334,
        "longitude": 12352141.930863738
      },
      "placeId": "do consequat id",
      "originalIndex": -12608215.018332243
    },
    {
      "location": {
        "latitude": -94456748.83172014,
        "longitude": 42911047.81595835
      },
      "placeId": "laborum u",
      "originalIndex": -23092839.797481135
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`NearestRoads400ErrorException`](../../doc/models/nearest-roads-400-error-exception.md) |

