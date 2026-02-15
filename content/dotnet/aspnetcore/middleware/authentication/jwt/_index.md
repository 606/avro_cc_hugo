---
title: "JWT Bearer"
weight: 1
---
**JWT Bearer** authentication validates JSON Web Tokens in the `Authorization` header.

## Token Validation

```csharp
public sealed class JwtTokenService(IOptions<JwtSettings> settings, TimeProvider time)
{
    public string GenerateToken(User user)
    {
        var claims = new Claim[]
        {
            new(JwtRegisteredClaimNames.Sub, user.Id.ToString()),
            new(JwtRegisteredClaimNames.Email, user.Email),
            new("role", user.Role.ToString())
        };

        var key = new SymmetricSecurityKey(
            Encoding.UTF8.GetBytes(settings.Value.Secret));

        var token = new JwtSecurityToken(
            issuer: settings.Value.Issuer,
            audience: settings.Value.Audience,
            claims: claims,
            expires: time.GetUtcNow().AddMinutes(settings.Value.ExpiryMinutes).UtcDateTime,
            signingCredentials: new SigningCredentials(key, SecurityAlgorithms.HmacSha256));

        return new JwtSecurityTokenHandler().WriteToken(token);
    }
}
```
