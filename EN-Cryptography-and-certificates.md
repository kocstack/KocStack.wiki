# Cryptography and certificates

[Čeština](CS-Core-pomocne-funkce-Kryptografie-a-certifikaty) · [English](EN-Cryptography-and-certificates) · [Home](Home)

Use helpers for a specified compatible format rather than assuming they supply an application security design.

```csharp
string hash = KocStack.Security.HashHelper.GetSHA256("Data pro kontrolní součet");
byte[] random = System.Security.Cryptography.RandomNumberGenerator.GetBytes(32);
```

A fast SHA256/MD5 hash is not encryption or a password storage design. NormalizeAndComputeHash applies text normalization, which must match the contract. The inspected SecurityHelper.GetRandomBytes uses System.Random despite a stronger comment; use RandomNumberGenerator for security-sensitive randomness.

| API family | Scope |
|---|---|
| CertificateHelper | X509/PFX/file/Base64 loading with different key-storage flags |
| AESHelper | historical symmetric format and config substitution |
| AESParams | explicit key/IV and transformations |
| AesEnvelope | RSA/AES envelope whose format both sides must understand |
| RSAHelper | signing/verification and RSA parameters; inspect the actual algorithm |
| SignedXmlSaml | specific XML signature helper, not a complete SAML identity validator |

Supply PFX secrets and key access through host configuration. Verify the service/IIS identity's permissions; interactive development behavior is not proof of deployed key access.

AESHelper.CreateSimple has historical derivation/format assumptions. New secure storage needs an approved authenticated encryption and key-management design. The helper does not supply rotation or a key store. XML signature validity alone does not establish trusted issuer, intended recipient, lifetime, replay protection or the correct signed element. Algorithm changes require compatibility and migration planning for existing stored data and peers.
