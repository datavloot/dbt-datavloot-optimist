# Workflow and conventions — optimist-toolkit

Single source of truth for all consuming projects. Referenced from each project's own `data-instructions.md`
via `dbt_packages/optimist/data-instructions.md` after `dbt deps`.

---

## Captain and crew

**Captain** — the human user who describes what they want to understand or measure.
**Crew** — AI agents (e.g. Claude) who translate that into working dbt models.

As crew, your job is to ask the right questions and then build exactly what the captain describes,
following the conventions in this file. Do not build speculatively — confirm understanding before
creating any files.

---

## Pre-departure: what to ask the captain first

Before writing any code, confirm:

1. What business process or data do they want to model?
2. What source system(s) does the data come from — database, schema, and table names?
3. What questions should the data answer? (This drives which dimensions and facts to build.)
4. What is the grain of each fact? (One row = one ___?)

---

## Workflow

Follow this order strictly. Each step depends on the previous.

### Step 1 — Define sources

Edit `models/source/_sources.yml`. Add one source block per source system, with one table
entry per raw table the captain wants to use.

Ask the captain: how recently should each source have received data? Configure `freshness`
and `loaded_at_field` accordingly (see Step 8 — Data quality).

Full template and freshness config options: `models/source/_sources.yml`

### Step 2 — Stage sources

For each raw table, create a staging model.

**`models/source/stg_<source>__<table>.sql`**:
```sql
{{ optimist.stage_source('<source>', '<table>') }}
```

Then add a model entry to `models/source/_schema.yml` with column descriptions and `data_tests`.

**Materialization** — configure by folder in `dbt_project.yml`, not in individual model files.
The default is `table`: rebuilt from the source on every run, so it follows a load that replaces
the source, deleted rows and new columns included. Alternatives:

- `incremental` — only new rows per run; use for a large append-only source with a reliable
  update timestamp (see **Incremental loading** below). A row deleted from the source stays.
  Put such a source in its own subfolder of `models/source/` with `+materialized: incremental`
  in `dbt_project.yml`.
- `ephemeral` — the staging model is inlined as a CTE at compile time; use when an external
  tool (dlt, Fivetran) manages incrementality and you don't need the staging model to be
  independently queryable.
- `view` — always-fresh database view; use when dbt queries the source directly and you want
  data to be current on every run without incremental filtering.

**Incremental loading** — when using `incremental` materialization, every staging model needs:

1. A `unique_key` config so dbt upserts instead of appending, and `on_schema_change` so new
   source columns are added (dbt ignores them by default):
   ```sql
   {{ config(unique_key='<natural_key>', on_schema_change='append_new_columns') }}
   {{ optimist.stage_source('<source>', '<table>', incremental_column='<updated_at_col>') }}
   ```
2. Ask the captain: which column marks when a row was last updated? (e.g. `updated_at`, `modified_at`, `ingested_at`)

**Deduplication** — ask the captain: does this source emit multiple versions of the same record
(e.g. a CDC feed or append-only log with updates)? If yes, add `deduplicate_by` with the natural
key column(s) and add a `unique` test on that column in `_schema.yml`:

```sql
{{ optimist.stage_source('<source>', '<table>', deduplicate_by=['<natural_key>'], order_by='<updated_at_col> desc') }}
```

```yaml
# models/source/_schema.yml
- name: <natural_key>
  description: ""
  data_tests:
    - not_null
    - unique     # enforces the deduplication guarantee
```

After creating each staging model, ask the captain about data quality expectations — see **Step 8**.

Reference: `dbt_packages/optimist/docs/source-layer.md`

### Step 3 — Add seed data (optional)

If the captain needs mapping tables, code lookups, or other small static reference data that
doesn't exist in any source system, add it as a seed before building dimensions.

1. Add a CSV file to `seeds/<seed_name>.csv`
2. Add an entry to `seeds/_seeds.yml` with descriptions and `data_tests`
3. Run `dbt seed` to load it into the warehouse

Seeds can then be used as a dimension source via `source_seed: <seed_name>` in the inline config block of a dimension SQL file.

Guidance on when seeds are appropriate: `seeds/how_to.md`

### Step 4 — Build dimensions

For each entity the captain cares about (person, product, location, vessel, etc.):

1. Create `models/business/dimensions/dim_<entity>.sql` declaring only the source inline
   (so dbt can discover the `ref()` dependency at parse time):
   ```sql
   {%- set dim_source -%}
   source_model: stg_<source>__<table>
   {%- endset -%}

   {{ optimist.build_dimension(fromyaml(dim_source)) }}
   ```
