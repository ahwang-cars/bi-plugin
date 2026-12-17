# standardize-names

Name or review Redshift tables, views, and stored procedures against the Cars BI naming standard: a `dim_`, `fct_`, `agg_`, `bridge_`, or `stg_` prefix, a singular business-term entity (`customer`, not `account`), a `_daily` / `_monthly` / `_current` / `_hist` grain suffix (none for reference tables or one-row-per-event facts), and `_vw` on every view. Reference tables are `dim_` with no grain, never `_lookup`. A `bridge_` carries only its two keys plus history columns and an optional weight. Procedures are `sp_<verb>_<table>`.

The skill reports a mapping of current or draft names to standard names, with the rule behind each and the readers whose SQL changes. It renames nothing in Redshift.

## Install

```
/plugin marketplace add ahwang-cars/bi-plugin
/plugin install standardize-names@bi-plugin
```

## What you need already

This plugin has no credentials of its own. A Redshift MCP lets the skill check the target schema for name collisions; without one it still produces the mapping.

## What you get

| Surface | Type | Purpose |
|---|---|---|
| `standardize-names` | Skill | Classify each object, name it from the standard, check the schema, and report the mapping. |

The skill fires when you create or rename Redshift objects, draft a pipeline or DE ticket that adds tables or views, or ask whether a name follows the standard.
