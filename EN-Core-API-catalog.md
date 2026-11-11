# Core API catalog

[Čeština](CS-Reference-Core) · [English](EN-Core-API-catalog) · [Home](Home)

Public declarations in shared sources. Availability depends on target, compilation symbols and project imports; this is not a guarantee that every type exists in every package.

## AppServer

| File | Namespace | Public types |
|---|---|---|
| `ApplicationRole.cs` | `KocStack.AppServer` | `ApplicationRole` |
| `IServiceRunner.cs` | `KocStack.AppServer` | `IServiceRunner` |
| `ServiceBase.cs` | `KocStack.AppServer` | `ServiceBase` |
| `ServiceHelper.cs` | `KocStack.AppServer` | `ServiceHelper` |
| `ServiceList.cs` | `KocStack.AppServer` | `ServiceList` |
| `ServiceRunner.cs` | `KocStack.AppServer` | `ServiceRunner` |

## Collections

| File | Namespace | Public types |
|---|---|---|
| `KeyValueString.cs` | `KocStack.Core.Collections` | `KeyValueString` |
| `ListExtensions.cs` | `KocStack.Collections` | `ListExtensions` |
| `MultiPropertyComparer.cs` | `KocStack.Core.Collections` | `IMultiPropertyMapper`, `MultiPropertyComparer<T> : IComparer<T>` |

## Collections/Specialized

| File | Namespace | Public types |
|---|---|---|
| `SynchronizedDictionary.cs` | `KocStack.Collections.Specialized` | `SynchronizedDictionary<K, T>` |
| `SynchronizedQueue.cs` | `KocStack.Collections.Specialized` | `SynchronizedQueue<T>` |

## Compatability

| File | Namespace | Public types |
|---|---|---|
| `ConnectionStringSettings.cs` | `System.Configuration` | `ConnectionStringSettings` |

## Compression

| File | Namespace | Public types |
|---|---|---|
| `GZipCompress.cs` | `KocStack.Compression` | `GZipCompress` |

## Configuration

| File | Namespace | Public types |
|---|---|---|
| `ConfigurationManager.cs` | `KocStack.Configuration` | `ConfigurationManager` |
| `ConfigurationValues.cs` | `KocStack.Configuration` | `ConfigurationValues<T>`, `ConfigurationValue<T>`, `SourceInfo`, `AppSettings`, `ConnectionStrings`, `NamedList`, `NamedLists` |
| `ConnectionStringParser.cs` | `KocStack.Core.Configuration` | `ConnectionStringParser` |
| `GlobalConfigBase.cs` | `KocStack.Configuration` | `GlobalConfigBase`, `AppConfigUsingEnum`, `SplitModeEnum`, `GlobalConfigExt<T>` |
| `GlobalConfigItem.cs` | `KocStack.Configuration` | `GlobalConfigItem` |
| `IGlobalConfig.cs` | `KocStack.Configuration` | `IGlobalConfig` |

## KocStack

| File | Namespace | Public types |
|---|---|---|
| `ConversionHelper.cs` | `KocStack` | `ConversionHelper` |
| `KSEnvironment.cs` | `KocStack.Core` | `KSEnvironment` |

## Data

