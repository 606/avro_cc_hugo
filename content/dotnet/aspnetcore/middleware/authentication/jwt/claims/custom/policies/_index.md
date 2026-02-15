---
title: "Authorization Policies"
bookCollapseSection: true
---
**Authorization Policies** define rules based on claims for controlling access.

```csharp
builder.Services.AddAuthorizationBuilder()
    .AddPolicy("AdminOnly", policy =>
        policy.RequireClaim("role", "Admin"))
    .AddPolicy("CanEdit", policy =>
        policy.RequireClaim("permission", "edit"));
```
