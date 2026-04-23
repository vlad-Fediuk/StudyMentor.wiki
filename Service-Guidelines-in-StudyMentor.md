## 1. Purpose

This document defines how services should be implemented in the `StudyMentor` API project.

The current project architecture is built around:

- `MongoDbService` for access to MongoDB collections
- `BaseCrudService<TEntity, TKey>` for shared CRUD flow
- `IEntity<TKey>` and `BaseEntity<TKey>` for working with entity identifiers

That is why new domain services should follow this project pattern instead of a generic "regular service" example.

## 2. Service Class Structure

The service class should be organized in the following order:

1. `private const` values, if needed
2. `private readonly` fields
3. constructor
4. `protected` overrides and helper methods
5. `public` methods at the bottom of the class

Short example:

```csharp
using MongoDB.Driver;

namespace study_mentor_api.Services;

public class StudentService : BaseCrudService<Student, string>
{
    private const string CollectionName = "students";
    private readonly IMongoCollection<Student> _collection;

    public StudentService(MongoDbService dbService)
    {
        _collection = dbService.GetCollection<Student>(CollectionName);
    }

    protected override IQueryable<Student> Query()
    {
        return _collection.AsQueryable();
    }

    protected override void UpdateEntityValues(
        Student existingEntity,
        Student updatedEntity)
    {
        // Update only the fields that are allowed to change.
    }
}
```

Other CRUD methods (`FindByIdAsync`, `AddEntityAsync`, `SaveUpdatedEntityAsync`, `DeleteEntityAsync`) are also required, but their implementation depends on the specific entity.

## 3. Access Modifiers

- `private` is used for fields and internal implementation details
- `protected` is used for members required by `BaseCrudService` or inheritance
- `public` is used only for methods that should be called from outside

Do not make everything `public`.

## 4. MongoDB Access Rule

In `StudyMentor`, a service gets access to MongoDB through:

```csharp
_collection = dbService.GetCollection<TEntity>("collection-name");
```

Rules:

- each service works with its own typed Mongo collection
- the collection name should be defined once, preferably through `private const string`
- do not access MongoDB directly from controllers
- in CRUD services, do not duplicate base CRUD logic in `public` methods

## 5. Query Method

Every service that inherits from `BaseCrudService<TEntity, TKey>` must implement:

```csharp
protected override IQueryable<TEntity> Query()
```

For this project, the basic version looks like this:

```csharp
protected override IQueryable<Student> Query()
{
    return _collection.AsQueryable();
}
```

Important:

- do not filter by collection name inside `Query()`
- the Mongo collection is already selected in the constructor through `GetCollection<T>(...)`
- if the project later needs default filters, for example `IsDeleted == false`, they can be added directly in `Query()`

## 6. Required Methods for CRUD Services

If a service inherits from `BaseCrudService<TEntity, TKey>`, it must implement all abstract methods:

- `Query()`
- `FindByIdAsync(...)`
- `AddEntityAsync(...)`
- `SaveUpdatedEntityAsync(...)`
- `DeleteEntityAsync(...)`
- `UpdateEntityValues(...)`

Additionally, a service may override:

- `ValidateCreateAsync(...)`
- `ValidateUpdateAsync(...)`

These validation methods should be used for business rules before saving changes.

## 7. Rules Specific to StudyMentor

- keep service classes in `study-mentor-api/Services`
- build CRUD services on top of `BaseCrudService<TEntity, TKey>`
- use `IEntity<TKey>` or `BaseEntity<TKey>` for the identifier contract
- keep all MongoDB work inside the service layer
- use `_collection` only inside `protected` or internal service logic
- keep the `public` API of the service compact and clear in purpose
- register new services in the DI container in `Program.cs`
- follow the same class structure across all services

## 8. Recommended Template

This template can be used when creating a new CRUD service:

```csharp
using MongoDB.Driver;

namespace study_mentor_api.Services;

public class EntityService : BaseCrudService<Entity, string>
{
    private const string CollectionName = "entities";
    private readonly IMongoCollection<Entity> _collection;

    public EntityService(MongoDbService dbService)
    {
        _collection = dbService.GetCollection<Entity>(CollectionName);
    }

    protected override IQueryable<Entity> Query()
    {
        return _collection.AsQueryable();
    }

    protected override Task<Entity?> FindByIdAsync(string id, CancellationToken cancellationToken)
    {
        throw new NotImplementedException();
    }

    protected override Task<Entity> AddEntityAsync(Entity entity, CancellationToken cancellationToken)
    {
        throw new NotImplementedException();
    }

    protected override Task<Entity> SaveUpdatedEntityAsync(Entity entity, CancellationToken cancellationToken)
    {
        throw new NotImplementedException();
    }

    protected override Task DeleteEntityAsync(Entity entity, CancellationToken cancellationToken)
    {
        throw new NotImplementedException();
    }

    protected override void UpdateEntityValues(
        Entity existingEntity,
        Entity updatedEntity)
    {
        throw new NotImplementedException();
    }
}
```

## 9. Summary

For `StudyMentor`, a standard service is not just "a class with methods".
It is a service that:

- gets access to the Mongo collection through `MongoDbService`
- centralizes CRUD flow through `BaseCrudService<TEntity, TKey>`
- hides Mongo implementation details behind `protected` members
- exposes only the `public` operations that the application actually needs
