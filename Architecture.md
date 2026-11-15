# Architecture

Sbz Tasks is a single ASP.NET Core MVC application with a SQLite database.

| Project | Responsibilities |
| --- | --- |
| `Sbz.Domain` | Task entity and title normalization |
| `Sbz.Application` | Task operations, result types, and contracts for storage and administration |
| `Sbz.Infrastructure` | EF Core and SQLite, ASP.NET Core Identity persistence, migrations, and implementations |
| `Sbz.WebUI` | Routes, MVC model binding, authorization, Razor views, and Bootstrap layouts |
| `Sbz.Tests` | Domain tests and integration tests using an in-process web host and temporary SQLite databases |

The web startup registers infrastructure implementations and configures authentication. A request flows from an MVC controller to an application operation and then to a storage adapter. The owner ID comes from the signed-in user's identity. Queries and updates include the owner constraint in the data layer. The administrator routes apply the Administrator role policy before global task or user operations.

The SQLite unique index covers owner ID and normalized title. It enforces the title rule for competing writes. Identity manages password hashing and authentication cookies.