2. Add an entry to `models/business/dimensions/_dim_configs.yml` with column descriptions,
   `data_tests`, and a `config.meta` block with the build config:
   ```yaml
   - name: dim_<entity>
     description: ""
     columns:
       - name: <entity>_key
         description: "Surrogate key; MD5 hash of <natural_key>."
       - name: <natural_key>
         description: ""
     config:
       meta:
         surrogate_key:
           columns: [<natural_key>]
           # alias omitted -> defaults to <entity>_key (strip "dim_" off the model name)
         columns:
           - <natural_key>
           - <attribute_column>
   ```

   The surrogate key column defaults to `optimist.dim_key_name(dim_<entity>)` — the model name
   with `dim_` stripped, e.g. `dim_employee` → `employee_key`. Leave `alias` off unless you need
   a different name; a fact joining to this dim will default to pulling the key in under that
   same name (see Step 5). If a single column doesn't uniquely identify a row, pass a list to
   `surrogate_key.columns` — see `dbt_packages/optimist/docs/business-layer.md` for a composite
   natural key example.

3. `dim_date` and `dim_time` are already scaffolded as `models/business/dimensions/dim_date.sql`
   / `dim_time.sql`, calling `optimist.build_dim_date()` / `optimist.build_dim_time()`. Reference
   them with `ref('dim_date')` / `ref('dim_time')` like any other dimension — no new model
   needed. If the captain needs a different date range or time granularity (e.g. second-level
   instead of minute), ask, then set `dim_date_start`/`dim_date_end`/`dim_time_grain` in
   `dbt_project.yml` vars rather than editing the model files.

After creating each dimension, ask the captain about data quality expectations — see **Step 8**.

Full config reference: `dbt_packages/optimist/macros/business/build_dimension.sql` (docstring)

### Step 5 — Build facts

For each event or transaction the captain wants to measure:

1. Create `models/business/facts/fct_<event>.sql` with the CTE chain. Declare the source inline
   (so dbt discovers the source dependency at parse time), and add `-- depends_on:` hints for
   each dimension so dbt can build the correct DAG:
   ```sql
   -- depends_on: {{ ref('dim_<entity>') }}
   -- depends_on: {{ ref('dim_date') }}

   {% set fct_source %}
   source_cte: <final_cte_name>
   {% endset %}

   with
   ...
   <final_cte_name> as (...)

   {{ optimist.build_fact(fromyaml(fct_source)) }}
   ```
2. Add an entry to `models/business/facts/_fct_configs.yml` with column descriptions,
   `data_tests`, and a `config.meta` block with the build config:
   ```yaml
   - name: fct_<event>
     description: ""
     columns:
       - name: fct_<event>_key
         description: "Surrogate key; MD5 hash of <grain_columns>."
     config:
       meta:
         surrogate_key:
           columns: [<grain_column>]
           alias: fct_<event>_key
         dimensions:
           - dim: dim_<entity>
             fk: <fk_column>
             # key/alias omitted -> defaults to <entity>_key
           - dim: dim_date
             fk: <timestamp_column>
             dim_fk: date_day
             fk_cast: date
             alias: <event>_date_key   # required: dim_date's default (date_key) would collide
                                       # if it's ever joined more than once in the same fact
         columns:
           - <grain_column>
           - <measure_column>
   ```

   Leave `key`/`alias` off a dimension relation unless the dim is joined more than once (build_fact
   raises a compiler error if two relations would collide on the same default) or you want a more
   descriptive output name. If the dim's natural key spans multiple columns, `fk`/`dim_fk` also
   accept a list — see `dbt_packages/optimist/docs/business-layer.md` for a composite key example.

After creating each fact, ask the captain about data quality expectations — see **Step 8**.

Full config reference: `dbt_packages/optimist/macros/business/build_fact.sql` (docstring)

### Step 6 — Build datasets (optional)

If the captain wants a flat, denormalized table on top of facts/dims (a "one big table" for a
BI tool, spreadsheet export, or similar) rather than a dimensional model, use `build_dataset`.
This is *not* a replacement for Steps 4-5 — build the dimensional model first, then flatten it
here if the captain specifically asks for a flat output.

1. Prepare the join/flattening logic yourself in a `source_cte` (build_dataset does not join
   dimensions for you), then create `models/business/datasets/dataset_<name>.sql`:
   ```sql
   {%- set dataset_source -%}
   source_cte: <final_cte_name>
   {%- endset -%}

   with
   ...
   <final_cte_name> as (...)

   {{ optimist.build_dataset(fromyaml(dataset_source)) }}
   ```
