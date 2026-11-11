# HTTP, SOAP and WCF

[Čeština](CS-Core-pomocne-funkce-HTTP-SOAP-a-WCF) · [English](EN-HTTP-SOAP-and-WCF) · [Home](Home)

RestWebRequest is a historical synchronous helper in KocStack.Web. GetAsJson<T>, PostAsJson<TResponse,TRequest> and DoRequest perform communication. DoHttpRequestDirect_OnRequestPrepared is a customization hook.

```csharp
// Performs a real network request; use your own test endpoint URL.
// var result = KocStack.Web.RestWebRequest.GetAsJson<TransferItem>(url);
```

Review timeouts, credentials, response size, HTTP error handling and logging before use. A modern asynchronous host can instead use its established HttpClient configuration. HttpClientExtensions, WebRequestExtensions, WebTools and MimeTypeMap cover headers, IP and content utilities. A client-supplied forwarding header is not proof of identity; configure trusted proxies.

SoapMessage, SoapFault and SoapClientTraceExtension support specific historical SOAP contracts. Match namespaces, protocol version, action and certificates. Request/response tracing needs sensitive-data handling.

SimpleWCFSettings is a historical hosting helper with target-dependent availability. Verify binding and references for .NET Framework rather than treating it as a universal modern server runtime. The guide inspected these API families, not interoperability with every remote service. Maintain actual contracts, anonymized samples, timeout and error policies in the application integration documentation.
