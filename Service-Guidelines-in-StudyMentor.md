## 1. Purpose

This document defines how services should be implemented in the `StudyMentor` API project.

StudyMentor uses:

- PostgreSQL as the database
- Entity Framework Core for database access
- Npgsql as the PostgreSQL provider
- `AppDbContext` for working with tables
- `BaseCrudService<TEntity>` for shared CRUD flow
- `IEntity` and `BaseEntity` for `Guid` identifiers

Do not use old MongoDB patterns in new services. `MongoDbService`, `IMongoCollection`, `ObjectId`, and string entity IDs are no longer used.

## 2. Service Class Structure

Service classes should usually be organized like this:

1. private readonly fields, if needed
2. constructor or primary constructor
3. protected CRUD overrides
4. validation overrides
5. public helper/query methods

Example:

```csharp
using Microsoft.EntityFrameworkCore;
using StudyMentorApi.Data;
using StudyMentorApi.Data.Models;
using StudyMentorApi.Services;

namespace StudyMentorApi.Dogs;

public class DogService(AppDbContext dbContext) : BaseCrudService<Dog>
{
    protected override IQueryable<Dog> Query()
    {
        return dbContext.Dogs.AsQueryable();
    }

    protected override async Task<Dog?> FindByIdAsync(
        Guid id,
        CancellationToken cancellationToken)
    {
        return await dbContext.Dogs
            .FirstOrDefaultAsync(d => d.Id == id, cancellationToken);
    }

    protected override async Task<Dog> AddEntityAsync(
        Dog entity,
        CancellationToken cancellationToken)
    {
        dbContext.Dogs.Add(entity);
        await dbContext.SaveChangesAsync(cancellationToken);
        return entity;
    }

    protected override async Task<Dog> SaveUpdatedEntityAsync(
        Dog entity,
        CancellationToken cancellationToken)
    {
        await dbContext.SaveChangesAsync(cancellationToken);
        return entity;
    }

    protected override async Task DeleteEntityAsync(
        Dog entity,
        CancellationToken cancellationToken)
    {
        dbContext.Dogs.Remove(entity);
        await dbContext.SaveChangesAsync(cancellationToken);
    }

    protected override void UpdateEntityValues(
        Dog existingEntity,
        Dog updatedEntity)
    {
        existingEntity.Name = updatedEntity.Name;
        existingEntity.Breed = updatedEntity.Breed;
        existingEntity.Age = updatedEntity.Age;
    }
}
```

## 3. Access Modifiers

- Use `private` for internal fields and implementation details.
- Use `protected` for methods required by `BaseCrudService<TEntity>`.
- Use `public` only for methods that endpoints or other services need.

Do not make everything public.

## 4. PostgreSQL Access Rule

Services access PostgreSQL through `AppDbContext`.

```csharp
public class MajorService(AppDbContext dbContext) : BaseCrudService<Major>
{
}
```

Rules:

- Use the correct `DbSet`, for example `dbContext.Majors`.
- Do not use MongoDB types or collection logic.
- Do not access the database directly from endpoints.
- Do not duplicate base CRUD logic in public methods.
- Always call `SaveChangesAsync(cancellationToken)` after add, update, or delete operations.

## 5. Query Method

Every service that inherits from `BaseCrudService<TEntity>` must implement:

```csharp
protected override IQueryable<TEntity> Query()
```

Basic example:

```csharp
protected override IQueryable<Dog> Query()
{
    return dbContext.Dogs.AsQueryable();
}
```

If default filters are needed later, such as `IsDeleted == false`, add them inside `Query()`.

## 6. Required CRUD Methods

A service that inherits from `BaseCrudService<TEntity>` must implement:

- `Query()`
- `FindByIdAsync(Guid id, CancellationToken cancellationToken)`
- `AddEntityAsync(TEntity entity, CancellationToken cancellationToken)`
- `SaveUpdatedEntityAsync(TEntity entity, CancellationToken cancellationToken)`
- `DeleteEntityAsync(TEntity entity, CancellationToken cancellationToken)`
- `UpdateEntityValues(TEntity existingEntity, TEntity updatedEntity)`

A service may also override:

- `ValidateCreateAsync(...)`
- `ValidateUpdateAsync(...)`

Use validation overrides for business rules before saving changes.

Example:

```csharp
protected override async Task ValidateCreateAsync(
    Subject entity,
    CancellationToken cancellationToken)
{
    await _majorService.GetByIdAsync(entity.MajorId, cancellationToken);
}
```

## 7. Working with Related Entities

When an entity depends on another entity, validate that the related row exists before saving.

Example:

```csharp
public class LectureService(
    AppDbContext dbContext,
    SubjectService subjectService) : BaseCrudService<Lecture>
{
    protected override async Task ValidateCreateAsync(
        Lecture entity,
        CancellationToken cancellationToken)
    {
        await subjectService.GetByIdAsync(entity.SubjectId, cancellationToken);
    }
}
```

This gives cleaner application errors instead of raw foreign-key database errors.

## 8. Registering Services

Register new services in `study-mentor-api/Extensions/ServiceExtensions.cs`.

```csharp
services.AddScoped<Dogs.DogService>();
```

`AppDbContext` is registered in `Program.cs`.

```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseNpgsql(builder.Configuration.GetConnectionString("DefaultConnection")));
```

## 9. Recommended Template

```csharp
using Microsoft.EntityFrameworkCore;
using StudyMentorApi.Data;
using StudyMentorApi.Data.Models;
using StudyMentorApi.Services;

namespace StudyMentorApi.Entities;

public class EntityService(AppDbContext dbContext) : BaseCrudService<Entity>
{
    protected override IQueryable<Entity> Query()
    {
        return dbContext.Entities.AsQueryable();
    }

    protected override async Task<Entity?> FindByIdAsync(
        Guid id,
        CancellationToken cancellationToken)
    {
        return await dbContext.Entities
            .FirstOrDefaultAsync(e => e.Id == id, cancellationToken);
    }

    protected override async Task<Entity> AddEntityAsync(
        Entity entity,
        CancellationToken cancellationToken)
    {
        dbContext.Entities.Add(entity);
        await dbContext.SaveChangesAsync(cancellationToken);
        return entity;
    }

    protected override async Task<Entity> SaveUpdatedEntityAsync(
        Entity entity,
        CancellationToken cancellationToken)
    {
        await dbContext.SaveChangesAsync(cancellationToken);
        return entity;
    }

    protected override async Task DeleteEntityAsync(
        Entity entity,
        CancellationToken cancellationToken)
    {
        dbContext.Entities.Remove(entity);
        await dbContext.SaveChangesAsync(cancellationToken);
    }

    protected override void UpdateEntityValues(
        Entity existingEntity,
        Entity updatedEntity)
    {
        // Update only fields that are allowed to change.
    }
}
```

## 10. Checklist

Before committing a new service, check that:

- It uses `AppDbContext`.
- It inherits from `BaseCrudService<TEntity>`.
- IDs are `Guid`, not `string`.
- Reads use EF Core async methods.
- Writes call `SaveChangesAsync(cancellationToken)`.
- Related entities are validated before saving.
- The service is registered in `ServiceExtensions.cs`.
- `dotnet build .\StudyMentor.sln` passes.