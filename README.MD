# User Management API

A production-ready RESTful API built with Clean Architecture, CQRS pattern, and JWT authentication. This enterprise-grade solution provides comprehensive user management capabilities with advanced security features and interactive API documentation.

## 🚀 Features

- **🔐 JWT Authentication** - Secure Bearer token-based authentication
- **📚 Interactive API Documentation** - Comprehensive Swagger/OpenAPI integration
- **🏗️ Clean Architecture** - Domain-driven design with strict layer separation
- **⚡ CQRS Implementation** - Command Query Responsibility Segregation for optimal performance
- **🗄️ Entity Framework Core** - Code-first approach with automated migrations
- **🔍 Advanced Querying** - Optimized query patterns with placeholder support
- **🛡️ Enterprise Security** - Production-ready security implementation
- **📊 User Profile Management** - Complete user lifecycle with profile operations

## 🏗️ Architecture Overview

The project follows **Clean Architecture** principles with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────────┐
│                     Presentation Layer                      │
│                    (API Controllers)                        │
├─────────────────────────────────────────────────────────────┤
│                    Application Layer                        │
│              (Commands, Queries, Handlers)                  │
├─────────────────────────────────────────────────────────────┤
│                      Domain Layer                           │
│                (Entities, Value Objects)                    │
├─────────────────────────────────────────────────────────────┤
│                  Infrastructure Layer                       │
│            (Database, External Services)                    │
└─────────────────────────────────────────────────────────────┘
```

### 📁 Project Structure

#### **Application Layer**
- **Commands/** - User management commands (Create, Update, Delete)
  - `RegistrationCommand.cs` - User registration logic
  - `UserDeleteCommand.cs` - User deletion operations
  - `UserUpdateCommand.cs` - User update operations
- **UserProfileCommands/** - Profile-specific operations
  - `CreateUserProfileCommand.cs` - Profile creation
  - `UpdateUserProfileCommand.cs` - Profile updates
- **Queries/** - Data retrieval operations
  - `PlaceholderQuery/` - Template query operations
  - `UserProfileQuery/` - User profile queries
  - `UserQuery/` - General user queries
- **Shared/** - Common application components
  - `Command.cs` - Base command interface
  - `CommandExecutor.cs` - Command execution logic
  - `DI.cs` - Dependency injection configuration
  - `ICommandExecutor.cs` - Command executor interface
  - `IQueryExecutor.cs` - Query executor interface
  - `Query.cs` - Base query interface
  - `QueryExecutor.cs` - Query execution logic
  - `ResponseHelper.cs` - API response utilities
  - `TokenHelper.cs` - JWT token management

#### **Domain Layer**
- **Entities/** - Core business entities
  - `UserEntity/` - User domain models
    - `IRepository/User.cs` - User repository interface
  - `UserProfileEntity/` - User profile domain models
    - `IRepository/UserProfile.cs` - Profile repository interface
- **Shared/** - Common domain components
  - `CommandExecutionResult.cs` - Command result handling
  - `Error.cs` - Error management
  - `IsNullHelper.cs` - Null checking utilities
  - `PasswordHelper.cs` - Password security utilities
  - `QueryExecutionResult.cs` - Query result handling

#### **Infrastructure Layer**
- **Db/** - Database implementation
  - `ApplicationDbContext.cs` - Entity Framework context
- **Migrations/** - Database migrations
  - Automated schema management and versioning
- **Repositories/** - Data access implementations
  - `BaseRepository.cs` - Generic repository base
  - `UserProfileRepository.cs` - Profile data operations
  - `UserRepository.cs` - User data operations

#### **API Layer**
- **Controllers/** - RESTful endpoints
- **Extensions/** - Swagger and configuration extensions
- **Configuration** - `appsettings.json`, `Program.cs`

## 🛠️ Technology Stack

- **Framework**: ASP.NET Core 6.0+
- **Authentication**: JWT Bearer Tokens
- **Database**: SQL Server with Entity Framework Core
- **Documentation**: Swagger/OpenAPI 3.0
- **Architecture**: Clean Architecture + CQRS
- **Testing**: Unit Testing with dependency injection
- **Security**: BCrypt password hashing, JWT validation

## 🔧 Installation & Setup

### Prerequisites
- .NET 6.0 SDK or later
- SQL Server (LocalDB/Express/Full)
- Visual Studio 2022 or VS Code

### Quick Start

1. **Clone the repository**
```bash
git clone <repository-url>
cd UserManagement
```

2. **Configure Database**
Update connection string in `appsettings.json`:
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=UserManagementDb;Trusted_Connection=true;"
  }
}
```

