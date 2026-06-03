# DiscordClone

A Discord-style real-time chat application built with .NET 10, Clean Architecture, and Domain-Driven Design.

## Architecture

The solution follows Clean Architecture with strict dependency direction: inner layers know nothing about outer layers.

```
DiscordClone.Domain           (entities, value objects, domain events, no deps)
        |
        v
DiscordClone.Application      (use cases, CQRS via MediatR, DTOs, interfaces, -> Domain)
        |
        v
DiscordClone.Infrastructure   (EF Core, SignalR hubs, external integrations, -> Application, Domain, SharedContracts)
        ^
        |
DiscordClone.WebApi          (REST endpoints, auth middleware, CORS, Swagger, -> Application, Infrastructure, SharedContracts)

DiscordClone.SharedContracts  (DTOs/contracts shared between server and Blazor client)

DiscordClone.BlazorApp        (Blazor WebAssembly client consuming the API, -> SharedContracts only)
```

## Projects

| Project | Purpose |
|---|---|
| `DiscordClone.Domain` | Rich domain models: `User`, `Server`, `Channel`, `Message`, `Role`. Value objects, domain events, business rules. |
| `DiscordClone.Application` | Use cases via MediatR (CQRS). Command/query handlers, validators, DTOs, interfaces. |
| `DiscordClone.Infrastructure` | EF Core persistence, SignalR hubs, repository implementations. |
| `DiscordClone.SharedContracts` | DTOs shared between WebApi and BlazorApp (no domain/application leakage). |
| `DiscordClone.WebApi` | REST API, ASP.NET Identity + JWT, Swagger, CORS, SignalR endpoint. |
| `DiscordClone.BlazorApp` | Blazor WebAssembly client: chat UI, server/channel nav, presence, responsive design. |

## Build

```bash
dotnet build DiscordClone.slnx
```

## Run (local)

```bash
# 1. Apply EF Core migrations
dotnet ef database update --project src/DiscordClone.Infrastructure --startup-project src/DiscordClone.WebApi

# 2. Start the API (terminal A)
dotnet run --project src/DiscordClone.WebApi

# 3. Start the Blazor WASM client (terminal B)
dotnet run --project src/DiscordClone.BlazorApp
```

## Tech Stack

- .NET 10, C# 14, nullable reference types enabled
- ASP.NET Core (Web API + Blazor WebAssembly)
- MediatR (CQRS) — to be added in `DiscordClone.Application`
- Entity Framework Core — to be added in `DiscordClone.Infrastructure`
- SignalR (real-time)
- ASP.NET Core Identity + JWT bearer
- Swagger / Swashbuckle

## Conventions

- No layer-skipping references. Domain has zero external deps.
- All async code uses `CancellationToken`.
- Domain logic lives in `Domain/`; orchestration in `Application/`; I/O in `Infrastructure/`.
- See `CONTRIBUTING.md` for PR and commit conventions.
