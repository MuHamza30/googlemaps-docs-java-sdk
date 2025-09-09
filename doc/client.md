
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | `Environment` | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| customQueryAuthenticationCredentials | [`CustomQueryAuthenticationCredentials`](auth/custom-query-parameter.md) | The Credentials Setter for Custom Query Parameter |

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

## Google Maps Platform – Core APIsClient Class

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

### Controllers

| Name | Description | Return Type |
|  --- | --- | --- |
| `getAddressValidationAPIController()` | Provides access to AddressValidationAPI controller. | `AddressValidationAPIController` |
| `getAerialViewAPIController()` | Provides access to AerialViewAPI controller. | `AerialViewAPIController` |
| `getDirectionsAPILegacyController()` | Provides access to DirectionsAPILegacy controller. | `DirectionsAPILegacyController` |
| `getDistanceMatrixAPILegacyController()` | Provides access to DistanceMatrixAPILegacy controller. | `DistanceMatrixAPILegacyController` |
| `getElevationAPIController()` | Provides access to ElevationAPI controller. | `ElevationAPIController` |
| `getGeocodingAPIController()` | Provides access to GeocodingAPI controller. | `GeocodingAPIController` |
| `getGeolocationAPIController()` | Provides access to GeolocationAPI controller. | `GeolocationAPIController` |
| `getAutocompleteController()` | Provides access to Autocomplete controller. | `AutocompleteController` |
| `getPlacesAPILegacyController()` | Provides access to PlacesAPILegacy controller. | `PlacesAPILegacyController` |
| `getPlacesAPIController()` | Provides access to PlacesAPI controller. | `PlacesAPIController` |
| `getRoadsAPIController()` | Provides access to RoadsAPI controller. | `RoadsAPIController` |
| `getRoutesAPIController()` | Provides access to RoutesAPI controller. | `RoutesAPIController` |
| `getStreetViewAPIController()` | Provides access to StreetViewAPI controller. | `StreetViewAPIController` |
| `getTimeZoneAPIController()` | Provides access to TimeZoneAPI controller. | `TimeZoneAPIController` |
| `getSolarAPIController()` | Provides access to SolarAPI controller. | `SolarAPIController` |
| `getPollenAPIController()` | Provides access to PollenAPI controller. | `PollenAPIController` |
| `getAirQualityAPIController()` | Provides access to AirQualityAPI controller. | `AirQualityAPIController` |
| `getWeatherAPIController()` | Provides access to WeatherAPI controller. | `WeatherAPIController` |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `shutdown()` | Shutdown the underlying HttpClient instance. | `void` |
| `getEnvironment()` | Current API environment. | `Environment` |
| `getHttpClient()` | The HTTP Client instance to use for making HTTP requests. | `HttpClient` |
| `getHttpClientConfig()` | Http Client Configuration instance. | [`ReadonlyHttpClientConfiguration`](../doc/http-client-configuration.md) |
| `getCustomQueryAuthenticationCredentials()` | The credentials to use with CustomQueryAuthentication. | [`CustomQueryAuthenticationCredentials`](auth/custom-query-parameter.md) |
| `getBaseUri(Server server)` | Get base URI by current environment | `String` |
| `getBaseUri()` | Get base URI by current environment | `String` |

