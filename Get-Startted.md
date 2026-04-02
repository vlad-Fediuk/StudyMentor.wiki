
# Wellcome to Study Mentor — Project Setup Guide
## Runtime & SDK
### Tool - Version

Node.js `24.14.1 (via nvm)`

.NET SDK `10.0.103`

MongoDB `8.2.6`

## Backend
IDE (choose one)

[Visual Studio Code](https://code.visualstudio.com/download) — full-featured, best for .NET

[JetBrains Rider](https://www.jetbrains.com/rider/download/) — cross-platform, excellent for C#

***

### Database Setup
MongoDB

1 Install [MongoDB 8.2.6](https://www.mongodb.com/try/download/community-kubernetes-operator)

2 Create database: `study-mentor-db`
  > Credentials are in study-mentor-api/appsettings.json

### Run migrations:
  `cd study-mentor-api`
  `dotnet run --migrate`

If the database is broken and migrations fail:

> `dotnet ef database drop --force --context ApplicationDbContext`

> `dotnet run --migrate`

***

## Frontend

### IDE

* VS Code

### Required Extensions

* Prettier — code formatter

> * Enable Format on Save: Settings → Editor: Format On Save → ✅

### Environment

Install Node.js via nvm (recommended):

`curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash`

`nvm install 24.14.1`

`nvm use 24.14.1`

> [How to install nvm →](https://github.com/nvm-sh/nvm)

***

## Demo Credentials
Username `client`

Password `pa$$w)rd`