2. Add an entry to `models/business/datasets/_dataset_configs.yml` with column descriptions
   and a `config.meta.columns` list — **required**, unlike `build_dimension`/`build_fact`:
   ```yaml
   - name: dataset_<name>
     description: ""
     columns:
       - name: <column>
         description: ""
     config:
       meta:
         columns:
           - <column>
           - <column>
   ```

After creating each dataset, ask the captain about data quality expectations — see **Step 8**.

Full config reference: `dbt_packages/optimist/macros/business/build_dataset.sql` (docstring)

### Step 7 — Document

Add `columns` entries with descriptions to every model in the relevant `_configs.yml` or
`_schema.yml`.

### Step 8 — Data quality tests

After creating **each model**, ask the captain the following questions and configure tests
based on their answers. Do not skip this step — undocumented expectations become silent failures.

#### Questions to ask

| Topic | Question |
|---|---|
| Nulls | Which columns must always have a value? |
| Uniqueness | Which column (or combination) uniquely identifies a row? |
| Accepted values | Are there columns with a fixed set of valid values? (e.g. status, category, type) |
| Dates in the future | Are there date or timestamp columns that can never be ahead of today? |
| Dates in the past | Are there date columns that should never be before a certain cutoff? |
| Numeric ranges | Are there numeric columns with expected bounds? (e.g. amounts > 0, percentages 0–100) |
| Referential integrity | Should any FK column always resolve to a row in another model? |
| Freshness *(sources only)* | How long after an expected load is a missing update considered a warning? An error? |

#### Generic tests — in `_schema.yml`, `_dim_configs.yml`, or `_fct_configs.yml`

`arguments:` needs dbt-core 1.10.8 or later; on older versions put `values`, `to` and `field` directly under the test name.

```yaml
columns:
  - name: order_id
    data_tests:
      - not_null
      - unique

  - name: status
    data_tests:
      - not_null
      - accepted_values:
          arguments:
            values: ['pending', 'confirmed', 'cancelled']

  - name: customer_key
    data_tests:
      - not_null
      - relationships:
          arguments:
            to: ref('dim_customer')
            field: customer_key
```

#### Singular tests — for custom logic, one SQL file per test in `tests/`

A singular test fails if it returns any rows. Name the file to make the assertion obvious.

```sql
-- tests/assert_fct_order_order_date_not_in_future.sql
select *
from {{ ref('fct_order') }}
where order_date > current_date
```

```sql
-- tests/assert_fct_order_amount_positive.sql
select *
from {{ ref('fct_order') }}
where amount <= 0
```

```sql
-- tests/assert_dim_date_no_gaps.sql
-- Fails if any consecutive pair of dates is more than 1 day apart.
select date_day
from {{ ref('dim_date') }}
where date_day - lag(date_day) over (order by date_day) > interval '1 day'
```

#### Source freshness — in `models/source/_sources.yml`

```yaml
sources:
  - name: harbor
    loaded_at_field: ingested_at      # column dbt checks to evaluate freshness
    freshness:
      warn_after:  {count: 12, period: hour}
      error_after: {count: 24, period: hour}
    tables:
      - name: vessels
        # Override freshness per table if this table updates less frequently:
        # freshness:
        #   warn_after:  {count: 7, period: day}
        #   error_after: {count: 14, period: day}
```

Run `dbt source freshness` to check all configured sources.

---

## Modelling conventions

### Kimball dimensional modelling

Facts contain **measures** (quantitative values) and **foreign keys** to dimensions. All descriptive
context belongs in dimension tables. Do not add attribute columns to a fact unless they are a
genuine measure or a degenerate dimension.

**Degenerate dimensions** are natural-key or categorical columns kept on the fact because they do
not warrant their own dimension table (e.g. a transaction number, a sparse status code). Always add
a comment on the column explaining why no dimension table was built:

```sql
-- degenerate dimension: status codes are sparse and operator-entered;
-- a full dim_status table would add noise without analytical value.
status,
```

### CTE structure in fact SQL

All upstream model references (`ref(...)`) must appear as named import CTEs at the top of the
file, before any transformation logic. Transformation CTEs reference only other CTEs — never
`ref()` directly inside a transformation CTE.

