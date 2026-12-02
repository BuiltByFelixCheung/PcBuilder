---
name: ef-migration
description: >-
    Add an EF Core migration after mapped-model changes that alter tables or Postgres enums (entity shape, EF configuration, or domain enums registered for Npgsql)—and whenever the user asks for a migration or schema update. Generate with dotnet ef; do not hand-edit Designer/Snapshot. Prefer Composer 2.5 Fast.
---

# EF Migration

Generate an EF Core migration for PcBuilder’s catalog DbContext when the **mapped model** changes **tables or Postgres enums**. Run this **after** entity/EF-config/enum registration edits, or when asked for a migration. Use `dotnet ef` from `Backend/`; **never hand-edit** `*.Designer.cs` or `*ModelSnapshot.cs`.

## Preconditions

1. **Mapped model already changed** (or user explicitly wants a migration) — don’t invent schema edits.
2. dotnet tool restore from Backend/ so dotnet ef works.
3. Know which context: catalog → PcBuilderDbContext + Persistence/Migrations; Identity → ApplicationIdentityDbContext + Persistence/Identity/Migrations.
4. Connection / `ASPNETCORE_ENVIRONMENT` available if startup needs them — **don’t invent secrets**.
5. **Never hand-edit** Designer/Snapshot afterward.

## Steps

1. Confirm which **context** and output dir (catalog vs Identity).
2. From `Backend/`: `dotnet tool restore`.
3. Run `dotnet ef migrations add <Name>` with Infrastructure project, Api startup, correct `--context` and `--output-dir`.
4. Skim the generated migration — **tables/enums look right**; no surprise drops.
5. **Do not** edit Designer/Snapshot; fix the model and re-generate if wrong.
6. Commit migration files with the model change; **push the branch** (Actions opens the PR).

## Stop conditions

- Stop if there is **no mapped-model change** and the user did not ask for a migration.
- Stop before **hand-editing** `*.Designer.cs` or `*ModelSnapshot.cs` — fix the model and re-run `dotnet ef` instead.
- Stop before inventing connection strings or committing secrets.
- Stop and ask if it is unclear whether the change is **catalog** (PcBuilderDbContext) or **Identity**.

## Done when

- Migration files exist under the correct output dir for that context.
- Generated Up/Down match the intended **table/enum** change (spot-checked).
- Migration is committed with the model change; **branch pushed** (Actions opens the PR).