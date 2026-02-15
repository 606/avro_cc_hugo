---
title: ".NET 10 Features"
aliases: [".NET 10 Features"]
description: "Overview of new features in .NET 10"
date: 2026-02-15
lastmod: 2026-02-15
bookToC: true
draft: false
showDraftBanner: true
obsolete: false
---
**.NET 10** is the next major release of the .NET platform, expected in November 2026.

## Runtime Improvements

### Zero-cost Async

The runtime now supports zero-overhead async state machines for simple `await` patterns:

```csharp
public sealed class ProductService(AppDbContext db)
{
    public async Task<Result<ProductDto>> GetByIdAsync(
        Guid id, CancellationToken ct)
    {
        var product = await db.Products
            .AsNoTracking()
            .Where(p => p.Id == id)
            .Select(p => new ProductDto
            {
                Id = p.Id,
                Name = p.Name,
                Price = p.Price,
                Category = p.Category.Name
            })
            .FirstOrDefaultAsync(ct);

        return product is null
            ? Result<ProductDto>.Failure("Product not found")
            : Result<ProductDto>.Success(product);
    }
}
```

### Native AOT Improvements

Full support for `System.Text.Json` source generators with trimming:

```csharp
[JsonSerializable(typeof(IReadOnlyList<ProductDto>))]
[JsonSerializable(typeof(CreateProductRequest))]
[JsonSerializable(typeof(Result<ProductDto>))]
internal sealed partial class AppJsonContext : JsonSerializerContext;
```

## Minimal API Enhancements

### Typed Results

```csharp
app.MapGet("/api/products/{id:guid}", async (
    Guid id,
    ISender sender,
    CancellationToken ct) =>
{
    var result = await sender.Send(new GetProductQuery(id), ct);

    return result.IsSuccess
        ? TypedResults.Ok(result.Value)
        : TypedResults.NotFound(result.Error);
})
.WithName("GetProduct")
.Produces<ProductDto>()
.ProducesProblem(StatusCodes.Status404NotFound);
```

### OpenAPI Built-in

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddOpenApi(options =>
{
    options.AddDocumentTransformer((document, context, ct) =>
    {
        document.Info = new OpenApiInfo
        {
            Title = "Products API",
            Version = "v1",
            Description = "Product catalog service"
        };
        return Task.CompletedTask;
    });
});
```

## EF Core 10

### Bulk Operations

```csharp
// Bulk update without loading entities
await db.Products
    .Where(p => p.Category == "Discontinued")
    .ExecuteUpdateAsync(s => s
        .SetProperty(p => p.IsActive, false)
        .SetProperty(p => p.Lastmod, TimeProvider.System.GetUtcNow()),
    ct);

// Bulk delete
await db.Products
    .Where(p => p.IsActive == false && p.Lastmod < cutoffDate)
    .ExecuteDeleteAsync(ct);
```

### JSON Column Mapping

```csharp
public sealed class ProductConfiguration : IEntityTypeConfiguration<Product>
{
    public void Configure(EntityTypeBuilder<Product> builder)
    {
        builder.ToTable("products");

        builder.HasKey(p => p.Id);

        builder.Property(p => p.Name)
            .HasMaxLength(200)
            .IsRequired();

        builder.Property(p => p.Price)
            .HasPrecision(18, 2);

        // JSON column for flexible metadata
        builder.OwnsOne(p => p.Metadata, nav =>
        {
            nav.ToJson();
        });

        builder.HasIndex(p => p.Name);
    }
}
```

## Key Concepts

- Zero-cost async state machines
- Improved Native AOT trimming
- Built-in OpenAPI support
- EF Core bulk operations
- JSON column mapping

## See Also

- [.NET 9 Features](/net_9_features/)
- [.NET Aspire](/net_aspire/)