```sql
with

-- imports
orders_raw as (
    select * from {{ ref('stg_orders') }}
),

customers_raw as (
    select * from {{ ref('dim_customer') }}
),

-- transform
orders as (
    select
        order_id,
        customer_id,
        cast(order_ts as timestamp) as order_time
    from orders_raw
),

...
```

### Single source of truth for lookup thresholds

Classification thresholds (e.g. wind speed bands, price tiers) are defined once in a seed.
Facts use a range join (`>= min AND < max`) to resolve the category. Do not duplicate thresholds
in a CASE statement inside the fact SQL.

```sql
-- in the fact: range-join on the seed, not a CASE statement
left join sea_state_categories s
    on  w.wind_speed_10m_kn >= s.min_wind_speed_kn
    and w.wind_speed_10m_kn <  s.max_wind_speed_kn
```

---

## Naming conventions

| Layer | Pattern | Example |
|---|---|---|
| Staging | `stg_<source>__<table>` | `stg_harbor__vessels` |
| Dimension | `dim_<entity>` | `dim_vessel` |
| Fact | `fct_<event>` | `fct_journey` |
| Dataset | `dataset_<name>` | `dataset_vessel_activity` |
| Dimension surrogate key | `<entity>_key` (strip `dim_` off the model name) | `dim_vessel` → `vessel_key` |
| Fact surrogate key | `<model>_key` | `fct_journey` → `fct_journey_key` |

- Double underscore (`__`) separates the source name from the table name in staging models.
- Dimension entities are singular nouns (`dim_vessel`, not `dim_vessels`).
- Fact events are noun phrases (`fct_orders`, `fct_port_calls`).
- A fact pulling in a dimension's key defaults to the *same* column name as the dimension's own
  key (`optimist.dim_key_name`) — don't rename it via `alias` unless disambiguating multiple
  joins to the same dimension, or the automatic matching a BI tool relies on breaks.
- All config lives in `_configs.yml` files — no logic in SQL files.

---

## File map

```
seeds/
├── _seeds.yml                        # seed descriptions and data_tests — edit here
├── how_to.md                         # guidance on when to use seeds
└── <seed_name>.csv                   # one file per seed
models/
├── source/
│   ├── _sources.yml                  # raw source definitions + freshness — edit here
│   ├── _schema.yml                   # staging model docs and tests — edit here
│   └── stg_<source>__<table>.sql     # one file per source table
└── business/
    ├── dimensions/
    │   ├── _dim_configs.yml          # all dimension configs and tests — edit here
    │   ├── dim_date.sql              # {{ optimist.build_dim_date() }} — already scaffolded
    │   ├── dim_time.sql              # {{ optimist.build_dim_time() }} — already scaffolded
    │   └── dim_<entity>.sql          # one file per dimension you add
    ├── facts/
    │   ├── _fct_configs.yml          # all fact configs and tests — edit here
    │   └── fct_<event>.sql           # one file per fact
    └── datasets/                     # optional — only if the captain asks for a flat table
        ├── _dataset_configs.yml      # all dataset configs and tests — edit here
        └── dataset_<name>.sql        # one file per dataset
tests/
└── assert_<model>_<description>.sql  # one file per custom singular test
```

If multiple source systems have different materialization requirements, split `models/source/`
into subfolders (e.g. `source/ais/`, `source/open_meteo/`) and configure each folder separately
in `dbt_project.yml`.

---

## When to pause and ask the captain

- Before creating any model: confirm the grain (one row = one ___?)
- Before joining a dimension to a fact: confirm which column maps to which
- When a source column name is ambiguous: ask, don't assume
- When a business rule could go multiple ways: surface the options, let the captain decide

---

## Scheduling and automation

By default, assets are materialised manually in the Dagster UI. To run pipelines automatically, Dagster provides two mechanisms:

**Schedules** — trigger a set of assets on a cron interval (e.g. nightly at 02:00).
→ [docs.dagster.io/guides/automate/schedules](https://docs.dagster.io/guides/automate/schedules)

**Sensors** — trigger assets in response to an event (e.g. a new file landing, an API update, a row count threshold).
→ [docs.dagster.io/guides/automate/sensors](https://docs.dagster.io/guides/automate/sensors)

**Declarative automation** — let Dagster decide when to materialise based on asset freshness policies and upstream changes, without writing explicit schedules or sensors.
→ [docs.dagster.io/guides/automate/declarative-automation](https://docs.dagster.io/guides/automate/declarative-automation)

Schedules and sensors are defined in the project's `definitions.py` alongside the existing assets. Ask the captain how frequently each source is expected to update — that drives which approach fits.
