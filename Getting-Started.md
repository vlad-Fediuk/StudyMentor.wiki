# Welcome to Study Mentor — Project Setup Guide

## Runtime & SDK

### Tool - Version

Node.js `24.14.1 (via nvm)`

.NET SDK `10.0.103`

PostgreSQL `16.x`

## Backend

### IDE (choose one)

[[Visual Studio Code](https://code.visualstudio.com/download)](https://code.visualstudio.com/download) — lightweight and cross-platform

[[JetBrains Rider](https://www.jetbrains.com/rider/download/)](https://www.jetbrains.com/rider/download/) — cross-platform, excellent for C#

---

### Database Setup

PostgreSQL

#### 1. Install PostgreSQL

Install PostgreSQL 16 or the version specified by the team.

#### 2. Create the database

Create a database named:

```text
study-mentor-db
```

Connection details can be found in:

```text
study-mentor-api/appsettings.json
```

### Run migrations

```bash
cd study-mentor-api
dotnet ef database update
```

### Create a new migration

Whenever entity models change:

```bash
dotnet ef migrations add MigrationName
```

Apply the migration:

```bash
dotnet ef database update
```

### Reset the database

If the database schema becomes inconsistent:

```bash
dotnet ef database drop --force
```

```bash
dotnet ef database update
```

Or recreate the database manually and run:

```bash
dotnet ef database update
```

---

## Frontend

### IDE

* VS Code

### Required Extensions

* Prettier — code formatter

> Enable Format on Save: Settings → Editor: Format On Save → ✅

### Environment

Install Node.js via nvm (recommended):

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```

```bash
nvm install 24.14.1
```

```bash
nvm use 24.14.1
```

> [[How to install nvm →](https://github.com/nvm-sh/nvm)](https://github.com/nvm-sh/nvm)

---

## Demo Credentials

Username: `client`

Password: `pa$$w)rd`