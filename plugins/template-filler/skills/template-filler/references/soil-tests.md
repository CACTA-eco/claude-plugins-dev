# Soil analyses (library of sampling points)

One row per **reading**: a sampling point's analysis for one year. A point with three years has
three rows that repeat its `point_name`, `lat`, `lng` and `parcels`. Load the lotes first: the
`parcels` column assigns each point to existing lotes and a name that does not exist is an error.

Tools: `generate_soil_test_bulk_excel` (blank or with `rows`), `request_upload_url` + upload,
`validate_soil_test_bulk_excel(upload_id)`, then, with the user's yes,
`import_soil_test_bulk_excel(upload_id, update_keys)`.

## Fields

Rows use the keys below. The file's headers are the keys too, or the user's language if you pass a `locale`; a file downloaded from the app (any of its three languages) is read as it is.

| Key | Meaning |
|---|---|
| `point_name` | Name of the point, unique in the library |
| `lat`, `lng` | The point's coordinates, decimal point |
| `parcels` | Lotes the point applies to, separated by `;`: `Lote` or, when the name repeats across campos, `Campo > Lote` |
| `year` | Year of the analysis (integer), required |
| `ph`, `organic_carbon_pct`, `som_pct`, `n_total_ppm`, `p_ppm`, `cic_cmol_kg`, `sand_pct`, `silt_pct`, `clay_pct`, `coarse_pct`, `bulk_density` | Numbers with a decimal point |
| `soil_test_humidity_type`, `texture_usda`, `soil_taxonomy` | Code from the template's list |

For calculations a reading needs `ph`, `som_pct`, `n_total_ppm`, `p_ppm`, `cic_cmol_kg`,
`sand_pct`, `silt_pct`, `clay_pct`, `texture_usda` and `bulk_density`; a missing one is a warning.

## What to check

Errors: a `parcels` name that does not exist or is ambiguous, a missing `year`, a number with a
decimal comma, a code outside its list. The dry run reports each row as `create` (new reading),
`existing` (that point and year is stored; `changes` lists what differs) or `error`.

A stored reading is only replaced when you pass its `key` in `update_keys`, and only for the
ones the user confirmed. Blank cells never erase a stored value.
