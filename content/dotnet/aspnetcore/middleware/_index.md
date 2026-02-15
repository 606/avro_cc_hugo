---
title: "Middleware"
bookCollapseSection: true
weight: 1
---
**Middleware** is software assembled into an app pipeline to handle requests and responses.

## Request Pipeline

```csharp
var app = builder.Build();

app.UseExceptionHandler();
app.UseHttpsRedirection();
app.UseAuthentication();
app.UseAuthorization();
app.UseRateLimiter();

app.MapControllers();
app.Run();
```
