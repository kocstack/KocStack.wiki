# Kryptografie a certifikáty

[Čeština](CS-Core-pomocne-funkce-Kryptografie-a-certifikaty) · [English](EN-Cryptography-and-certificates) · [Home](Home)

Utility používejte pro konkrétní dohodnutý formát, nikoli jako implicitní bezpečnostní návrh aplikace.

```csharp
string hash = KocStack.Security.HashHelper.GetSHA256("Data pro kontrolní součet");
byte[] random = System.Security.Cryptography.RandomNumberGenerator.GetBytes(32);
```

Hash není šifrování a obecný rychlý SHA256/MD5 hash není mechanismus ukládání hesel. `NormalizeAndComputeHash` před hashováním normalizuje text; použijte jej pouze pokud tuto normalizaci požaduje kontrakt. Historický `SecurityHelper.GetRandomBytes` používá v ověřeném zdroji `System.Random`, přestože jeho komentář hovoří o bezpečných datech. Pro klíče, tokeny a další bezpečnostní náhodu proto použijte `RandomNumberGenerator`, jako v příkladu.

## Přehled

| Rodina | Použití a podmínky |
|---|---|
| CertificateHelper | Načtení X509 z PFX/souboru/Base64; varianty se liší flags a úložištěm klíčů |
| AESHelper | Historická symetrická obálka, také substituce v configu |
| AESParams | Explicitní key/IV a transformace |
| AesEnvelope | Obálka s RSA a AES; serializovaný formát musí znát obě strany |
| RSAHelper | Sign/verify a práce s RSA parametry; zkontrolujte skutečný algoritmus |
| SignedXmlSaml | Specifická pomoc pro podepsané XML/SAML, nikoli kompletní SAML autentizace |

PFX heslo a privátní klíč dodává zabezpečená konfigurace hostitele. Na IIS/Windows službě ověřte práva identity procesu k úložišti klíčů. Varianta, která funguje při interaktivním běhu vývojáře, nemusí fungovat pod application poolem.

`AESHelper.CreateSimple(password)` má historicky odvozené parametry a formát. Pro nově navrhované bezpečné ukládání dat nejprve zvolte schválenou autentizovanou šifru a správu klíčů; tento helper sám neřeší rotaci, autenticitu celého protokolu ani úložiště klíčů.

`SignedXmlSaml.VerifyXmlText` nelze považovat za úplné ověření identity: kromě kryptografického podpisu je nutné ověřit důvěru certifikátu, zamýšleného vydavatele/příjemce, časovou platnost, replay a správný podepsaný element podle konkrétního protokolu.

Před změnou algoritmu existujícího helperu zkontrolujte kompatibilitu uložených dat a protistran. Návod neposkytuje oprávnění k hromadnému přešifrování produkčních dat.