| File | Namespace | Public types |
|---|---|---|
| `ClusterDB.cs` | `KocStack.Data` | `ClusterDBT<T>`, `ClusterDB`, `CusterDBExtensions` |
| `ClusterDBConfig.cs` | `KocStack.Data` | `ClusterDBConfigT<CT>`, `ClusterDBConfig` |
| `DataHelper.cs` | `KocStack.Core.Data` | `DataHelper` |
| `DataTableExtensions.cs` | `KocStack.Data` | `DataTableExtensions` |
| `DbCommandWrapper.cs` | `KocStack.Data` | `DbCommandWrapper`, `ProviderSyntaxType` |
| `DbCommandWrapperC.cs` | `KocStack.Data` | `DbCommandWrapperC` |
| `DbProviderFactories.cs` | `KocStack.Data` | `DbProviderFactories` |
| `DbSqlGen.cs` | `KocStack.Data.SqlClient` | `DbSqlGen` |
| `DefaultDb.cs` | `KocStack.Data` | `IDefaultDb`, `IDefaultDB`, `IDefaltDBInfo`, `IDefaultDBSource`, `DefaultDb`, `CustomDB<T>`, `IDataTable`, `DataTableSource` |
| `DefaultDbSqlMethods.cs` | `KocStack.Data` | `DefaultDbSqlMethods` |
| `EFDataExtensions.cs` | `KocStack.Core.Data` | `EFDataExtensions` |
| `IDbCommandExtender.cs` | `KocStack.Data` | `IDbCommandExtender` |
| `LocalTimeUtils.cs` | `KocStack.Data` | `LocalTimeUtils` |
| `SqlCommandWrapper.cs` | `KocStack.Data` | `SqlCommandWrapper` |

## Diagnostics

| File | Namespace | Public types |
|---|---|---|
| `AppInfoUtils.cs` | `KocStack.Diagnostics` | `AppInfoUtils` |
| `CpuUsage.cs` | `KocStack.Diagnostics` | `CpuUsage` |
| `DeviceInfoUtils.cs` | `KocStack.Diagnostics` | `DeviceInfoUtils` |
| `ExceptionHelper.cs` | `KocStack.Diagnostics` | `ExceptionHelper` |
| `TimeMeasuring.cs` | `KocStack.Diagnostics` | `TimeMeasuring` |

## Diagnostics/IsAlive

| File | Namespace | Public types |
|---|---|---|
| `IsAliveBase.cs` | `KocStack.Diagnostics.IsAlive` | `IsAliveBase` |
| `IsAliveCommon.cs` | `KocStack.Diagnostics.IsAlive` | `IsAliveCommon` |
| `IsAliveConfig.cs` | `KocStack.Diagnostics.IsAlive` | `IsAliveConfig`, `GCConfig` |
| `IsAliveHelper.cs` | `KocStack.Diagnostics.IsAlive` | `IsAliveHelper` |

## Extensions

| File | Namespace | Public types |
|---|---|---|
| `DirectoryInfoExtensions.cs` | `KocStack.Extensions` | `DirectoryInfoExtensions` |
| `EnumerableExtensions.cs` | `KocStack.Extensions` | `EnumerableExtensions` |
| `EnumExtensions.cs` | `KocStack.Extensions` | `EnumExtensions`, `EnumExtensions`, `EnumInfo`, `EnumInfoNameComparer` |
| `MemoryStreamExtensions.cs` | `KocStack.Extensions` | `MemoryStreamExtensions` |
| `NameValueCollectionExtensions.cs` | `KocStack.Extensions` | `NameValueCollectionExtensions` |
| `StreamExtensions.cs` | `KocStack.Extensions` | `StreamExtensions` |
| `StringExtensions.cs` | `KocStack.Extensions` | `StringExtensions` |
| `StringValueAttribute.cs` | `KocStack` | `StringValueAttribute` |

## Helpers

| File | Namespace | Public types |
|---|---|---|
| `CmdHelper.cs` | `KocStack.Core.Helpers` | `CmdHelper`, `CmdHelperMenuItem` |
| `CompareHelpers.cs` | `KocStack.Helpers` | `CompareHelpers` |
| `EnumHelper.cs` | `KocStack.Helpers` | `EnumHelper` |
| `HintData.cs` | `KocStack.Helpers` | `IHintData`, `HintData`, `HelpOptionsEnum`, `HintTemplateEnum`, `HintStyleEnum` |
| `RegexHelper.cs` | `KocStack.Helpers` | `RegexHelper` |
| `ResultStatus.cs` | `KocStack.Core.Helpers` | `ResultStatus`, `StatusE`, `ResultStatusT<T>`, `ResultStatusException` |

