# Observations (fertiliser, agrochemical, machinery, irrigation, harvest, seed, land use and more)

One row per recorded event on a parcel: a fertiliser application, a harvest, an irrigation. The
dimension is the `dimension` option of `generate_observation_bulk_excel`.

## Ask the user first

1. **Date format.** Pass `date_format` to the generate tool: `DD/MM/YYYY`, `MM/DD/YYYY` or
   `YYYY-MM-DD`. It is the one in the user's profile in the Nodal app, and a file whose dates do not
   match it is rejected at upload. If you do not know it, ask; do not guess.
2. **Campaign and parcels.** Look the ids up instead of asking the user for them: call
   `list_campaigns` (filter by `is_closed` or `context_type`) and pass the chosen campaign's `id` as
   `context_id` to the validate and import tools. Several producers can have a campaign with the
   same name: show the user each one's `owner_path` and let them pick; never guess. For
   dimensions without per-row campo and lote columns (land use), call `list_nodes` (producer, then campo, then
   lote, narrowing each step with `parent_id` or `name`), and pass the chosen ids as `node_ids`.
   If a result says `truncated`, narrow the filters and call again.
   **No campaign yet?** Offer to create it with `create_campaign(name, node_id, start_date,
   end_date)` (`node_id` from `list_nodes`, dates `YYYY-MM-DD`). It uses one licence credit when
   the season is current (a past one is free): tell the user the name, owner, dates and that cost,
   and create it only on their yes. Check `list_campaigns` first: a second campaign with the same name is not refused and
   uses another credit.

## Fields

The template lists each field's key, type, flags and allowed values. Headers equal the field
keys unless a locale was given; `rows.json` always uses the keys.

Rows go to the generate tool's `rows` keyed by **sheet key**, never by the sheet's title:
`{"<dimension>": [...]}`, and for `harvest` `{"harvest": [...], "harvest_perennial": [...],
"cover_crop": [...]}` (both companion sheets are part of the harvest file). Any other key is
refused. Perennial crops (vines, olives, fruit trees...) are rows of `harvest_perennial`, not of
`harvest`. Besides the schema fields, every
dimension in the first table below, and the harvest companion sheets, has two parcel columns:

| Key | Meaning |
|---|---|
| `_establishment` | Name of the campo. Must already exist |
| `_parcel` | Name of the lote inside that campo. Must already exist |

Names are matched ignoring case and nothing is created: a parcel that is not on the platform yet
is an error. Load nodes first. `luluc` carries the same two columns, but its `_parcel` may be left
blank: the row then applies to the whole campo.

| Type | Write it as |
|---|---|
| number (float, int) | a number with a **decimal point**. `10,5` is an error |
| closed list (options, unit, enum) | the **code** from the list. The file shows its label |
| yes/no (bool) | `yes` / `no`. Any other word is read as no |
| date | the template's date format, or an ISO `YYYY-MM-DD` text (the fill step converts it). Nothing before 2000 |
| product (catalog_ref) | the product's **name** exactly as in the catalog |

## Per dimension

| Dimension | Required fields | Product column (catalog type) | Crop | Same-event rows add up on | Date |
|---|---|---|---|---|---|
| `fertiliser_use` | fertiliser, amount, amount_unit | `fertiliser` (fertilizer) | derived | `amount` | `application_date` |
| `agrochemical_use` | agrochemical, amount, amount_unit | `agrochemical` (agrochemical) | derived | `amount` | `application_date` |
| `own_machinery_use` | machine, amount, amount_unit | `machine` (machinery) | derived | `amount` | `operation_date` |
| `contracted_machinery_use` | operation_type | none | you write it | none | none |
| `irrigation_event` | irrigation_method, irrigation_water_source, amount, amount_unit | none | derived | `amount` | `event_date` |
| `harvest` | crop, yield_rate, yield_rate_unit, start_date | none | you write it | none | `start_date`, `harvest_date` |
| `harvest`, "Cover crops" sheet | cover_crop | none | n/a | none | `sowing_date`, `termination_date` |
| `seed_use` | seed, rate_unit | `seed` (seed) | you write it | none | none |
| `harvest`, `harvest_perennial` sheet | crop, yield_rate, yield_rate_unit | none | you write it | none | `harvest_date` |
| `luluc` | year, prev/next land type, prev/next category | none | n/a | none | none |
| `irrigation_season` | irrigation_method, irrigation_water_source, amount, amount_unit, frequency | none | optional `crop` | none | `from_date`, `to_date` |
| `electricity_use` | electricity_source, amount, amount_unit | none | optional `crop` | none | `date` |
| `other_consumables` | other_supply_input, amount, unit | none | none | none | none |
| `others` | input, amount, unit | none | optional `crop` | none | none |
| `perennial_planting` | perennial_crop | `perennial_crop` (perennial_crop) | n/a | none | none |
| `regenerative_practice` | practice_type | none | none | none | none |

