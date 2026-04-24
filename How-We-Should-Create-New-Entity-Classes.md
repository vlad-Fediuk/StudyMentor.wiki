# Overview
We use ASP.NET Core with MongoDB as our database. To interact with MongoDB we use the official MongoDB.Driver NuGet package — no separate ODM is needed. Entity classes (also called Document classes) represent collections in MongoDB.
### Base Classes
Every entity in this project is built on top of two base files that already exist in Data/Models/:
* **IEntity.cs** — interface that defines the Id contract;
* **BaseEntity.cs** — abstract base class that every entity inherits from. MongoDB.Driver automatically fills Id on insert — you never set it manually.
# Entity Class Structure
### Step 1 — Create the file
Create a new .cs file in Data/Models/. The file name must match the class name exactly.
### Step 2 —  Add using directives, namespace and inherit from BaseEntity<string>
`using MongoDB.Bson.Serialization.Attributes;`

`namespace study_mentor_api.Data.Models;`

`public class Dog : BaseEntity<string>`
`{}`
### Step 3 — Add your properties with [BsonElement]
Every property needs a [BsonElement("fieldName")] attribute. This controls the exact name of the field as it is stored in MongoDB.
Rules:
* Always use snake_case inside [BsonElement(...)] — e.g. "dog_name", "old_name", "age"
* For string properties add required before string
## Result
`using MongoDB.Bson.Serialization.Attributes;`

`namespace study_mentor_api.Data.Models;`

`public class Dog : BaseEntity<string>`
`{`

    `[BsonElement("dog_name")]`
    `public required string Name { get; set; }`

    `[BsonElement("dog_breed")]`
    `public required string Breed { get; set; }`

    `[BsonElement("age")]`
    `public int Age { get; set; }`

`}`

This is what gets stored in MongoDB for one document:

`{`

  `"_id": "64b1f72c9f1a2b3c4d5e6f7a",`

  `"dog_name": "Rex",`

  `"dog_breed": "Labrador",`

  `"age": 3`

`}`

MongoDB automatically generates _id if it is not provided.
In our project we use string Id with [BsonRepresentation(ObjectId)], so the driver converts ObjectId to string automatically.

## Registering the Collection
After creating the entity class, register the collection in your service or repository:

`public class DogService`

`{`

    `private readonly IMongoCollection<Dog> _dogs;`

    `public DogService(IMongoDatabase database)`

    `{`

        `_dogs = database.GetCollection<Dog>("Dogs");`

    `}`

`}`

## Migrations
MongoDB is schemaless — no migrations are needed when you add, rename, 
or remove fields in your entity class. The database automatically 
accepts any structure on insert.