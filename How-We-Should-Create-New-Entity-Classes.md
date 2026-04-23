# Overview
We use ASP.NET Core with MongoDB as our database. To interact with MongoDB we use the official MongoDB.Driver NuGet package — no separate ODM is needed. Entity classes (also called Document classes) represent collections in MongoDB.
### Base Classes
Every entity in this project is built on top of two base files that already exist in Data/Models/:
* **IEntity.cs** — interface that defines the Id contract;
* **BaseEntity.cs** — abstract base class that every entity inherits from. It automatically generates a new Id for every object.