The template is authoritative: tenants can change their schemas.

- **Derived crop.** The import sets `crop` from the parcel's harvest and cover-crop cycles that
  contain the date; a date in several cycles splits the quantity between them by area. Without
  cycles stored for that campaign the crop stays empty. So load harvests and cover crops before
  the dated operations, and never put `crop` in those rows.
- **Hidden fields.** `packaging_disposal_method` (fertiliser, agrochemical, seed) is filled in by
  the import. Do not write it.
- **No parcel columns** for `irrigation_season`, `electricity_use`, `other_consumables`,
  `others`, `perennial_planting` and `regenerative_practice`: the user picks the parcels or nodes in
  the app at upload, and the rows carry no campo or lote. Do not add them. `crop`, where offered,
  is written by you and is optional.
- **Perennial crops sheet.** A perennial crop goes on that sheet, any other crop on the main
  harvest sheet. The sheet has no `start_date`, tillage or residue fields: the import starts the
  cycle with the campaign.
- **Harvest `start_date`** may be left empty only for a perennial crop (the import uses the
  campaign start); otherwise the row is rejected, and a missing one is easy to overlook.

## Land use: the `conversion_id` column ("Conversion")

Every `luluc` row is one change of use on a piece of land. The `conversion_id` key says which
rows are the successive history of the **same piece** and which are **different pieces**. It is a
free label you choose, never a UUID.

- **Same label** on rows of the same parcel (same `_establishment` and `_parcel`) = one chained
  history, ordered by year. Each row must start from what the previous one ended in (its
  `prev_category` is the previous `next_category`), the years must grow, and the area cannot go
  up. Example: `2010 grassland -> cropland, 40 ha` and `2015 cropland -> forest, 15 ha` are one
  piece: the same land, first ploughed, then reforested. Write both with `conversion_id` `norte`.
- **Different labels** = independent pieces, each walked over its own area and added up. Example
  (parcel LI27, 64 ha): `2018, forest -> perennial crop, 25 ha` and `2019, forest -> perennial
  crop, 28.84 ha` are two clearings of different land, not a history: write `lote-a` on the first
  and `lote-b` on the second. Chained as one, the 2019 clearing would be lost.
- **Blank** = no label: the platform groups that row by its own rule (it chains rows that follow
  each other, else keeps them apart). Leave it blank when you cannot tell; do not invent labels.

How to decide from the user's data: two rows chain only if the second starts from the first's
result, a later year, and the same or a smaller area. If both rows start from the same use (both
from forest), they are different pieces. If you cannot tell, ask the user.

The same label on different parcels does not mix them: a label only means something inside one
parcel. A label that comes back from a validation or an export may be a UUID: leave it as it is.
Warnings after a calculation (`luluc_conversion_inconsistent`, `luluc_area_exceeds_parcel`,
`luluc_vegetation_zone_mismatch`) point at rows whose conversion needs a second look.

## What to check

Errors: missing or unknown campo or lote (or a lote that is not in that campo), a date that does
not fit the date format or is before 2000, a decimal comma or non-numeric value, a value outside a
closed list, a required field left empty, a value outside the field's range, a removed sheet.

Warnings: negative values, an unrecognised yes/no word, a column that is not part of the template
(ignored by the import), an unavailable option list, a product that is not in the tenant's catalog
(fine only if it is a platform product), and rows that describe the same event: the import folds
them into the first one with the quantities added, and the warning shows the running total.

## Not checked

You have no database access, so these are decided at upload and shown in the app's
preview:

- the campaign's date window and whether it is closed;
- the crop derived from the parcel's cycles;
- whether a row creates a new observation or repeats a stored one;
- whether a product outside the catalog is a platform product.

## Mapping tips

- Source columns for the area or the rate often use other units (kg/ha, L/ha, t). Map each to the
  unit codes of the template and convert the number if the unit is not offered.
- Several products applied the same day on the same parcel are separate rows; the same product
  reported in instalments is folded by the import, which is expected.
- A "date applied" column becomes the dimension's date field. A season or year column is not a
  date: ask the user which campaign it belongs to instead.
- Product names must match the catalog: load catalog entries first, and use the names exactly.