## Infrastructure/Exceptions

| File | Namespace | Public types |
|---|---|---|
| `OpnResultException.cs` | `KocStack.Core.Infrastructure.Exceptions` | `OpnResultException` |

## Infrastructure

| File | Namespace | Public types |
|---|---|---|
| `ILang.cs` | `KocStack.Core.Infrastructure` | `ILang` |

## Infrastructure/Types

| File | Namespace | Public types |
|---|---|---|
| `_OpnResBase.cs` | `KocStack.Infrastructure.Types` | `_OpnResBase` |
| `OpnResult.cs` | `KocStack.Infrastructure.Types` | `OpnResult` |

## IO/Compression

| File | Namespace | Public types |
|---|---|---|
| `GZCompress.cs` | `KocStack.IO.Compression` | `GZCompress` |

## Log

| File | Namespace | Public types |
|---|---|---|
| `AbstractAsyncLogger.cs` | `KocStack.Log` | `AbstractAsyncLogger`, `TraceAsyncLogger` |
| `ConsoleLogger.cs` | `KocStack.Log` | `ConsoleLogger` |
| `DBAsyncLogger.cs` | `KocStack.Log` | `DBAsyncLogger` |
| `DefaultDbAsyncLogger.cs` | `KocStack.Log` | `DefaultDbAsyncLogger` |
| `DefaultFileLogger.cs` | `KocStack.Log` | `DefaultFileLogger` |
| `DefaultLogger.cs` | `KocStack.Log` | `ILogWriter`, `DefaultLogger` |
| `Logger.cs` | `KocStack.Log` | `Logger`, `RepeatLogInfo` |
| `LogMessage.cs` | `KocStack.Log` | `LogMessage` |
| `MemoryQueueLogger.cs` | `KocStack.Log` | `MemoryQueueLogger` |
| `MultiLogWriterSync.cs` | `KocStack.Log` | `MultiLogWriterSync` |
| `RollingFileLogger.cs` | `KocStack.Log` | `RollingFileLogger`, `RollingMode` |

## Reflection

| File | Namespace | Public types |
|---|---|---|
| `AssemblyTools.cs` | `KocStack.Core.Reflection` | `AssemblyTools` |
| `ReflectionTypeCache.cs` | `KocStack.Reflection` | `ReflectionTypeCache`, `PropertyDictionary` |
| `SensitiveAttribute.cs` | `KocStack.Reflection` | `SensitiveAttribute` |
| `SensitiveData.cs` | `KocStack.Reflection` | `SensitiveData` |
| `Tools.cs` | `KocStack.Reflection` | `Tools` |

## Runtime/Serialization

| File | Namespace | Public types |
|---|---|---|
| `DataContractJsonSerializer.cs` | `KocStack.Runtime.Serialization` | `DataContractJsonSerializer` |
| `DataContractSerializer.cs` | `KocStack.Runtime.Serialization` | `DataContractSerializer` |
| `Extensions.cs` | `KocStack.Runtime.Serialization` | `Extensions` |
| `SensitiveJson.cs` | `KocStack.Runtime.Serialization` | `SensitiveContractResolver`, `SensitiveJson` |
| `SerializationHelper.cs` | `KocStack.Runtime.Serialization` | `SerializationHelper` |
| `XmlSerializer.cs` | `KocStack.Runtime.Serialization` | `XmlSerializer` |

## Security

| File | Namespace | Public types |
|---|---|---|
| `CertificateHelper.cs` | `KocStack.Security` | `CertificateHelper` |
| `HashHelper.cs` | `KocStack.Security` | `HashHelper` |
| `SecurityHelper.cs` | `KocStack.Security` | `SecurityHelper` |

## Security/Cryptography

