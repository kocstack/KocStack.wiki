# Embedded resources and paths

[Čeština](CS-Core-pomocne-funkce-Resources-a-cesty) · [English](EN-Embedded-resources-and-paths) · [Home](Home)

Embed templates to distribute them with the assembly rather than relying on manual file copies.

```xml
<ItemGroup>
  <EmbeddedResource Include="Templates\message.xml" />
</ItemGroup>
```

```csharp
string template = KocStack.Core.Reflection.AssemblyTools.GetResourceString(
    typeof(TransferItem).Assembly, "message.xml", true);
```

Select a type from the assembly actually containing the resource. byEndFileName=true finds a suffix, so avoid ambiguous suffixes. Use a complete manifest name for precise lookup. GetFromResource returns bytes; GetResourceStringSafe has different failure behavior.

## Development-time file loading

```xml
<configuration>
  <appSettings>
    <add key="KocStack.EnableResourceDevelpment" value="true" />
    <add key="KocStack.ResourceDevelopmnetTopFolder" value="$DemoAplikace.sln" />
  </appSettings>
</configuration>
```

The first setting enables reading source files; the second selects the top directory, with the $ form searching for a solution file. Preserve the exact historical spellings **Develpment** and **Developmnet**. Disable this mode in production so behavior does not depend on mutable files outside the deployed assembly.

KSEnvironment.FindRootDirectory/FindRootFileName search ancestors, not every disk. GetCurrentMachineName and GetKocstackEnvironment help identify the environment, but one machine can host multiple instances and therefore require a separate instance ID.
