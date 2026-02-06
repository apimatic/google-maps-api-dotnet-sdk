
# Getting Started with Google Maps Platform

## Introduction

API Specification for Google Maps Platform

## Install the Package

If you are building with .NET CLI tools then you can also use the following command:

```bash
dotnet add package GoogleMapsApiSDK --version 1.0.0
```

You can also view the package at:
https://www.nuget.org/packages/GoogleMapsApiSDK/1.0.0

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Environment | [`Environment`](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/README.md#environments) | The API environment. <br> **Default: `Environment.Production`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(30)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| LogBuilder | [`LogBuilder`](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/log-builder.md) | Represents the logging configuration builder for API calls |
| CustomQueryAuthenticationCredentials | [`CustomQueryAuthenticationCredentials`](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/auth/custom-query-parameter.md) | The Credentials Setter for Custom Query Parameter |

The API client can be initialized as follows:

### Code-Based Initialization

```csharp
using GoogleMapsPlatform.Standard;
using GoogleMapsPlatform.Standard.Authentication;
using Microsoft.Extensions.Logging;

namespace ConsoleApp;

GoogleMapsPlatformClient client = new GoogleMapsPlatformClient.Builder()
    .CustomQueryAuthenticationCredentials(
        new CustomQueryAuthenticationModel.Builder(
            "key"
        )
        .Build())
    .HttpClientConfig(httpClientConfig =>
        httpClientConfig.Timeout(TimeSpan.FromSeconds(100)))
    .Environment(GoogleMapsPlatform.Standard.Environment.Production)
    .LoggingConfig(config => config
        .LogLevel(LogLevel.Information)
        .RequestConfig(reqConfig => reqConfig.Body(true))
        .ResponseConfig(respConfig => respConfig.Headers(true))
    )
    .Build();
```

### Configuration-Based Initialization

```csharp
using GoogleMapsPlatform.Standard;
using Microsoft.Extensions.Configuration;

namespace ConsoleApp;

// Build the IConfiguration using .NET conventions (JSON, environment, etc.)
var configuration = new ConfigurationBuilder()
    .AddJsonFile("config.json")
    .AddEnvironmentVariables() // [optional] read environment variables
    .Build();

// Instantiate your SDK and configure it from IConfiguration
var client = GoogleMapsPlatformClient
    .FromConfiguration(configuration.GetSection("GoogleMapsPlatform"));
```

See the [Configuration-Based Initialization](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/configuration-based-initialization.md) section for details.

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| Production | **Default** |
| Environment2 | - |
| Environment3 | - |

## Authorization

This API uses the following authentication schemes.

* [`ApiKeyAuth (Custom Query Parameter)`](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/auth/custom-query-parameter.md)

## List of APIs

* [Geolocation API](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/controllers/geolocation-api.md)
* [Directions API](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/controllers/directions-api.md)
* [Elevation API](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/controllers/elevation-api.md)
* [Geocoding API](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/controllers/geocoding-api.md)
* [Time Zone API](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/controllers/time-zone-api.md)
* [Roads API](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/controllers/roads-api.md)
* [Distance Matrix API](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/controllers/distance-matrix-api.md)
* [Places API](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/controllers/places-api.md)
* [Street View API](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/controllers/street-view-api.md)

## SDK Infrastructure

### Configuration

* [Configuration-Based Initialization](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/configuration-based-initialization.md)
* [HttpClientConfiguration](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/http-client-configuration.md)
* [HttpClientConfigurationBuilder](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/http-client-configuration-builder.md)
* [LogBuilder](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/log-builder.md)
* [LogRequestBuilder](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/log-request-builder.md)
* [LogResponseBuilder](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/log-response-builder.md)
* [ProxyConfigurationBuilder](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/proxy-configuration-builder.md)

### HTTP

* [HttpCallback](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/http-callback.md)
* [HttpContext](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/http-context.md)
* [HttpRequest](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/http-request.md)
* [HttpResponse](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/api-exception.md)
* [ApiResponse](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/api-response.md)
* [ApiHelper](https://www.github.com/apimatic/google-maps-api-dotnet-sdk/tree/1.0.0/doc/api-helper.md)

