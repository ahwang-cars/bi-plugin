---
name: standardize-names
description: Name or review Redshift tables, views, and stored procedures against the Cars BI naming standard. Use when creating a new object in bi_vw or sandbox, drafting a DE ticket or pipeline that introduces tables or views, renaming objects, or when the user asks whether a name follows the standard.
---

# Standardize Redshift object names

Every BI-owned table, view, and stored procedure gets one name built from the same parts, in this order:

```
<prefix>_<entity>[_<qualifier>]_<grain>[_vw]
```

`bi_vw` is the reference schema. Its `dim_customer`, `fct_dealer_value_monthly`, and `agg_connection_daily` already follow the prefix and grain rules. `fct_lead` is a pre-standard prototype; don't copy its name.

## Parts

### Prefix: what the object is

| Prefix | Use for | Example |
|---|---|---|
| `stg_` | A copy of source data, landed for later steps. Salesforce sources add `sf_`. | `stg_sf_user_daily` |
| `dim_` | Describes an entity: who, what, where. Attributes, no measures. Includes mappings of an entity to people over time. | `dim_sales_seat_hist` |
| `fct_` | An event or measurement with numbers to sum. | `fct_sales_activity` |
| `agg_` | A pre-aggregated rollup of a fact. | `agg_connection_daily` |
| `bridge_` | A many-to-many link between two keys. Carries only the two keys, plus history columns (effective dates, current flag) and an optional allocation weight. | `bridge_customer_sales_territory_hist` |

Small reference tables are `dim_` tables with no grain: `dim_sales_goal_exclusion`. Don't use a `_lookup` suffix; existing `*_lookup` objects in `bi_vw` keep their names until rebuilt. Hand-entered input tables take no prefix: `sales_assignment_correction`, `wfm_oem_inputs`.

When staging lives in DE's `stage` schema, follow DE's naming there; `stg_` applies to staging tables in BI schemas.

### Choosing dim, fct, or bridge

1. The table has numbers people sum or average → `fct_` (or `agg_` when it is a rollup of one).
2. The table answers "who or what is this, as of when" and gets joined to facts → `dim_`. A daily or monthly snapshot of assignments is still a `dim_`.
3. Each key appears many times, linked to many of another key, with nothing else on the row but history columns and an allocation weight → `bridge_`. A `dim_` name here would invite a join on one key alone, which multiplies rows. Effective dates don't make it a `dim_`: a bridge with type 2 history takes `_hist`, like any other table. Descriptive attributes (names, alternate IDs such as `salesforce_account_id`) belong on the dimensions the bridge links, not on the bridge.

### Entity: what it is about

- Singular, snake_case: `sales_assignment`, not `sales_assignments`.
- The business term users already say: `sales_assignment`, matching the *Current Sales Assignments* datasource.
- One stem for one thing across every grain. The daily, monthly, and current versions of account assignments are all `sales_assignment_*`.
- Related tables share a leading word so they sort together: `dim_sales_assignment_*`, `dim_sales_seat_*`.
- A dealer customer is `customer` in object names, matching `dim_customer`, even where Salesforce and users say "account": `bridge_customer_sales_territory_hist`, not `bridge_account_territory_*`.

### Grain: one row per what period

| Suffix | Grain |
|---|---|
| `_daily` | One row, or one partition, per day |
| `_monthly` | One row per month |
| `_current` | The latest state only |
| `_hist` | One row per unbroken stretch, with `effective_start_date` and `effective_end_date` (type 2 history) |

A table that keeps history as effective start and end dates takes `_hist`, not a period suffix: `dim_sales_seat_hist`. Its rows are stretches, not days or months.

Leave the grain off in two cases: the object has no time dimension, as with reference tables and corrections; or it is a fact with one row per event, such as `fct_sales_activity` (one row per Salesforce activity). An event fact's description names the event. Don't add `_daily` to an event fact even if it loads one day at a time: readers take `_daily` to mean one row per day. `_daily` names the row grain, not the refresh schedule: a sheet reloaded every day that keeps only its latest copy is `stg_assignment_corrections_sheet`.

### `_vw`: views

Every view ends in `_vw`, after the grain: `dim_sales_assignment_current_vw`. Tables carry no type suffix. Changing an object between table and view changes its name, so downstream SQL learns about it.

An object stays a view only if its Tableau extract refreshes in under 10 minutes and a typical Omni query on it returns in under 5 seconds. Otherwise it becomes a table loaded nightly and drops the `_vw`. Measure both on real data before release; don't assume either one.

### Stored procedures

`sp_<verb>_<table it writes>`. One procedure writes one table.

| Verb | Meaning | Example |
|---|---|---|
| `load` | Replace one day of a daily table, or merge one day's changes into a `_hist` table | `sp_load_dim_sales_seat_hist` |
| `build` | Rebuild one period of a monthly table | `sp_build_dim_sales_assignment_role_monthly` |

## Workflow

1. **List** every object being created or renamed, with its grain and whether it is a table, view, or procedure.
2. **Classify** each object with the dim/fct/bridge rules above.
3. **Name** each one from its parts.
4. **Check** the target schema for collisions and near-duplicates with the Redshift MCP (`list_tables` on the schema, or `information_schema.tables`).
5. **Report** a mapping table: current or draft name, standard name, and the rule that decided it. Say who reads each renamed object (Tableau custom SQL, Omni topics, other views), because their SQL changes with the name.

Done when every object in scope has a standard name, a stated reason, and a known set of readers.

Existing objects keep their names until they are rebuilt. When one is replaced, the replacement takes the standard name and its readers move to it.

## Example

Historical assignments pipeline (`bi_vw_sales_assignment_pipeline.sql`, generated by `generate_bi_vw_pipeline_sql.py` in `~/Documents/Data Modeling/Territory/historical-assignments/`):

| Object | Standard name | Why |
|---|---|---|
| Sales reps, latest name and email | `dim_sales_user` | Type 1, no time dimension, so no grain |
| Customer-to-territory link, with type 2 history | `bridge_customer_sales_territory_hist` | Many customers to many territories; only the two keys plus effective dates, so `bridge_` with `_hist` |
| Seat holders over time | `dim_sales_seat_hist` | Who holds each seat; type 2, one row per holder stretch |
| Account assignments by month, by role | `dim_sales_assignment_role_monthly` | Table; one row per month, customer and role |
| Account assignments by month, wide | `dim_sales_assignment_monthly_vw` | View over the role table and the frozen snapshots; was `historical_assignments`, and "historical" restates the grain |
| Account assignments today, as a view | `dim_sales_assignment_current_vw` | Same stem, `_current` grain, view |
| Goal-exclusion list | `dim_sales_goal_exclusion` | Small reference table: `dim_`, no grain |
| Seat procedure | `sp_load_dim_sales_seat_hist` | Merges one day's changes into one `_hist` table |
| Monthly role procedure | `sp_build_dim_sales_assignment_role_monthly` | Rebuilds one month of one table |