| File | Namespace | Public types |
|---|---|---|
| `AesEnvelope.cs` | `KocStack.Security.Cryptography` | `AesEnvelope` |
| `AESHelper.cs` | `KocStack.Security.Cryptography` | `AESHelper` |
| `AESParams.cs` | `KocStack.Security.Cryptography` | `AESParams` |
| `RSAHelper.cs` | `KocStack.Security.Cryptography` | `RSAHelper` |

## Security/Cryptography/Xml

| File | Namespace | Public types |
|---|---|---|
| `SignedXmlSaml.cs` | `KocStack.Security.Cryptography.Xml` | `SignedXmlSaml` |

## ServiceModel

| File | Namespace | Public types |
|---|---|---|
| `SimpleWCFSettings.cs` | `KocStack.ServiceModel` | `SimpleWCFSettings` |

## System/ComponentModel/DataAnnotations

| File | Namespace | Public types |
|---|---|---|
| `OutputFormatAttribute.cs` | `KocStack.ComponentModel.DataAnnotations` | `OutputFormatAttribute`, `ParagraphE` |
| `RequiredAttribute.cs` | `KocStack.ComponentModel.DataAnnotations` | `RequiredAttribute` |

## Threading

| File | Namespace | Public types |
|---|---|---|
| `EQuedCalling.cs` | `KocStack.Threading` | `EQuedCalling` |
| `NamedThreadPool.cs` | `KocStack.Threading` | `NamedThreadPool` |
| `PoolPriority.cs` | `KocStack.Threading` | `PoolPriority`, `ThrowPriority` |
| `PrioritySelector.cs` | `KocStack.Threading` | `PrioritySelector` |
| `RegisteredThread.cs` | `KocStack.Threading` | `RegisteredThread` |
| `RegisteredThreadPool.cs` | `KocStack.Threading` | `RegisteredThreadPool` |

## Web/Caching

| File | Namespace | Public types |
|---|---|---|
| `Cache.cs` | `KocStack.Web.Caching` | `Cache` |
| `CacheDataContainer.cs` | `KocStack.Web.Caching` | `CacheDataContainer` |

## Web

| File | Namespace | Public types |
|---|---|---|
| `HttpClientExtensions.cs` | `KocStack.Core.Web` | `HttpClientExtensions` |
| `HttpContext.cs` | `KocStack.Core.Web` | `HttpContext` |
| `MediaTypeMap.cs` | `KocStack.Core.Web.MimeTypes` | `MimeTypeMap` |
| `RestWebRequest.cs` | `KocStack.Web` | `RestWebRequest`, `RestWebRequestException` |
| `WebRequestExtensions.cs` | `KocStack.Core.Web` | `WebRequestExtensions` |
| `WebTools.cs` | `KocStack.Web` | `WebTools` |

## Web/Services

| File | Namespace | Public types |
|---|---|---|
| `ITraceWebServiceClient.cs` | `KocStack.Web.Services` | `ITraceWebServiceClient` |
| `SoapClientTraceExtension.cs` | `KocStack.Web.Services` | `SoapClientTraceExtension`, `SoapClientTraceExtensionAttribute` |
| `SoapFault.cs` | `KocStack.Core.Web.Services` | `SoapFault` |
| `SoapMessage.cs` | `KocStack.Core.Web.Services` | `SoapMessage`, `OutElementType` |

## Xml

| File | Namespace | Public types |
|---|---|---|
| `TextXmlHelper.cs` | `KocStack.Xml` | `TextXmlHelper` |
| `XmlDocumentHelper.cs` | `KocStack.Xml` | `XmlDocumentHelper` |
| `XmlNormalization.cs` | `KocStack.Xml` | `XmlNormalization` |
| `XmlTextReaderExtensions.cs` | `KocStack.Xml` | `XmlTextReaderExtensions` |
| `XsdRestrictions.cs` | `KocStack.Xml` | `XsdRestriction`, `XsdRestrictions` |
| `XsdUtils.cs` | `KocStack.Xml` | `XsdUtils` |
| `XsdValidator.cs` | `KocStack.Xml` | `XsdValidator`, `ValidationResult` |
