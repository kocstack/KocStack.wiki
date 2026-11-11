# Authentication and application permissions

[Čeština](CS-Bezpecnost-Autentizace-a-opravneni) · [English](EN-Authentication-and-application-permissions) · [Home](Home)

KocStack does not impose one complete login or ACL model on every application. UserInfo and UserKocPrincipal are helpers; the host supplies its identity provider, cookie/token/Windows integration and policies.

Register authentication and authorization services. Place UseAuthentication before UseAuthorization, then protect the actual controller or shared base with Authorize or a policy:

```csharp
using Microsoft.AspNetCore.Authorization;
[Authorize]
public class SecuredProductController : ProductController { }
```

This only illustrates the attribute. Do not expose both the secured subclass and an unprotected original controller. Configure the real scheme and login flow in the host.

Enforce list/detail/create/update/delete permissions and record-specific ownership, organization and workflow-state rules. A required list filter does not protect an arbitrary Item ID or Save request. Hidden/read-only fields can be submitted manually; protect owner, role, state and audit identity through explicit input mapping or controller extension points.

Cookie-authenticated writes should follow the host's antiforgery design. CORS supports the intended client origin but is not authentication. Keep secrets and personal data out of unrestricted request logs and technical errors. A Sys route prefix or exclusion from Swagger is not an access check. Development-only bypasses require explicit environment and access restrictions.
