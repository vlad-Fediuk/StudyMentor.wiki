## Overview

We use ASP.NET Core with PostgreSQL as our database. To interact with PostgreSQL we use Entity Framework Core (EF Core) together with the Npgsql provider. No separate ORM or repository framework is needed beyond EF Core.

Entity classes represent tables in PostgreSQL, and each entity instance represents a row in the corresponding table.

## Base Classes

Every entity in this project is built on top of two base files that already exist in `Data/Models/`:

* `IEntity.cs` — interface that defines the Id contract;
* `BaseEntity.cs` — abstract base class that every entity inherits from.

The database automatically generates `Id` values according to the configuration defined in `BaseEntity`, so you should not set them manually when creating new entities.

## Entity Class Structure

### Step 1 — Create the file

Create a new `.cs` file in `Data/Models/`. The file name must match the class name exactly.

### Step 2 — Add using directives, namespace, and inherit from BaseEntity

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace StudyMentorApi.Data.Models;

[Table("dogs")]
public class Dog : BaseEntity
{
}
```

### Step 3 — Add your properties with `[Column]`

Every property should have a `[Column("column_name")]` attribute. This controls the exact name of the column as it is stored in PostgreSQL.

Rules:

* Always use snake_case inside `[Column(...)]` — e.g. `"dog_name"`, `"dog_breed"`, `"age"`
* For string properties add both:

  * `required`
  * `[Required]`

## Result

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace StudyMentorApi.Data.Models;

[Table("dogs")]
public class Dog : BaseEntity
{
    [Required]
    [Column("dog_name")]
    public required string Name { get; set; }

    [Required]
    [Column("dog_breed")]
    public required string Breed { get; set; }

    [Column("age")]
    public int Age { get; set; }
}
```

This is what gets stored in PostgreSQL for one row:

```text
id:        550e8400-e29b-41d4-a716-446655440000
dog_name:  Rex
dog_breed: Labrador
age:       3
```

The database automatically generates the `Id` value if it is not provided.

## Registering the Entity

After creating the entity class, register it in `ApplicationDbContext`:

```csharp
public class ApplicationDbContext : DbContext
{
    public DbSet<Dog> Dogs { get; set; } = null!;
}
```

Entity Framework Core will automatically map the entity to the corresponding database table.

## Migrations

PostgreSQL uses a fixed schema, so migrations are required whenever you add, rename, or remove properties in your entity class.

Create a migration:

```bash
dotnet ef migrations add AddDogEntity
```

Apply the migration:

```bash
dotnet ef database update
```

Always create and apply migrations after making schema changes to keep the database synchronized with the entity models.
