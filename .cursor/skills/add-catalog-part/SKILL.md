---
name: add-catalog-part
description: >-
  Add a new catalog product type to PcBuilder by cloning the CPU feature end-to-end
  (domain, EF, Application commands/queries, API, frontend list/detail/bulk/import, tests).
  Use when the user asks for a new catalog part, product type, or "like CPU but for X".
  Prefer Composer 2.5 Fast.
---

# Add catalog part

Clone **CPU** as the reference. Do not invent a second admin table, bulk dialog, or import UX.

**Model:** Composer 2.5 Fast (known pattern). Use Grok 4.7 High Fast only if the new type needs ambiguous product/domain design beyond cloning.

## Preconditions

1. Confirm the part name, plural route segment (e.g. `power-supplies`), and which fields/FKs it needs vs CPU.
2. Branch from `dev`; push the branch and let GitHub Actions open the PR (do not create the PR yourself).
3. Read `AGENTS.md` Architecture + Frontend conventions. Stop if asked to hard-delete, skip validators, or bypass private setters.

## Backend — Domain & persistence

1. Add entity under `Backend/src/PcBuilderBackend.Domain` with private setters and domain methods (`Rename`, `UpdateManufacturer`, `Activate`/`Deactivate`, spec setters). Persistence-only via `internal Set*`.
2. Add `internal sealed` `IEntityTypeConfiguration<T>` (mirror CPU config): `ConfigureGuidBaseEntity()`, decimal mm precision `(6, 2)`, manufacturer/master FKs `DeleteBehavior.Restrict`.
3. Register any new Postgres domain enums in both `MapDomainEnums` and `ConfigurePostgresEnums` (`NpgsqlEnumConfiguration.cs`).
4. Add `I*Repository` + `I*ReadStore` in Application; implement in Infrastructure; register both in `Infrastructure/DependencyInjection.cs`.
5. Generate EF migration (`dotnet tool restore` from `Backend/`, then `dotnet ef migrations add` with Infrastructure project + Api startup + `PcBuilderDbContext`). Do not hand-edit `*.Designer.cs` / `*ModelSnapshot.cs`.

## Backend — Application & API

Mirror `Application/Catalog/Cpus/`:

1. `I*Fields`, DTOs, filter, import row types under `Dto/`.
2. Commands (each in its own folder + handler): Create, Update, Delete (soft: `IsActive = false`), BulkCreate, BulkUpdate, BulkDelete, Import.
3. Queries: list/get/filter (+ compat queries only if the type has them).
4. Validators beside the feature; include shared `*FieldsValidator`. Create/Update use `MustBeActive*` for FKs where CPU does. Bulk validators at least match required/range rules; prefer create parity for active/cross-FK rules.
5. AutoMapper profile in `Application/Common/Mappings`.
6. Endpoints: `Map*Endpoints` under `Api/Endpoints/Catalog`, route group `api/catalog/...`. Mutations get `RequireMutationAuthorization` / `CatalogWrite`. GET and collection `QUERY` stay anonymous — no `[Authorize]` on query routes.
7. Complex filters: `QUERY` with JSON body (not a huge GET query string).

## Frontend

1. API module under `Frontend/src/api/catalog/` + query keys; hooks under `src/hooks`.
2. Pages under `src/pages/catalog/<plural>/`: list, create, detail; `*EditColumns.tsx` for shared `BulkEditDialog`.
3. Register routes in `src/App.tsx`.
4. URL search params for list filters (`src/api/catalog/params`, `src/api/paging.ts`).
5. Reuse shared bulk-edit, bulk-delete, Excel-import components. Manufacturer-scoped dropdowns: follow `CpuEditColumns.tsx` / `CpuListPage` tests when the FK is manufacturer-owned.
6. i18n: add `en` and `zh-HK` keys for new copy.
7. Tests under `Frontend/test/pages/` (mirror `CpuListPage.test.tsx` / catalog bulk-edit tests). Backend unit tests in matching `Backend/test/*UnitTests`.

## Verify

1. `dotnet build Backend/PcBuilderBackend.sln` and `dotnet test Backend/PcBuilderBackend.sln`
2. From `Frontend/`: `npm test` and `npm run build`
3. Smoke: list → create → edit → bulk edit → soft-delete (row inactive, not gone)

## Stop conditions

- Stop before inventing a new table/dialog system, hard-deletes, or public setters on domain entities.
- Stop before changing `Application/Build` compatibility rules (needs `CompatibilityCheckerTests` and is out of scope for this skill).
- Stop and ask if the part needs child collections or import sheets with no CPU analogue — call those out as follow-ups, ship the parent CRUD slice first.

## Done when

- Feature branch pushed from `dev` (Actions opens the PR) includes domain → API → UI → tests for the new type.
- Delete soft-deactivates; catalog write auth unchanged; no secrets committed.
