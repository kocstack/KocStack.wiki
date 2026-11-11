# File configuration

[Čeština](CS-Konfigurace-Souborova-konfigurace) · [English](EN-File-configuration) · [Home](Home)

**Core:** `KocStack.Configuration.ConfigurationManager` loads XML configuration from parent directories toward the application directory. A closer value normally overrides a more distant value; `lockItem="1"` can lock an item.

```xml
<configuration>
  <appSettings>
    <add key="ExternalSystem" value="url=https://example.invalid/api;timeout=30" />
    <add key="BatchSize" value="200" lockItem="1" />
  </appSettings>
</configuration>
```

```csharp
using KocStack.Configuration;
ConfigurationManager.SetConfigurationFileName("kocstack.config");
int batchSize = ConfigurationManager.AppSettingsInt("BatchSize", 100);
bool debugSql = ConfigurationManager.AppSettingsBool("DebugSQL", false);
string system = ConfigurationManager.AppSettingsString("ExternalSystem", "");
var parsed = new KocStack.Core.Configuration.ConnectionStringParser(system);
string url = parsed.GetValue("url", "https://example.invalid/api");
int timeout = parsed.GetValue("timeout", 30);
```

Note the exact namespaces: ConfigurationManager is in KocStack.Configuration, whereas ConnectionStringParser is in KocStack.Core.Configuration. Typed reads should have deliberate fallback values.

An ASP.NET Core host can call SetNetCoreConfiguration(builder.Configuration) before first use. The supported mapping is implemented by ConfigurationValues.LoadNetConfig; do not assume arbitrary JSON objects map automatically to XML sections.

`__NEAREST_CONFIG_FILE` points to an explicit external file, useful for a mounted container configuration. Its key name is configurable through nearest_config_file_key_name. SetUnitTestingDirectory isolates a test's configuration search; otherwise a test can inherit files above its output directory. File changes are not a general replacement for the live GlobalConfig refresh mechanism.

The loader also supports namedLists. AES substitution `{DECRYPT:...}` requires the host to supply decryption material; it is not a secrets management system. GetDebugInfo helps locate value sources, but inspect it before publishing because it can contain sensitive configuration. When troubleshooting, check the application directory, parents, locks, host settings and the external file separately.
