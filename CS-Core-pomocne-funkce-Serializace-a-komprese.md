# Serializace a komprese

[Čeština](CS-Core-pomocne-funkce-Serializace-a-komprese) · [English](EN-Serialization-and-compression) · [Home](Home)

Namespace `KocStack.Runtime.Serialization` obsahuje obálky DataContract JSON/XML a XmlSerializer. Nezaměňujte je s System.Text.Json nebo Newtonsoft ani jejich atributy.

```csharp
public class TransferItem
{
    public int ID { get; set; }
    public string Name { get; set; } = "";
}
// Uvnitř metody:
// string json = KocStack.Runtime.Serialization.DataContractJsonSerializer
//     .Serialize(new TransferItem { ID = 1, Name = "Ukázka" });
// var item = KocStack.Runtime.Serialization.DataContractJsonSerializer
//     .Deserialize<TransferItem>(json);
```

`DataContractJsonSerializer.SerializeT<T>` zachovává explicitně zvolený typ. XML `DataContractSerializer` poskytuje `Serialize<T>`, `SerializeByType` a `Deserialize<T>`. `XmlSerializer` má `Serialize<T>`, `SerializeObj` a `Deserialize<T>`. Volba se řídí XML/JSON kontraktem: ověřte root, namespace, pořadí, chybějící hodnoty a dědičnost na reálných datech.

Běžné historické serializéry nejsou automaticky výstupem chráněným atributem Sensitive. Pro citlivé modely použijte [chráněnou cestu](CS-Bezpecnost-Sensitive) nebo explicitní bezpečné DTO.

## Ukládání většího textu

```csharp
using KocStack.Compression;
string stored = GZipCompress.CompressStringUTF8ToGZString("Dlouhý český text");
string plain = GZipCompress.DecompressStringUTF8GZ(stored);
```

Výstup má prefix `GZ:` a Base64 komprimovaného UTF-8. Decompress helper vrátí nekomprimovaný vstup beze změny, pokud prefix chybí. `CompressStringUTF8ToGZStringNoDuplicate` chrání před opětovným zabalením stejného formátu. Prefix s poškozeným Base64/GZip může vyvolat chybu; nejde o validátor důvěryhodnosti dat.

Existují i binární metody a historický `KocStack.IO.Compression.GZCompress`; nepoužívejte názvy rodin zaměnitelně. Komprese neskrývá tajné hodnoty. Před kompresí auditu musí proběhnout redakce citlivých údajů.
