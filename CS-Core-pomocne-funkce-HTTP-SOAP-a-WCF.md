# HTTP, SOAP a WCF

[Čeština](CS-Core-pomocne-funkce-HTTP-SOAP-a-WCF) · [English](EN-HTTP-SOAP-and-WCF) · [Home](Home)

## REST helper

`KocStack.Web.RestWebRequest` je synchronní historická obálka. `GetAsJson<T>`, `PostAsJson<TResponse,TRequest>` a `DoRequest` provedou komunikaci; `DoHttpRequestDirect_OnRequestPrepared` je místo pro úpravu připraveného requestu.

```csharp
// Volá skutečnou síť; použijte URL vlastního testovacího endpointu.
// var result = KocStack.Web.RestWebRequest.GetAsJson<TransferItem>(url);
```

Před použitím zkontrolujte timeout, autentizaci, velikost odpovědi, zacházení s HTTP chybou a logování. Komentovaný příklad nevolá veřejný testovací server. V nové asynchronní aplikaci může být vhodnější hostitelský HttpClient se zavedenými policy; není nutné obal použít jen proto, že existuje.

`HttpClientExtensions`, `WebRequestExtensions`, `WebTools` a `MimeTypeMap` poskytují pomocné funkce hlaviček, IP, obsahu a MIME. Přijímání klientské IP z proxy vyžaduje důvěryhodnou síťovou konfiguraci; libovolná hlavička od klienta není důkaz identity.

## SOAP

`KocStack.Web.Services.SoapMessage`, `SoapFault` a `SoapClientTraceExtension` obsluhují historické zprávy a trasování. Používejte je s konkrétním SOAP kontraktem projektu, správným namespace, verzí protokolu, action a certifikáty. Neukládejte celé tělo komunikace do běžného provozního logu bez pravidel pro citlivé údaje.

## WCF

`KocStack.ServiceModel.SimpleWCFSettings` je historická hostitelská pomoc. Dostupnost WCF tříd a trace extension je podmíněná platformou. U .NET Framework aplikace ověřte odpovídající reference a binding konfiguraci; nepřebírejte tento helper jako moderní univerzální serverový WCF runtime.

U těchto rodin je ověřena existence a implementace API, nikoli interoperabilita s libovolnou vzdálenou službou. Pro konkrétní integraci patří do projektové dokumentace request/response kontrakty, anonymizovaný vzorek, timeouty a přehled chyb.
