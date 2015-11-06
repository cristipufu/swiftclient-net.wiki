## SwiftClient.NET

Its usage is very simple and pretty straightforward. It follows the [Object Storage API Reference](http://developer.openstack.org/api-ref-objectstorage-v1.html).

* You have to implement the abstract class `SwiftClientBase` and provide a caching mechanism for the ___authentication token___ so that each swift request is not being preceded by an authentication request.

The client implements a configurable retry mechanism, so you don't have to worry about the token expiration date or temporary request failure.

It also supports multiple endpoints, if you chose to use some of your proxy nodes for backup and not load balance.

```csharp
new SwiftClient()
.WithCredentials(new SwiftCredentials
{
     Username = "system:root",
     Password = "testpass",
     Endpoints = new List<string> { "http://192.168.85.129:8080" }
})
.SetRetryCount(2)
.SetRetryPerEndpointCount(2)
```

***

* If you want to log swift failure events, just pass the client your implementation of the `ISwiftLogger` interface:

```csharp
public interface ISwiftLogger
{
    void LogAuthenticationError(Exception e, string username, string password, string endpoint);
    void LogRequestError(WebException e, HttpStatusCode statusCode, string reason, string requestUrl);
    void LogUnauthorizedError(string token, string endpoint);
}
```

***





