---
title: "Custom Requirements"
bookCollapseSection: true
---
**Custom Requirements** implement `IAuthorizationRequirement` for complex authorization logic.

```csharp
public sealed record MinimumAgeRequirement(int MinimumAge)
    : IAuthorizationRequirement;

public sealed class MinimumAgeHandler
    : AuthorizationHandler<MinimumAgeRequirement>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        MinimumAgeRequirement requirement)
    {
        var birthDate = context.User.FindFirstValue("birth_date");
        if (birthDate is not null &&
            DateTime.Parse(birthDate).AddYears(requirement.MinimumAge) <= DateTime.Today)
        {
            context.Succeed(requirement);
        }
        return Task.CompletedTask;
    }
}
```
