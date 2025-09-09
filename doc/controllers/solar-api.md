# Solar API

```java
SolarAPIController solarAPIController = client.getSolarAPIController();
```

## Class Name

`SolarAPIController`

## Methods

* [Getbuildinginsights](../../doc/controllers/solar-api.md#getbuildinginsights)
* [Getdatalayers](../../doc/controllers/solar-api.md#getdatalayers)


# Getbuildinginsights

The [buildingInsights](https://developers.google.com/maps/documentation/solar/reference/rest/v1/buildingInsights) endpoint provides insights about the location, dimensions, and solar potential of a building. In particular, you can get information about:

- Solar potential, including solar panel size, annual amount of sunshine, carbon offset factors, and more

- Solar panel position, orientation, and energy production

- Estimated monthly energy bill of optimal solar layout and associated costs and benefits

To learn more about how the Solar API defines solar potential and sunniness, see [Solar API Concepts](https://developers.google.com/maps/documentation/solar/concepts).

```java
CompletableFuture<M200OK48> getbuildinginsightsAsync(
    final String locationLatitude,
    final String locationLongitude,
    final String requiredQuality)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `locationLatitude` | `String` | Query, Required | - |
| `locationLongitude` | `String` | Query, Required | - |
| `requiredQuality` | `String` | Query, Required | - |

## Response Type

[`M200OK48`](../../doc/models/m200-ok48.md)

## Example Usage

```java
String locationLatitude = "{{latitude}}";
String locationLongitude = "{{longitude}}";
String requiredQuality = "HIGH";

solarAPIController.getbuildinginsightsAsync(locationLatitude, locationLongitude, requiredQuality).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Getdatalayers

The [dataLayers](https://developers.google.com/maps/documentation/solar/reference/rest/v1/dataLayers) endpoint provides detailed solar information for a region surrounding a specified location. The endpoint returns 17 downloadable TIFF files, including:

- Digital surface model (DSM)

- RGB composite layer (aerial imagery)

- A mask layer that identifies the boundaries of the analysis

- Annual solar flux, or the annual yield of a given surface

- Monthly solar flux, or the monthly yield of a given surface

- Hourly shade (24 hours)

For more information about how the Solar API defines flux, see [Solar API Concepts](https://developers.google.com/maps/documentation/solar/concepts).

```java
CompletableFuture<M200OK50> getdatalayersAsync(
    final String locationLatitude,
    final String locationLongitude,
    final int radiusMeters,
    final String view,
    final String requiredQuality,
    final double pixelSizeMeters)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `locationLatitude` | `String` | Query, Required | - |
| `locationLongitude` | `String` | Query, Required | - |
| `radiusMeters` | `int` | Query, Required | - |
| `view` | `String` | Query, Required | - |
| `requiredQuality` | `String` | Query, Required | - |
| `pixelSizeMeters` | `double` | Query, Required | - |

## Response Type

[`M200OK50`](../../doc/models/m200-ok50.md)

## Example Usage

```java
String locationLatitude = "{{latitude}}";
String locationLongitude = "{{longitude}}";
int radiusMeters = 100;
String view = "FULL_LAYERS";
String requiredQuality = "HIGH";
double pixelSizeMeters = 0.5D;

solarAPIController.getdatalayersAsync(locationLatitude, locationLongitude, radiusMeters, view, requiredQuality, pixelSizeMeters).thenAccept(result -> {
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
  "imageryDate": {
    "year": 2022,
    "month": 4,
    "day": 6
  },
  "imageryProcessedDate": {
    "year": 2023,
    "month": 8,
    "day": 4
  },
  "dsmUrl": "https://solar.googleapis.com/v1/geoTiff:get?id=NGFhM2ZlZWVhMTEzMWQ2OWUwMzlkNTZlZWJlZGM0YWItYmFkYzI4ODIyMTU2YTM2YjEyZDZjMjJlYmFlMWFhYWU6RFNNOkhJR0g",
  "rgbUrl": "https://solar.googleapis.com/v1/geoTiff:get?id=ZDliNTY2ZWNlNWM0NDFkYzJlYjA2Mjg1YmJkN2UzODctMDZjNTVkNjlmOWE1MDRmZGI5YzhiZWQwYzRhZTc5OWY6UkdCOkhJR0g",
  "maskUrl": "https://solar.googleapis.com/v1/geoTiff:get?id=NzJmNDczZDBkNTk1MjA1NGUwN2UyZmNjYTI1YjY3ZWEtMjM0NGU1MWQyNmI5NjE3ZjIyYTdmNTZhYmExYTA4Y2Q6TUFTSzpISUdI",
  "annualFluxUrl": "https://solar.googleapis.com/v1/geoTiff:get?id=OTk2NjYxYWZiZTMwZWY3YWZmZTg3NDRiZTExMDUyYzItZjcyMjY2ZGQxYWRhZjc3YmZkYmY5MTI3YTJhYzBiOTU6QU5OVUFMX0ZMVVg6SElHSA",
  "monthlyFluxUrl": "https://solar.googleapis.com/v1/geoTiff:get?id=YzhhNjBlNTEzZjU2MmRjNDVjNWQ2YWUxNzJkYWZiY2MtNTc4NzNjNDE0YmIwMmVhM2Y1ZjYwYWQyZDczODI4ODY6TU9OVEhMWV9GTFVYOkhJR0g",
  "hourlyShadeUrls": [
    "https://solar.googleapis.com/v1/geoTiff:get?id=NGM1ZGQ2Y2E4ZTFkNjA1NjViMDM4MTBjMzc2ZTY0NGEtOWQzZWUxZGZlYmRhZjY1YzdlOGNmMTQ3NGE1NTZmMTg6SE9VUkxZX1NIQURFOkhJR0g",
    "https://solar.googleapis.com/v1/geoTiff:get?id=NDNlNDNiNDMzMGFiYTAzMGEzOGFiMDMzZmMzMWU2ZmItMDQ4MmVhOTkyYjhhZGM5YmFjNmJmN2I4YjVlMTU0MWM6SE9VUkxZX1NIQURFOkhJR0g",
    "https://solar.googleapis.com/v1/geoTiff:get?id=NzcwZWI5MmFkMjJkMmI3MjdmN2E2Yjc5OTE2ODFlMjMtMzcxNjNlN2NhNThlYTUxNThlMjMxOTA1ZDFjNjA3YTU6SE9VUkxZX1NIQURFOkhJR0g",
    "https://solar.googleapis.com/v1/geoTiff:get?id=MjZjMTdiYmNkYWJjMDhiZjBkN2M1ZDRjZmYwMzUxY2YtMGUwOWUxMTFjMTdhNWQ5ZDIwNTVlNjA1MWJiMzk3NWI6SE9VUkxZX1NIQURFOkhJR0g",
    "https://solar.googleapis.com/v1/geoTiff:get?id=ZDdmOTZiOWM4NzQ3NzZkMDM2MDQ3MTUwMWJkNDE3M2MtODFiMmQ4ZjVlNDlmOTdhOTdjYjFhYTQ0MThiNjdmYzY6SE9VUkxZX1NIQURFOkhJR0g",
    "https://solar.googleapis.com/v1/geoTiff:get?id=MDA0NmYyNDIzNmViZmZiMzU0NGNjZjc5NDc4NDI2NzctZmYwMmNmODg3MWE3ZWM0YTM5NmQxZGQ3YzIyZGNmMTE6SE9VUkxZX1NIQURFOkhJR0g",
    "https://solar.googleapis.com/v1/geoTiff:get?id=ODUxNjM0ODI4NTBlZTU1MjRjZjIxMTcwNTNhNzc4NWYtMTM2OTk0YmJmY2FjNGZlNTAyNTI1M2EyMmQ0MzA2Y2Q6SE9VUkxZX1NIQURFOkhJR0g",
    "https://solar.googleapis.com/v1/geoTiff:get?id=ZGIyMWUwNzNiOGFmOGU5NmFjMzM0MzMwMTkxOWU2NmEtNDU1YzM0NjhkYTljZmM0ZDMyMjI3MjQ3OWQ1NjhiMjg6SE9VUkxZX1NIQURFOkhJR0g",
    "https://solar.googleapis.com/v1/geoTiff:get?id=ZTA2YTNkN2M5ODI2Y2ExZDgwYjAzZDI2ZjIwZTQ4NDAtOTc2ZjU3MjE4ODY3NTIxOWZkNWU2OTA3NDk3NjAwNmU6SE9VUkxZX1NIQURFOkhJR0g",
    "https://solar.googleapis.com/v1/geoTiff:get?id=ZGM4MGEzOTMwMjZjZTM4MDRjYWIyNmI0MDI0MjNjMTAtYWQ5NzlhMWIwNTg4NGMwM2JkNWU3MDFmZDIwYzdjNWU6SE9VUkxZX1NIQURFOkhJR0g",
    "https://solar.googleapis.com/v1/geoTiff:get?id=ODdjYTlhNWQwYzQ5YmZiODNlMGJmMmFkMTgwYTk2YTctM2RjZGYzNjExNTE5YWQ3Y2IzMGFkZWI4Nzk3MmI0OTg6SE9VUkxZX1NIQURFOkhJR0g",
    "https://solar.googleapis.com/v1/geoTiff:get?id=ZDExN2I0NDhlMzZlOWQ1NmNkNTYzN2FiYmI2ZDU4MWEtZTUxNzg0YTM1M2M3YTk5ZmI4ZTE5MjQ1ZDZlZWRkMDI6SE9VUkxZX1NIQURFOkhJR0g"
  ],
  "imageryQuality": "HIGH"
}
```

