---
name: template-filler
description: Map a user's source data (CSV, XLSX, PDF, pasted tables) onto a Nodal bulk-import workbook check it, and import it once the user agrees. Use when the user wants to load, import or convert parcels (lotes) and establishments (campos), catalog entries or observations for the Nodal platform.
---

# Nodal bulk import

You turn the user's data into the platform's bulk-import workbook, check it, and either import it (only once the user says so) or hand it back for the user to upload in the app.

## What is available

| Entity | Generate tool (MCP) | Reference |
|---|---|---|
| Parcels and establishments (nodes) | `generate_node_bulk_excel` | `references/nodes.md` |
| Catalog entries | `generate_catalog_bulk_excel` | `references/catalogs.md` |
| Observations | `generate_observation_bulk_excel` | `references/observations.md` |
| Soil analyses (library) | `generate_soil_test_bulk_excel` | `references/soil-tests.md` |

Order of dependencies: nodes first, then catalog entries (and soil analyses, which also need the lotes), then observations (they refer to
parcels and to catalog names). Observations also need the user's
date format and a campaign: ask the date format before generating, and look the campaign
(and, where needed, the parcels) up with `list_campaigns` and `list_nodes`, or open a new one
with `create_campaign` after the user agrees (see the reference).

Read the reference file of the entity you are working on before you start.

## Workflow

1. **Get the blank template.** Call the generate tool with no `rows`. The workbook (and, for
   nodes and catalogs, its hidden `_meta` sheet) documents every field: key, type, required
   flag and allowed values. Read it to learn the fields.
2. **Map the data.** Read the user's source yourself. Match each source column to a template
   field. Ask the user instead of guessing when a value has no clear match.
3. **Fill it.** Call the generate tool again with `rows` set to the mapped data (see the entity
   reference for the shape). It returns a short-lived `download_url` and `sha256`; if the
   organization's network blocks the link's domain, call again with `inline=True` to get
   `content_base64`.
4. **Check it.** For observations and catalog entries, validate the generated file with the
   server's dry run: call `request_upload_url`, upload the exact file with
   `curl -X PUT --upload-file <file.xlsx> '<upload_url>'` (no other headers, never re-save it),
   then call `validate_observation_bulk_excel` or `validate_catalog_bulk_excel` with the
   `upload_id` (and the same `date_format` / `locale` as the template). Fix every `error` row,
   regenerate and validate again; mention warnings to the user. If the upload fails, the
   organization's network may block the link's domain (Settings > Capabilities > code execution >
   additional allowed domains): say so and fall back to checking against the rules in the entity
   reference. Parcels (nodes) have no dry run: use the reference rules, and show the user the rows before importing.
5. **Hand over** the file in `<outputs>`, with a short summary: rows mapped,
   assumptions made, source values you could not map, warnings, and the dry run's counts
   (to create, already stored, to update).
6. **Import, only if the user asks.** For observations and catalog entries with a clean dry run,
   ask whether to import now or upload it themselves in the app. On a yes, call
   `import_observation_bulk_excel` or `import_catalog_bulk_excel` with the same `upload_id` and
   the same arguments as the validation. Rows that would replace a stored record
   (`update_keys` for observations, `overwrite_names` for catalogs) are only passed when the user
   confirmed each of them; otherwise leave them out. The import re-checks the file and refuses if
   anything has an error; the upload is consumed, so upload again for a second attempt. Report
   the created/updated counts and any row errors. Parcels are imported with `import_node_bulk_excel`, only after the user agreed to the rows you showed them.

## Where the output goes

`<outputs>` is `/mnt/user-data/outputs` when that directory exists (claude.ai's sandbox, where it
is what reaches the user as an attachment). Anywhere else (Claude Code, a local checkout) use
the current working directory, and tell the user the full path of the file.

## Rules

- Never invent a value to satisfy a required column; ask.
- Do not rename headers, reorder columns or delete sheets, hidden ones included.
- Dates, numbers and list values follow the formats in the entity reference.
- Land use (`luluc`) rows carry a `conversion_id` label that chains rows of one piece of land or keeps pieces apart: read its section in `references/observations.md` before filling it.
- `tenant_id` is never something you pass: the server resolves it from the user's login.
- Validation never writes anything; importing does, so never import without the user's yes. For nodes, you cannot know what is already stored: whether
  a row will create or update a record is decided by the app at upload time.
