# Serialization and compression

[Čeština](CS-Core-pomocne-funkce-Serializace-a-komprese) · [English](EN-Serialization-and-compression) · [Home](Home)

KocStack.Runtime.Serialization wraps DataContract JSON/XML and XmlSerializer. These are distinct from System.Text.Json/Newtonsoft and their attributes.

```csharp
public class TransferItem
{
    public int ID { get; set; }
    public string Name { get; set; } = "";
}
// Inside a method:
// string json = KocStack.Runtime.Serialization.DataContractJsonSerializer
//     .Serialize(new TransferItem { ID = 1, Name = "Ukázka" });
// var item = KocStack.Runtime.Serialization.DataContractJsonSerializer
//     .Deserialize<TransferItem>(json);
```

SerializeT<T> selects an explicit DataContract JSON type. DataContractSerializer has Serialize<T>, SerializeByType and Deserialize<T>; XmlSerializer has Serialize<T>, SerializeObj and Deserialize<T>. Choose based on the required contract and test roots, namespaces, ordering, missing values and inheritance.

Historical generic serializers are not automatically Sensitive-protected. Use a protected output path or an explicit safe DTO for sensitive models.

## Compressed text

```csharp
using KocStack.Compression;
string stored = GZipCompress.CompressStringUTF8ToGZString("Dlouhý český text");
string plain = GZipCompress.DecompressStringUTF8GZ(stored);
```

The format is GZ: followed by Base64 of compressed UTF-8. The decompression helper preserves input with no prefix. CompressStringUTF8ToGZStringNoDuplicate avoids wrapping the same format twice. Corrupt Base64/GZip can throw; the prefix is not a trust guarantee.

Binary helpers and the historical KocStack.IO.Compression.GZCompress are separate APIs. Compression does not hide secrets: redact audit data before compressing it.
