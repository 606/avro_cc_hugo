---
title: "Protected Endpoints"
---
**Protected Endpoints** — the deepest level (20). If you can see this in the sidebar, nesting works!

```csharp
app.MapGet("/api/admin/users", async (ISender sender, CancellationToken ct) =>
{
    var result = await sender.Send(new ListUsersQuery(), ct);
    return TypedResults.Ok(result.Value);
})
.RequireAuthorization("AdminOnly")
.WithTags("Admin");
```
