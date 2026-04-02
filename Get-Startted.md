
# Wellcome to Study Mentor — Project Setup Guide
### Runtime & SDK
Tool                       Version
Node.js                    24.14.1 (via nvm)
.NET SDK                   10.0.103
MongoDB                    8.2.6

### Backend
IDE (choose one)

Visual Studio — full-featured, best for .NET
JetBrains Rider — cross-platform, excellent for C#

## Database Setup
MongoDB
1 Install MongoDB 8.2.6
2 Create database: `study-mentor-db`
***
  |  Credentials are in study-mentor-api/appsettings.json

### Run migrations:
  `cd study-mentor-api`
  `dotnet run --migrate`