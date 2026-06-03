# Contributing

## Branch Strategy

- `main` — always green, never committed to directly
- `feat/<short-kebab>` — feature branches
- `fix/<short-kebab>` — bug fix branches
- `chore/<short-kebab>` — tooling/infra changes

## Commit Format

Conventional Commits. Examples:

```
feat(domain): add User, Server, Channel, Message, Role entities
feat(api): add /api/servers endpoints with JWT auth
fix(blazor): resolve SignalR reconnect loop on tab focus
chore(infra): wire EF Core migrations into startup
```

## Layer Rules (strict)

- `Domain` MUST NOT reference any other project or external package beyond BCL.
- `Application` MAY reference `Domain` only. It MAY reference MediatR, FluentValidation, and other pure-function packages.
- `Infrastructure` MAY reference `Application`, `Domain`, `SharedContracts`. It owns EF Core, SignalR, identity, third-party APIs.
- `WebApi` MAY reference `Application`, `Infrastructure`, `SharedContracts`. It owns transport, auth, Swagger.
- `BlazorApp` MUST reference only `SharedContracts` and the generated API client. It MUST NOT reference `Domain`, `Application`, or `Infrastructure`.

## Pull Request

1. Open a feature branch off `main`.
2. Keep PRs focused: one task = one PR.
3. Ensure `dotnet build DiscordClone.slnx` succeeds with 0 warnings.
4. Include a brief description, the linked ak task ID, and the manual test steps you ran.

## Testing (to be added)

- `Domain` — unit tests for entities, value objects, domain events.
- `Application` — unit tests for handlers with mocked repositories.
- `Infrastructure` — integration tests against in-memory or testcontainer DB.
- `WebApi` — endpoint tests via `WebApplicationFactory`.
- `BlazorApp` — bUnit component tests.
