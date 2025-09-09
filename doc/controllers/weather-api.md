# Weather API

```java
WeatherAPIController weatherAPIController = client.getWeatherAPIController();
```

## Class Name

`WeatherAPIController`

## Methods

* [Getcurrentconditions](../../doc/controllers/weather-api.md#getcurrentconditions)
* [Forecast Days](../../doc/controllers/weather-api.md#forecast-days)
* [Forecast Hours](../../doc/controllers/weather-api.md#forecast-hours)
* [History Hours](../../doc/controllers/weather-api.md#history-hours)


# Getcurrentconditions

```java
CompletableFuture<Void> getcurrentconditionsAsync(
    final String locationLatitude,
    final String locationLongitude,
    final String unitsSystem,
    final String languageCode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `locationLatitude` | `String` | Query, Required | Required. The latitude for the location where weather is being requested |
| `locationLongitude` | `String` | Query, Required | Required. The longitude for the location where weather is being requested |
| `unitsSystem` | `String` | Query, Required | Optional. The units system to use for the returned weather conditions. If not provided, the returned weather conditions will be in the metric system (default = METRIC). |
| `languageCode` | `String` | Query, Required | Optional. Allows the client to choose the language for the response. If data cannot be provided for that language, the API uses the closest match. Allowed values rely on the IETF BCP-47 standard. The default value is "en". |

## Response Type

`void`

## Example Usage

```java
String locationLatitude = "<number>";
String locationLongitude = "<number>";
String unitsSystem = "<enum>";
String languageCode = "<string>";

weatherAPIController.getcurrentconditionsAsync(locationLatitude, locationLongitude, unitsSystem, languageCode).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Forecast Days

```java
CompletableFuture<Void> forecastDaysAsync(
    final String locationLatitude,
    final String locationLongitude,
    final String pageSize,
    final String pageToken,
    final String days,
    final String languageCode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `locationLatitude` | `String` | Query, Required | Required. The latitude to get the daily forecast for the requested location. |
| `locationLongitude` | `String` | Query, Required | Required. The longitude to get the daily forecast for the requested location. |
| `pageSize` | `String` | Query, Required | Optional. The maximum number of daily forecast records to return per page - a value from 1 to 10 (inclusive). The default value is 5. |
| `pageToken` | `String` | Query, Required | Optional. A page token received from a previous request. It is used to retrieve the subsequent page. |
| `days` | `String` | Query, Required | Optional. Limits the amount of total days to fetch starting from the current day - a value from 1 to 10 (inclusive). The default value is the maximum allowed value of 10. |
| `languageCode` | `String` | Query, Required | Optional. Allows the client to choose the language for the response. If data cannot be provided for that language, the API uses the closest match. Allowed values rely on the IETF BCP-47 standard. The default value is "en". |

## Response Type

`void`

## Example Usage

```java
String locationLatitude = "<number>";
String locationLongitude = "<number>";
String pageSize = "<integer>";
String pageToken = "<string>";
String days = "<integer>";
String languageCode = "<string>";

weatherAPIController.forecastDaysAsync(locationLatitude, locationLongitude, pageSize, pageToken, days, languageCode).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Forecast Hours

```java
CompletableFuture<Void> forecastHoursAsync(
    final String locationLatitude,
    final String locationLongitude,
    final String unitsSystem,
    final String pageSize,
    final String pageToken,
    final String days,
    final String languageCode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `locationLatitude` | `String` | Query, Required | Required. The latitude to get the daily forecast for the requested location. |
| `locationLongitude` | `String` | Query, Required | Required. The longitude to get the daily forecast for the requested location. |
| `unitsSystem` | `String` | Query, Required | Optional. The units system to use for the returned weather conditions. If not provided, the returned weather conditions will be in the metric system (default = METRIC). |
| `pageSize` | `String` | Query, Required | Optional. The maximum number of hourly forecast records to return per page - a value from 1 to 24 (inclusive). The default is the maximum allowed value of 24. |
| `pageToken` | `String` | Query, Required | Optional. A page token received from a previous request. It is used to retrieve the subsequent page. |
| `days` | `String` | Query, Required | Optional. Limits the amount of total hours to fetch starting from the current hour - a value from 1 to 240 (inclusive). The default is the maximum allowed value of 240. |
| `languageCode` | `String` | Query, Required | Optional. Allows the client to choose the language for the response. If data cannot be provided for that language, the API uses the closest match. Allowed values rely on the IETF BCP-47 standard. The default value is "en". |

## Response Type

`void`

## Example Usage

```java
String locationLatitude = "<number>";
String locationLongitude = "<number>";
String unitsSystem = "<enum>";
String pageSize = "<integer>";
String pageToken = "<string>";
String days = "<integer>";
String languageCode = "<string>";

weatherAPIController.forecastHoursAsync(locationLatitude, locationLongitude, unitsSystem, pageSize, pageToken, days, languageCode).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# History Hours

```java
CompletableFuture<Void> historyHoursAsync(
    final String locationLatitude,
    final String locationLongitude,
    final String unitsSystem,
    final String pageSize,
    final String pageToken,
    final String hours,
    final String languageCode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `locationLatitude` | `String` | Query, Required | Required. The latitude to get the daily forecast for the requested location. |
| `locationLongitude` | `String` | Query, Required | Required. The longitude to get the daily forecast for the requested location. |
| `unitsSystem` | `String` | Query, Required | Optional. The units system to use for the returned weather conditions. If not provided, the returned weather conditions will be in the metric system (default = METRIC). |
| `pageSize` | `String` | Query, Required | Optional. The maximum number of hourly historical records to return per page - a value from 1 to 24 (inclusive). The default is the maximum allowed value of 24. |
| `pageToken` | `String` | Query, Required | Optional. A page token received from a previous request. It is used to retrieve the subsequent page. |
| `hours` | `String` | Query, Required | Optional. Limits the amount of total hours to fetch starting from the last hour - a from 1 to 24 (inclusive). The default is the maximum allowed value of 24. |
| `languageCode` | `String` | Query, Required | Optional. Allows the client to choose the language for the response. If data cannot be provided for that language, the API uses the closest match. Allowed values rely on the IETF BCP-47 standard. The default value is "en". |

## Response Type

`void`

## Example Usage

```java
String locationLatitude = "<number>";
String locationLongitude = "<number>";
String unitsSystem = "<enum>";
String pageSize = "<integer>";
String pageToken = "<string>";
String hours = "<integer>";
String languageCode = "<string>";

weatherAPIController.historyHoursAsync(locationLatitude, locationLongitude, unitsSystem, pageSize, pageToken, hours, languageCode).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

