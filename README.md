
# Getting Started with Google Maps Platform – Core APIs

## Introduction

This is an API collection of all of the current Google Maps Platform Core APIs. Please visit the [Google Maps homepage](https://mapsplatform.google.com/) for more information.

## Install the Package

Install the SDK by adding the following dependency in your project's pom.xml file:

```xml
<dependency>
  <groupId>io.sdks</groupId>
  <artifactId>apimatic-google-maps-sdk</artifactId>
  <version>1.0.0</version>
</dependency>
```

You can also view the package at:
https://central.sonatype.com/artifact/io.sdks/apimatic-google-maps-sdk/1.0.0

## Test the SDK

The generated code and the server can be tested using automatically generated test cases.
JUnit is used as the testing framework and test runner.

In Eclipse, for running the tests do the following:

1. Select the project GoogleMapsPlatformCoreAPIsLib from the package explorer.
2. Select `Run -> Run as -> JUnit Test` or use `Alt + Shift + X` followed by `T` to run the Tests.

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | `Environment` | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| customQueryAuthenticationCredentials | [`CustomQueryAuthenticationCredentials`](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/auth/custom-query-parameter.md) | The Credentials Setter for Custom Query Parameter |

The API client can be initialized as follows:

```java
import com.googleapis.addressvalidation.Environment;
import com.googleapis.addressvalidation.GoogleMapsPlatformCoreAPIsClient;
import com.googleapis.addressvalidation.authentication.CustomQueryAuthenticationModel;
import com.googleapis.addressvalidation.exceptions.ApiException;
import java.io.IOException;

public class Program {
    public static void main(String[] args) {
        GoogleMapsPlatformCoreAPIsClient client = new GoogleMapsPlatformCoreAPIsClient.Builder()
            .httpClientConfig(configBuilder -> configBuilder
                    .timeout(0))
            .customQueryAuthenticationCredentials(new CustomQueryAuthenticationModel.Builder(
                    "key"
                )
                .build())
            .environment(Environment.PRODUCTION)
            .build();

    }
}
```

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| production | **Default** |
| environment2 | - |
| environment3 | - |
| environment4 | - |
| environment5 | - |
| environment6 | - |
| environment7 | - |
| environment8 | - |
| environment9 | - |
| environment10 | - |
| environment11 | - |
| environment12 | - |

## Authorization

This API uses the following authentication schemes.

* [`apiKey (Custom Query Parameter)`](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/auth/custom-query-parameter.md)

## List of APIs

* [Address Validation API](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/controllers/address-validation-api.md)
* [Aerial View API](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/controllers/aerial-view-api.md)
* [Directions API Legacy](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/controllers/directions-api-legacy.md)
* [Distance Matrix API Legacy](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/controllers/distance-matrix-api-legacy.md)
* [Elevation API](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/controllers/elevation-api.md)
* [Geocoding API](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/controllers/geocoding-api.md)
* [Geolocation API](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/controllers/geolocation-api.md)
* [Places API Legacy](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/controllers/places-api-legacy.md)
* [Places API](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/controllers/places-api.md)
* [Roads API](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/controllers/roads-api.md)
* [Routes API](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/controllers/routes-api.md)
* [Street View API](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/controllers/street-view-api.md)
* [Time Zone API](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/controllers/time-zone-api.md)
* [Solar API](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/controllers/solar-api.md)
* [Pollen API](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/controllers/pollen-api.md)
* [Air Quality API](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/controllers/air-quality-api.md)
* [Weather API](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/controllers/weather-api.md)
* [Autocomplete](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/controllers/autocomplete.md)

## SDK Infrastructure

### Configuration

* [Configuration Interface](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/configuration-interface.md)
* [HttpClientConfiguration](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/http-client-configuration.md)
* [HttpClientConfiguration.Builder](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/http-client-configuration-builder.md)
* [HttpProxyConfiguration](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/http-proxy-configuration.md)
* [HttpProxyConfiguration.Builder](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/http-proxy-configuration-builder.md)

### HTTP

* [Headers](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/headers.md)
* [HttpCallback Interface](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/http-callback-interface.md)
* [HttpContext](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/http-context.md)
* [HttpBodyRequest](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/http-body-request.md)
* [HttpRequest](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/http-request.md)
* [HttpResponse](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/api-exception.md)
* [ApiHelper](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/api-helper.md)
* [FileWrapper](https://www.github.com/MuHamza30/googlemaps-docs-java-sdk/tree/1.0.0/doc/file-wrapper.md)

