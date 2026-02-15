---
title: "Claims Transforms"
bookCollapseSection: true
---
**Claims Transforms** modify the claims principal after authentication, adding or mapping claims.

```csharp
public sealed class RoleClaimsTransformation : IClaimsTransformation
{
    public Task<ClaimsPrincipal> TransformAsync(ClaimsPrincipal principal)
    {
        var identity = (ClaimsIdentity)principal.Identity!;
        // Map external roles to internal permissions
        if (identity.HasClaim("role", "admin"))
        {
            identity.AddClaim(new Claim("permission", "edit"));
            identity.AddClaim(new Claim("permission", "delete"));
        }
        return Task.FromResult(principal);
    }
}
```
