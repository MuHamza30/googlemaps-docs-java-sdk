# Air Quality API

```java
AirQualityAPIController airQualityAPIController = client.getAirQualityAPIController();
```

## Class Name

`AirQualityAPIController`

## Methods

* [Forecast](../../doc/controllers/air-quality-api.md#forecast)
* [Currentconditions](../../doc/controllers/air-quality-api.md#currentconditions)
* [History](../../doc/controllers/air-quality-api.md#history)
* [Heatmaptiles](../../doc/controllers/air-quality-api.md#heatmaptiles)


# Forecast

The [<code>forecast</code>](https://developers.google.com/maps/documentation/air-quality/reference/rest/v1/forecast/lookup) endpoint returns air quality forecast for a specific location for a given time range. You can control the which AQIs and pertinent information are returned (such as pollutants concentration level and health recommendations).

```java
CompletableFuture<Void> forecastAsync(
    final String body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `String` | Body, Required | - |

## Response Type

`void`

## Example Usage

```java
String body = "{\n  \"location\": {\n    \"latitude\": <latitude>,\n    \"longitude\": <longitude>\n  }\n//   \"extraComputations\": [\n//     enum (ExtraComputation)\n//   ],\n//   \"uaqiColorPalette\": enum (ColorPalette),\n//   \"customLocalAqis\": [\n//     {\n//       object (CustomLocalAqi)\n//     }\n//   ],\n//   \"pageSize\": integer,\n//   \"pageToken\": string,\n//   \"dateTime\": string,\n//   \"period\": {\n//     object (Interval)\n//   }\n//   // End of list of possible types for union field time_range.\n//   \"universalAqi\": boolean,\n//   \"languageCode\": string\n}";

airQualityAPIController.forecastAsync(body).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Currentconditions

The [<code>currentConditions</code>](https://developers.google.com/maps/documentation/air-quality/reference/rest/v1/currentConditions/lookup) endpoint provides current hourly air quality information. You can control which AQIs and pertinent information are returned (such as pollutants concentration level and health recommendations).

Current Air Quality API coverage can be found here: [https://developers.google.com/maps/documentation/air-quality/coverage](https://developers.google.com/maps/documentation/air-quality/coverage)

The `currerntConditions` endpoint of the Air Quality API provides several options to customize the types of computations returned and information provided in the response. These guide topics can help you get started:

| Topic | Description |
| --- | --- |
| [<b>Available options for </b><code><b>extraComputations</b></code><b> array</b>](https://developers.google.com/maps/documentation/air-quality/reference/rest/v1/ExtraComputation) | A quick reference for available `enums` that can be optionally enabled through the array. Specifying extra computations will result in the relevant elements and fields to be returned in the response. |
| [<b>Available options for </b><code><b>uaqiColorPalette</b></code><b> enum</b>](https://developers.google.com/maps/documentation/air-quality/reference/rest/v1/ColorPalette) | Determines the color palette used for the data provided by the "Universal Air Quality Index" (UAQI).  <br>  <br>**Note:** This color palette is relevant just for UAQI, other AQIs have a predetermined color palette that can't be controlled |
| [<b>Custom Air Quality by region</b>](https://developers.google.com/maps/documentation/air-quality/reference/rest/v1/CustomLocalAqi) | Expresses a 'country/region to AQI' relationship. Pairs a country/region with a desired AQI so that air quality data that is required for that country/region will be displayed according to the chosen AQI. |

```java
CompletableFuture<Void> currentconditionsAsync(
    final String body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `String` | Body, Required | - |

## Response Type

`void`

## Example Usage

```java
String body = "{\n  \"location\": {\n    \"latitude\": <latitude>,\n    \"longitude\": <longitude>\n  }\n    // \"extraComputations\": [\n  //   enum\n  // ],\n  // \"uaqiColorPalette\": enum,\n  // \"customLocalAqis\": [\n  //   {\n  //     {\n    //             \"regionCode\": string,\n    //             \"aqi\": string\n    //         }\n  //   }\n  // ],\n  // \"universalAqi\": boolean,\n  // \"languageCode\": string\n}";

airQualityAPIController.currentconditionsAsync(body).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# History

The [`history`](https://developers.google.com/maps/documentation/air-quality/reference/rest/v1/history/lookup) endpoint provides historical hourly air quality information for a specific location, for a given time range, up to a maximum of 30 days. You can control the which AQIs and pertinent information are returned (such as pollutants concentration level and health recommendations).

| Topic | Description |
| --- | --- |
| [<b>Available options for </b><code><b>extraComputations</b></code><b> array</b>](https://developers.google.com/maps/documentation/air-quality/reference/rest/v1/ExtraComputation) | A quick reference for available `enums` that can be optionally enabled through the array. Specifying extra computations will result in the relevant elements and fields to be returned in the response. |
| [<b>Available options for </b><code><b>uaqiColorPalette</b></code><b> enum</b>](https://developers.google.com/maps/documentation/air-quality/reference/rest/v1/ColorPalette) | Determines the color palette used for the data provided by the "Universal Air Quality Index" (UAQI).  <br>  <br>**Note:** This color palette is relevant just for UAQI, other AQIs have a predetermined color palette that can't be controlled |
| [<b>Custom Air Quality by region</b>](https://developers.google.com/maps/documentation/air-quality/reference/rest/v1/CustomLocalAqi) | Expresses a 'country/region to AQI' relationship. Pairs a country/region with a desired AQI so that air quality data that is required for that country/region will be displayed according to the chosen AQI. |
| [<b>Time interval for air quality</b>](https://developers.google.com/maps/documentation/air-quality/reference/rest/v1/Interval) | Represents a time interval, encoded as a Timestamp start (inclusive) and a Timestamp end (exclusive).<br/><br/>The start must be less than or equal to the end. When the start equals the end, the interval is empty (matches no time). When both start and end are unspecified, the interval matches any time. |

```java
CompletableFuture<Void> historyAsync(
    final String body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `String` | Body, Required | - |

## Response Type

`void`

## Example Usage

```java
String body = "{\n  \"dateTime\": <string>,\n  \"location\": {\n    \"latitude\": <latitude>,\n    \"longitude\": <longitude>\n  }\n  // \"pageSize\": integer,\n  // \"pageToken\": string,\n  // \"extraComputations\": [\n  //   enum (ExtraComputation)\n  // ],\n  // \"uaqiColorPalette\": enum (ColorPalette),\n  // \"customLocalAqis\": [\n  //   {\n  //     object (CustomLocalAqi)\n  //   }\n  // ],\n  // \"hours\": integer,\n  // \"period\": {\n  //   {\n    //            \"startTime\": string,\n    //            \"endTime\": string\n    //        }\n  // }\n  // // End of list of possible types for union field time_range.\n  // \"universalAqi\": boolean,\n  // \"languageCode\": string\n}";

airQualityAPIController.historyAsync(body).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Heatmaptiles

The [`heatmapTiles`](https://developers.google.com/maps/documentation/air-quality/reference/rest/v1/mapTypes.heatmapTiles/lookupHeatmapTile) endpoint provides air quality related heat maps through a tile overlay. A tile overlay is a collection of PNG image tiles that can be displayed on top of a Google Maps. Each image tile is (256 x 256 pixels).

| Topic | Description |
| --- | --- |
| [<b>Available options for `mapType` enum</b>](https://developers.google.com/maps/documentation/air-quality/reference/rest/v1/mapTypes.heatmapTiles/lookupHeatmapTile#path-parameters) | A quick reference of available `enums` that are available when requesting heatmap tiles from the API. <br/><br/> **Note:** This field is required as it is part of the request URL. See the `200 OK` examples for more information.|

```java
CompletableFuture<Void> heatmaptilesAsync()
```

## Response Type

`void`

## Example Usage

```java
airQualityAPIController.heatmaptilesAsync().thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

