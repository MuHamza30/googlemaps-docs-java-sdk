# Distance Matrix API Legacy

```java
DistanceMatrixAPILegacyController distanceMatrixAPILegacyController = client.getDistanceMatrixAPILegacyController();
```

## Class Name

`DistanceMatrixAPILegacyController`


# Distancematrix

The Distance Matrix API is a service that provides travel distance and time for a matrix of origins and destinations. The API returns information based on the recommended route between start and end points, as calculated by the Google Maps API, and consists of rows containing duration and distance values for each pair.

```java
CompletableFuture<M200OK8> distancematrixAsync(
    final String destinations,
    final String origins,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `destinations` | `String` | Query, Required | (Required) One or more locations to use as the finishing point for calculating travel distance and time. The options for the destinations parameter are the same as for the origins parameter. |
| `origins` | `String` | Query, Required | (Required) The starting point for calculating travel distance and time. You can supply one or more locations separated by the pipe character (\|), in the form of a place ID, an address, or latitude/longitude coordinates:<br><br>- **Place ID**: If you supply a place ID, you must prefix it with `place_id:`.<br>- **Address**: If you pass an address, the service geocodes the string and converts it to a latitude/longitude coordinate to calculate distance. This coordinate may be different from that returned by the Geocoding API, for example a building entrance rather than its center.<br>  <div class="note">Note: using place IDs is preferred over using addresses or latitude/longitude coordinates. Using coordinates will always result in the point being snapped to the road nearest to those coordinates - which may not be an access point to the property, or even a road that will quickly or safely lead to the destination. Using the address will provide the distance to the center of the building, as opposed to an entrance to the building.</div><br>- **Coordinates**: If you pass latitude/longitude coordinates, they they will snap to the nearest road. Passing a place ID is preferred. If you do pass coordinates, ensure that no space exists between the latitude and longitude values.<br>- **Plus codes** must be formatted as a global code or a compound code. Format plus codes as shown here (plus signs are url-escaped to %2B and spaces are url-escaped to %20):<br>  - **global code** is a 4 character area code and 6 character or longer local code (`849VCWC8+R9` is encoded to `849VCWC8%2BR9`).<br>  - **compound code** is a 6 character or longer local code with an explicit location (`CWC8+R9 Mountain View, CA, USA` is encoded to `CWC8%2BR9%20Mountain%20View%20CA%20USA`).<br>- **Encoded Polyline** Alternatively, you can supply an encoded set of coordinates using the [Encoded Polyline Algorithm](https://developers.google.com/maps/documentation/utilities/polylinealgorithm). This is particularly useful if you have a large number of origin points, because the URL is significantly shorter when using an encoded polyline.<br>  - Encoded polylines must be prefixed with `enc:` and followed by a colon `:`. For example: `origins=enc:gfo}EtohhU:`<br>  - You can also include multiple encoded polylines, separated by the pipe character `\|`. For example:<br>    ```<br>    origins=enc:wc~oAwquwMdlTxiKtqLyiK:\|enc:c~vnAamswMvlTor{@literal @}tjGi}L:\|enc:udymA{~bxM:<br>    ``` |
| `accept` | `String` | Header, Required | - |

## Response Type

[`M200OK8`](../../doc/models/m200-ok8.md)

## Example Usage

```java
String destinations = "<string>|<string>";
String origins = "<string>|<string>";
String accept = "application/json";

distanceMatrixAPILegacyController.distancematrixAsync(destinations, origins, accept).thenAccept(result -> {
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
  "destination_addresses": [
    "Victoria, BC, Canada"
  ],
  "origin_addresses": [
    "Seattle, WA, USA"
  ],
  "rows": [
    {
      "elements": [
        {
          "distance": {
            "text": "341 km",
            "value": 341123
          },
          "duration": {
            "text": "5 hours 36 mins",
            "value": 20168
          },
          "status": "OK"
        }
      ]
    }
  ],
  "status": "OK"
}
```

