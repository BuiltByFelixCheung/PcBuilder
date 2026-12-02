# AGENTS.md

Guidance for coding agents working in this repository. User instructions in chat override this file.

Scoped rules: `.cursor/rules/git-workflow.mdc`, `models.mdc`, `domain.mdc`, `frontend-catalog.mdc`. Review checks: `.cursor/BUGBOT.md` (Bugbot does not load `*.mdc`).

## Project

PcBuilder is a PC parts catalog and compatibility builder.

- Backend: ASP.NET Core on .NET 11, minimal APIs, MediatR, FluentValidation, AutoMapper, EF Core, PostgreSQL (Npgsql).
- Frontend: React 19, TypeScript, Vite, Tailwind CSS 4, shadcn/ui, TanStack Query, React Router, react-hook-form, Zod, Vitest.
- Secrets and connection strings come from gitignored `appsettings*.json`, environment variables, and optionally Infisical. Do not commit them.

## Layout

```
Backend/PcBuilderBackend.sln
Backend/src/PcBuilderBackend.Domain          entities, enums, value objects
Backend/src/PcBuilderBackend.Application     commands, queries, validators, DTOs, ports
Backend/src/PcBuilderBackend.Infrastructure  EF Core, Identity, Redis, S3, email, Excel
Backend/src/PcBuilderBackend.Api             minimal API endpoints, auth, filters
Backend/test/                                xUnit projects per layer
Frontend/src                                 app source (`@/` maps to this folder)
Frontend/test                                Vitest tests (not colocated with source)
Datasheets/                                  Excel import samples
```

Application features are folders, not a single services file. Catalog example: `Application/Catalog/Cpus/{Commands,Queries,Dto,Validators}`. Each command or query lives in its own folder with its handler.

## Commands

Backend, from the repo root:

```bash
dotnet build Backend/PcBuilderBackend.sln
dotnet test Backend/PcBuilderBackend.sln
```

Coverage, matching CI:

```bash
dotnet test Backend/PcBuilderBackend.sln \
  --collect:"XPlat Code Coverage" \
  --results-directory coverage/dotnet \
  --settings Backend/coverlet.runsettings
```

Frontend, from `Frontend/`:

```bash
npm ci
npm run dev          # http://localhost:5173, proxies /api to http://localhost:5155
npm test             # vitest run
npm run test:coverage
npm run lint
npm run build        # tsc -b && vite build
```

API, from `Backend/src/PcBuilderBackend.Api`:

```bash
dotnet run --launch-profile http   # http://localhost:5155
```

Development also maps OpenAPI and Scalar. The API hosts the built SPA and falls back to it for non-API routes. Startup requires `ASPNETCORE_ENVIRONMENT` of `Development`, `Staging`, or `Production` and both connection strings: `DefaultConnection` (catalog) and `IdentityConnection` (Identity schema). When Infisical is configured, those environment names map to Infisical slugs `dev`, `staging`, and `prod`.

EF tools are declared in `Backend/dotnet-tools.json`. Restore them with `dotnet tool restore` from `Backend/`, then:

```bash
dotnet ef migrations add <Name> \
  --project src/PcBuilderBackend.Infrastructure \
  --startup-project src/PcBuilderBackend.Api \
  --context PcBuilderDbContext \
  --output-dir Persistence/Migrations
```

Identity migrations use `ApplicationIdentityDbContext` and `Persistence/Identity/Migrations`. Generate migrations; do not hand-edit `*.Designer.cs` or `*ModelSnapshot.cs`.

## Architecture rules

- Commands are records implementing `IRequest<T>` and, when they carry writable fields, the feature's `I*Fields` interface. Validators live beside the feature and include the shared `*FieldsValidator`.
- `ValidationBehavior` runs FluentValidation before handlers. Do not validate only inside the handler.
- Handlers take repositories, `IUnitOfWork`, and `IMapper` via primary constructors, call `SaveChangesAsync`, then map to a DTO.
- Reads go through `I*ReadStore`. Writes go through `I*Repository`. Register both in `Infrastructure/DependencyInjection.cs`.
- Endpoints are static `Map*Endpoints` extensions under `Api/Endpoints`. Catalog is `api/catalog`, master data is `api/master-data`. Complex filters are `QUERY` on the collection with a JSON body, not GET with a large query string.
- `RequireMutationAuthorization` applies `CatalogWrite`, `MasterDataWrite`, or `BuildWrite` to non-GET routes. GET and `QUERY` stay anonymous. Do not put `[Authorize]` on a query route.
- Roles are `Admin` and `Member` (`AuthRoles`). JSON enums are strings (`JsonStringEnumConverter`).
- Domain enums stored in Postgres must be registered in both `MapDomainEnums` and `ConfigurePostgresEnums` in `NpgsqlEnumConfiguration.cs`.
- EF configurations are `internal sealed` `IEntityTypeConfiguration<T>` classes. Call `ConfigureGuidBaseEntity()`. Dimensions in millimetres are `decimal` with precision `(6, 2)`. Foreign keys to manufacturers and other shared master data use `DeleteBehavior.Restrict`.
- AutoMapper profiles live in `Application/Common/Mappings`. License keys for AutoMapper and MediatR come from configuration.

New catalog types: use skill `add-catalog-part` (CPU is the reference).

Entity encapsulation and soft-delete: `domain.mdc`.

## Frontend conventions

- Pages go under `src/pages/catalog`, `src/pages/master-data`, `src/pages/auth`, or `src/pages/build`, and are registered in `src/App.tsx`.

Catalog list, API, and admin-write conventions: `frontend-catalog.mdc`.

## Testing

- Backend: xUnit, FluentAssertions, NSubstitute. Add tests in the matching `Backend/test/*UnitTests` project.
- Frontend: Vitest and Testing Library. Add tests under `Frontend/test`, mirroring the feature (for example `test/pages/CpuListPage.test.tsx`).
- Run the backend suite, the frontend suite, or both, depending on what changed. Fix failures before finishing. `npm run build` is the typecheck.
- After UI wiring changes, smoke list/detail/bulk with skill `verify-ui` (Composer 2.5 Fast; computer use when a browser pass is needed).

## Boundaries

- Do not change compatibility rules in `Application/Build` without tests in `CompatibilityCheckerTests`. Use skill `compat-change` (Grok 4.7 High Fast).
- CI (`.github/workflows/build.yml`) builds the solution, runs both test suites with coverage, and sends results to SonarQube. Migrations, `bin`, `obj`, and `wwwroot` are excluded from analysis. Endpoint projects are excluded from coverage.

Branching and ship: `git-workflow.mdc`. Model picker: `models.mdc`. Review flags (secrets, hard deletes, public setters, designer files, Restrict FKs, second admin table, PR-create, compatibility tests): `.cursor/BUGBOT.md`.
