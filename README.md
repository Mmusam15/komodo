# Komodo Hub

A digital platform for community-supported animal conservation, connecting
schools, communities, and citizens in protecting endangered endemic species
such as the Javan Rhinoceros, Sumatran Tiger, and Komodo Dragon.

Built with ASP.NET Core 8, Clean Architecture (Domain / Application /
Infrastructure / Web), EF Core, MediatR (CQRS), and a server-rendered MVC
front end with a green-and-gold design system.

## Project layout

```
src/
  KomodoHub.Domain/          Entities, enums, business rules — zero external dependencies
  KomodoHub.Application/     CQRS commands/queries, DTOs, interfaces (MediatR)
  KomodoHub.Infrastructure/  EF Core DbContext, password hashing, demo data seeding
  KomodoHub.Web/             ASP.NET Core MVC controllers, Razor views, JSON API
tests/
  KomodoHub.Tests/           xUnit domain tests (acceptance test cases mapped to verification points)
diagrams/                    draw.io source files (Use Case, ERD, Class, Component)
docs/                        Project report
```

## Prerequisites

- .NET 8 SDK
- No database server required for local development — the app uses SQLite
  (`komodohub.db`, created automatically on first run).
- PostgreSQL 15+ only if you switch `DefaultProvider` to `Postgres` for
  production deployment (see `appsettings.Production.json`).

## Running locally

```bash
cd src/KomodoHub.Web
dotnet restore
dotnet run
```

The app seeds demo data automatically on first run (species catalogue, a
sample school and community, and the five demo accounts below). Then browse
to the URL shown in the console (default `http://localhost:5000`).

### Demo accounts

| Role | Email | Password |
| --- | --- | --- |
| Student | student@komodohub.test | student12345 |
| Teacher | teacher@komodohub.test | teacher12345 |
| School Admin | schooladmin@komodohub.test | schooladmin123 |
| Community Member | community@komodohub.test | community12345 |
| System Admin | admin@komodohub.test | admin12345! |

## Running tests

```bash
cd tests/KomodoHub.Tests
dotnet test
```

## Switching to PostgreSQL for deployment

Set `DefaultProvider` to `"Postgres"` and supply a connection string, either
in `appsettings.Production.json` or as environment variables:

```bash
export DefaultProvider=Postgres
export ConnectionStrings__KomodoHubDb="Host=localhost;Database=komodohub;Username=postgres;Password=postgres"
```

The app calls `Database.EnsureCreatedAsync()` on startup, so no separate
migration step is required for a fresh database. To use EF Core migrations
instead (recommended once the schema stabilises in production):

```bash
dotnet tool install --global dotnet-ef
cd src/KomodoHub.Web
dotnet ef migrations add InitialCreate -p ../KomodoHub.Infrastructure -s .
dotnet ef database update -p ../KomodoHub.Infrastructure -s .
```

## Feature map

- **Registration & role-based login** — `AccountController` (PB-01)
- **School accounts, private student profiles** — `SchoolsController`, `School.CanExposeMemberProfile() => false` (PB-02)
- **Community accounts, public member profiles** — `CommunitiesController`, `Community.CanExposeMemberProfile() => true` (PB-03)
- **Sighting report capture, moderation, public library** — `SightingsController` (PB-04)
- **Business dashboard** — `AdminController` (PB-06)
- **JSON API** — `Controllers/Api/SightingReportsController` (mirrors the MVC use cases for a future mobile client)
- **Security hardening** — PBKDF2-SHA256 password hashing, cookie auth, role-based authorization policies, anti-forgery tokens (PB-07)
"# komodo" 
