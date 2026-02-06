
# Custom Query Parameter



Documentation for accessing and setting credentials for ApiKeyAuth.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| key | `string` | - | `Key` | `Key` |



**Note:** Auth credentials can be set using `CustomQueryAuthenticationCredentials` in the client builder and accessed through `CustomQueryAuthenticationCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```csharp
using GoogleMapsPlatform.Standard;
using GoogleMapsPlatform.Standard.Authentication;

namespace ConsoleApp;

GoogleMapsPlatformClient client = new GoogleMapsPlatformClient.Builder()
    .CustomQueryAuthenticationCredentials(
        new CustomQueryAuthenticationModel.Builder(
            "key"
        )
        .Build())
    .Build();
```