3. **Run Migrations**
```bash
dotnet ef database update
```

4. **Start the Application**
```bash
dotnet run
```

5. **Access Swagger Documentation**
- Development: `https://localhost:5001/swagger`
- Production: `https://yourdomain.com/swagger` (if enabled)

## 📚 API Documentation

### Authentication Endpoints
```http
POST /api/auth/login
POST /api/auth/register
POST /api/auth/refresh
```

### User Management Endpoints
```http
GET    /api/users
GET    /api/users/{id}
POST   /api/users
PUT    /api/users/{id}
DELETE /api/users/{id}
```

### User Profile Endpoints
```http
GET    /api/userprofiles/{userId}
POST   /api/userprofiles
PUT    /api/userprofiles/{id}
```

### Authentication
All protected endpoints require JWT Bearer token:
```http
Authorization: Bearer <your-jwt-token>
```

## 🔒 Security Features

- **JWT Authentication** - Secure token-based authentication
- **Bearer Token Validation** - Comprehensive token verification
- **Password Security** - BCrypt hashing with salt
- **API Security Schema** - Swagger security documentation
- **CORS Configuration** - Cross-origin request handling
- **Input Validation** - Comprehensive request validation

## 🧪 Testing

Run the test suite:
```bash
dotnet test
```

The project includes:
- Unit tests for all business logic
- Integration tests for API endpoints
- Repository layer testing
- Command/Query handler testing

## 📊 Configuration

### Swagger Settings
```json
{
  "Swagger": {
    "Title": "User Management API",
    "OnlyDevelopment": true
  }
}
```

### JWT Settings
- **Issuer**: Configurable token issuer
- **Audience**: Configurable token audience
- **Secret Key**: Secure signing key (256-bit)
- **Expiration**: Configurable token lifetime

## 🚀 Deployment

### Development
```bash
dotnet run --environment Development
```

### Production
```bash
dotnet publish -c Release
dotnet UserManagement.dll --environment Production
```

### Docker Support
```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:6.0
COPY . /app
WORKDIR /app
EXPOSE 80
ENTRYPOINT ["dotnet", "UserManagement.dll"]
```

## 📋 API Response Format

### Success Response
```json
{
  "success": true,
  "data": { ... },
  "message": "Operation completed successfully"
}
```

### Error Response
```json
{
  "success": false,
  "error": {
    "code": "USER_NOT_FOUND",
    "message": "User with specified ID was not found"
  }
}
```

## 🔧 Development Commands

```bash
# Clean and rebuild
dotnet clean
dotnet build

# Add migration
dotnet ef migrations add MigrationName

# Update database
dotnet ef database update

# Generate API client
swagger-codegen generate -i swagger.json -l csharp
```

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

## 📞 Support

For issues and questions:
- Check API documentation at `/swagger`
- Review application logs
- Verify database connectivity
- Ensure proper JWT configuration

## 🏷️ Project Status

- **Version**: 1.0
- **Status**: Production Ready
- **License**: MIT
- **Platform**: Cross-platform (.NET Core)
- **Database**: SQL Server

---

**Built with ❤️ using Clean Architecture and modern .NET practices**