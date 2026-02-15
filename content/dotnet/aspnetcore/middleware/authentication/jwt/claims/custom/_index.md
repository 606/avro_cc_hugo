---
title: "Custom Claims"
bookCollapseSection: true
---
**Custom Claims** extend the default JWT claims with application-specific data.

```csharp
public static class CustomClaims
{
    public const string TenantId = "tenant_id";
    public const string Permission = "permission";
}
```
