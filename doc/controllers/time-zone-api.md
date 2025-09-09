# Time Zone API

```java
TimeZoneAPIController timeZoneAPIController = client.getTimeZoneAPIController();
```

## Class Name

`TimeZoneAPIController`


# Timezone

The Time Zone API provides a simple interface to request the time zone for locations on the surface of the earth, as well as the time offset from UTC for each of those locations. You request the time zone information for a specific latitude/longitude pair and date. The API returns the name of that time zone, the time offset from UTC, and the daylight savings offset.

```java
CompletableFuture<M200OK46> timezoneAsync(
    final String location,
    final String timestamp,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location` | `String` | Query, Required | (Required) A comma-separated latitude,longitude tuple, `location=39.6034810,-119.6822510`, representing the location to look up. |
| `timestamp` | `String` | Query, Required | (Required) The desired time as seconds since midnight, January 1, 1970 UTC. The Time Zone API uses the `timestamp` to determine whether or not Daylight Savings should be applied, based on the time zone of the `location`.<br><br>Note that the API does not take historical time zones into account. That is, if you specify a past timestamp, the API does not take into account the possibility that the location was previously in a different time zone. |
| `accept` | `String` | Header, Required | - |

## Response Type

[`M200OK46`](../../doc/models/m200-ok46.md)

## Example Usage

```java
String location = "<string>";
String timestamp = "<number>";
String accept = "application/json";

timeZoneAPIController.timezoneAsync(location, timestamp, accept).thenAccept(result -> {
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
  "dstOffset": 0,
  "rawOffset": -28800,
  "status": "OK",
  "timeZoneId": "America/Los_Angeles",
  "timeZoneName": "Pacific Standard Time"
}
```

