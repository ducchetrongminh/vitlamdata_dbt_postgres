# dbt Layers Conventions

This guide covers the dbt DAG layers used in this project — `01_staging`, `02_intermediate`, and `03_mart` — what each layer may contain, how it must be materialized, and which layers it may `ref()`. It follows [dbt Labs' How We Structure Our dbt Projects](https://docs.getdbt.com/best-practices/how-we-structure/1-guide-overview?version=2.0), adapted to this project's folder names. For schemas, PII, contracts and tests, see [Architecture](architecture.md) §4–§6 and §10. For naming rules (file/column/prefix conventions), see [DW Naming Conventions](dw-naming-conventions.md). For dimension/fact table design, see [Dimensional Modeling Standards](dimensional-modeling-standards.md).

## Table of Contents

1. [Layer Overview](#1-layer-overview)
2. [Staging Layer Rules (01_staging)](#2-staging-layer-rules-01_staging)
3. [Intermediate Layer Rules (02_intermediate)](#3-intermediate-layer-rules-02_intermediate)
4. [Mart Layer Rules (03_mart)](#4-mart-layer-rules-03_mart)
5. [Dependency Direction (ref() rules)](#5-dependency-direction-ref-rules)
6. [Snapshots](#6-snapshots)
7. [Column Descriptions](#7-column-descriptions)

---

## 1. Layer Overview

Every model belongs to exactly one layer. Data moves in one direction — source-conformed (shaped by the source system) to business-conformed (shaped by our definitions) — never backward.

| Layer | Folder | Purpose | Default materialization | Prod schema |
|---|---|---|---|---|
| Staging | `01_staging` | One model per source table; light cleanup and PII hashing only | View | `staging` |
| Intermediate | `02_intermediate` | Joins, re-graining, and complex logic between staging and marts | Ephemeral | `intermediate` (only models overridden to view/table) |
| Mart | `03_mart` | Wide, business-defined entities (facts/dimensions) for consumption | Table | `mart_<domain>` |

**Column order** — every layer orders columns per [Dimensional Modeling Standards, Dimension Column Order](dimensional-modeling-standards.md#19-dimension-column-order) for dimension-like models and [Fact Column Order](dimensional-modeling-standards.md#26-fact-column-order) for fact-like models. Staging and intermediate models have no surrogate key, so they start at the natural key. Apply the order in every CTE that lists all of the model's columns; a CTE that uses `select *` or picks only a few columns is exempt.

## 2. Staging Layer Rules (01_staging)

### 2.1 Staging structural constraints
Read each source table in exactly one model, and never join nor aggregate.

- **One model per source table** — every source table is read by exactly one model, using `source()`, or `ref()` to the table's snapshot when it has one ([6](#6-snapshots)). Normally that model is the table's staging model. See [DW Naming Conventions, Staging naming](dw-naming-conventions.md#33-staging-naming) for folder-by-source and file naming.
- **Base model when a table holds several entities** — when one source table stores several business entities (WordPress `wp_posts` holds courses, lessons and enrollments, told apart by `post_type`), the model that reads it is a base model, `base_<source>__<entity>` in `01_staging/<source>/base/`. The base model does the compulsory cleanup of [2.2](#22-compulsory-cleanup-transformations) once for every entity. Each entity then gets its own staging model, which reads the base model, keeps only its entity's rows, and renames columns to that entity.
- **View materialization** — always a view. Switch a model to table only when the view is measurably too slow downstream, and say why in a comment next to its `config()`. Exception: a base model that still holds raw PII, because the staging models on top of it hash it, is `ephemeral`, so raw PII is never stored in a view or table (e.g. `base_wordpress__wp_user`, read by the hashed `stg_wordpress__wp_user` and by `stg_wordpress__wp_instructor`, which keeps only the instructors' public names; `base_wordpress__wp_post`, whose `post_title` is the lead's email for leads).
- **No joins** — staging models must not join other models.
- **No aggregations** — grain must stay identical to the source table; aggregating changes grain and belongs downstream.
- **Tests** — `unique` + `not_null` on the primary key of every staging and base model ([Architecture §10](architecture.md#10-data-quality-and-docs)).

See [dbt Labs: How we structure - Staging](https://docs.getdbt.com/best-practices/how-we-structure/2-staging?version=2.0) for full rationale.

### 2.2 Compulsory cleanup transformations
Every staging model must remove invalid rows, rename to business language, cast to the correct type, and hash PII — before anything downstream sees the data.

#### Definition
Staging-only transformations that turn a raw source table into a clean, business-readable, correctly-typed, PII-free table with no rows removed except invalid/deleted ones.

#### Pros
- Renaming early means every downstream model's SQL reads business-meaningful column names instead of re-translating source jargon in every join
- Casting early means every downstream model can trust column types instead of repeating the same cast
- Filtering invalid/deleted rows once means downstream models never need to repeat that filter

#### Cons
- Adds a fixed cleanup step even for source tables that are already well-named and well-typed
- Renaming decisions made this early are hard to walk back once dozens of downstream models `ref()` the new names

#### Decision
Every staging model must, at minimum: filter out invalid/deleted rows, select only the columns a downstream model uses, rename each one to business language (see [DW Naming Conventions](dw-naming-conventions.md)), cast each one to its correct type, and replace every email, phone, name and address with `hash_pii` ([Architecture §6](architecture.md#6-pii)). Structure as sequential CTEs: `source` → `filtered` → `renamed` → `casted` → `hashed` (only when the table has PII), and end with `select * from <last_cte>`. List only the used business columns in `renamed`: no unused source columns and no dlt metadata columns (`_dlt_load_id`, `_dlt_id`). Add a column to staging when a downstream model first needs it.

```sql
-- Yes: base_wordpress__wp_post.sql — cleanup once, for every post type
with

source as (
    select * from {{ source('wordpress', 'wp_posts') }}
),

filtered as (
    select * from source
    where post_status <> 'trash'
),

renamed as (
    select
        id as wp_post_id,
        post_type as wp_post_type,
        post_title as wp_post_title,
        post_excerpt as wp_post_excerpt,
        post_date_gmt as posted_at
    from filtered
),

casted as (
    select
        cast(wp_post_id as bigint) as wp_post_id,
        wp_post_type,
        wp_post_title,
        wp_post_excerpt,
        cast(posted_at as timestamp) as posted_at
    from renamed
)

select * from casted
```

```sql
-- Yes: stg_wordpress__wp_course.sql — one entity from the base model
with

base as (
    select * from {{ ref('base_wordpress__wp_post') }}
),

filtered as (
    select * from base
    where wp_post_type = 'courses'
),

renamed as (
    select
        wp_post_id as wp_course_id,
        wp_post_title as wp_course_title,
        posted_at as published_at
    from filtered
)

select * from renamed
```

```sql
-- Yes: hashed — the PII column keeps its business name plus a _hash suffix
-- stg_wordpress__user.sql
hashed as (
    select
        user_id,
        {{ hash_pii('user_email') }} as user_email_hash,
        registered_at
    from casted
)
```

### 2.3 Value-level transformations
Apply dimensional modeling's value-level rules at the staging layer, not later — don't restate them here, follow the links.

Continue the CTE chain from the last CTE of 2.2, one CTE per transformation type, in this order:

- **Textual attributes and categorization** — CTE `decoded`:
  - Decode flags/indicators to readable text per [Flags and Indicators as Textual Attributes](dimensional-modeling-standards.md#14-flags-and-indicators-as-textual-attributes).
  - Resolve embedded-meaning attributes per [Attributes with Embedded Meaning](dimensional-modeling-standards.md#15-attributes-with-embedded-meaning).
  - Simple `case when` categorization.
- **Null handling** — CTE `null_handled`:
  - Text attributes: null or empty → `'Unknown'`, per [Null Attributes in Dimensions](dimensional-modeling-standards.md#16-null-attributes-in-dimensions).
  - Natural foreign keys: null → `-1` (`'UNKNOWN'` for text keys, `'1900-01-01'` for dates), the natural key of the dimension's unknown row, per [Null Foreign Keys in Fact Tables](dimensional-modeling-standards.md#24-null-foreign-keys-in-fact-tables). Every join and key hash downstream then lands on the unknown row, with no null left to special-case.
  - Measures stay null, per [Null Measures](dimensional-modeling-standards.md#23-null-measures).
- **Derived facts** — CTE `derived` — calculate derived additive facts per [Derived additive facts](dimensional-modeling-standards.md#22-derived-additive-facts).

Postgres has no `select * replace (...)` or `select * except (...)`: list the columns in each CTE.

```sql
-- Yes:
-- stg_crm__customer.sql
decoded as (
    select
        customer_id,
        case gender_code                         -- flags/indicators as text
            when 'M' then 'Male'
            when 'F' then 'Female'
            else 'Unknown'
        end as gender,
        case                                     -- case when categorization
            when age < 18 then 'Under 18'
            when age between 18 and 34 then '18-34'
            when age between 35 and 54 then '35-54'
            else '55+'
        end as age_group,
        membership_tier,
        store_id
    from casted
),

null_handled as (
    select
        customer_id,
        gender,
        age_group,
        coalesce(membership_tier, 'Unknown') as membership_tier,   -- text attribute
        coalesce(store_id, -1) as store_id                         -- natural foreign key: the unknown store
    from decoded
)
```

```sql
-- Yes:
-- stg_shop__sales_line.sql
derived as (
    select
        *,
        gross_amount - discount_amount as net_amount   -- derived additive fact
    from casted
)
```

## 3. Intermediate Layer Rules (02_intermediate)

### 3.1 Intermediate structural constraints
Build the join/transform layer here — ephemeral by default, chainable, and never exposed to BI.

- **Ephemeral materialization** — ephemeral by default. Override to view or table only when justified, e.g. many models reuse it or it is slow to recompute. An overridden model lands in the `intermediate` schema.
- **Folder grouping** — subfolders by business domain, the same domains as the marts (e.g. `02_intermediate/sales/`), each with its own `_int_<domain>__models.yml`.
- **Not exposed to BI/dashboards** — intermediate models are internal plumbing, not a consumption endpoint. `reporter_public` has no grant on `intermediate`.
- **Chaining allowed** — an intermediate model may `ref()` other intermediate models to build a transformation in steps.
- **Many inputs, few outputs** — an intermediate model may read many models. One intermediate model feeding many downstream models is a warning sign: the shared logic probably belongs in staging, or in a mart that the others `ref()`.

See [dbt Labs: Intermediate](https://docs.getdbt.com/best-practices/how-we-structure/3-intermediate?version=2.0) for full rationale.

### 3.2 Typical intermediate transformations
Use the intermediate layer for joins, re-graining, and business-rule transformations that would clutter a mart model.

- **Insert unknown/default dimension rows** — union the unknown row (natural key `-1`) per [Null foreign keys](dimensional-modeling-standards.md#12-null-foreign-keys), in the intermediate model at the dimension's grain. When the dimension already has an intermediate model at its grain, the union is that model's last CTE; otherwise add `int_<entity>__inserted_unknown`. The mart dimension then generates the surrogate key over every row, unknown included. So every dimension reads an intermediate model, never staging directly.

```sql
-- Yes: inserted_unknown
-- int_product__inserted_unknown.sql
product as (
    select * from {{ ref('stg_shop__product') }}
),

unknown_product as (
    select
        -1 as product_id,
        'Unknown' as product_name
),

inserted_unknown as (
    select * from product
    union all
    select * from unknown_product
)

select * from inserted_unknown
```

- **Insert inferred dimension members** — `int_<entity>__inserted_inferred` — per [Late-Arriving and Deleted Dimension Members](dimensional-modeling-standards.md#32-late-arriving-and-deleted-dimension-members). Union the real members from staging, an inferred row for each natural key that a fact's staging model references but the dimension's staging model lacks, and the unknown row. Read the referenced keys from the facts' staging models, not from the facts, so facts and dimensions still build in parallel. Add a fact's key column to the model when a new fact references the dimension. Mark the deleted/not-loaded-yet signal with a `shortcut:` comment when it is a heuristic. This model replaces `int_<entity>__inserted_unknown` for that dimension. Example: `int_wp_user__inserted_inferred.sql`.

- **Denormalize dimensions closer to mart shape** — `int_<entity>__denormalized`, one model per hierarchy — only when a mart dimension will consume the flattened hierarchy as columns. Don't pre-flatten a hierarchy that no mart dimension needs. A `-1` foreign key finds no row in a staging model, so coalesce each flattened attribute to `'Unknown'`. Per [Denormalized Flattened Dimensions](dimensional-modeling-standards.md#13-denormalized-flattened-dimensions).

```mermaid
flowchart LR
    stg_brand["stg_shop__brand"] --> int_brand["int_brand__denormalized"]
    stg_subcategory["stg_shop__subcategory"] --> int_brand
    stg_category["stg_shop__category"] --> int_brand
    stg_vendor["stg_shop__vendor"] --> int_vendor["int_vendor__denormalized"]
    stg_region["stg_shop__region"] --> int_vendor
    stg_product["stg_shop__product"] --> int_product["int_product__inserted_unknown"]
    int_product --> dim["dim_product.sql (03_mart)"]
    int_brand --> dim
    int_vendor --> dim
```

```sql
-- Yes: denormalized
-- int_brand__denormalized.sql
denormalized as (
    select
        brand.brand_id,
        brand.brand_name,
        coalesce(subcategory.subcategory_name, 'Unknown') as subcategory_name,   -- subcategory_id = -1 finds no row
        coalesce(category.category_name, 'Unknown') as category_name
    from {{ ref('stg_shop__brand') }} as brand
    left join {{ ref('stg_shop__subcategory') }} as subcategory on brand.subcategory_id = subcategory.subcategory_id
    left join {{ ref('stg_shop__category') }} as category on subcategory.category_id = category.category_id
)
-- later we will denormalize this into dim_product, see 4.2 for example
```

- **Header/line join and allocation** — `int_<entity>__joined_to_header` — bring header-level foreign keys and degenerate dimensions down onto the line grain, and allocate header-level measures (e.g. an order-level discount) across lines to avoid double-counting, per [Header/Line Fact Tables](dimensional-modeling-standards.md#21-headerline-fact-tables).

```sql
-- Yes: joined_to_header, allocated
-- int_order_line__joined_to_header.sql
joined_to_header as (
    select
        header.order_no,
        header.order_date,
        header.customer_id,
        header.order_discount_amt,
        line.line_no,
        line.product_id,
        line.line_amt,
        sum(line.line_amt) over (partition by header.order_no) as order_line_amt_total
    from {{ ref('stg_shop__order_header') }} as header
    join {{ ref('stg_shop__order_line') }} as line on header.order_no = line.order_no
),

allocated as (
    select
        order_no,
        order_date,
        customer_id,
        line_no,
        product_id,
        line_amt,
        order_discount_amt * line_amt / nullif(order_line_amt_total, 0) as allocated_discount_amt   -- avoids double-counting
    from joined_to_header
)

select * from allocated
```

- **Pivot key-value (meta) tables** — `int_<entity>__meta_pivoted` — turn a key-value table (WordPress `wp_postmeta`, `wp_usermeta`, `wp_tutor_ordermeta`) into one row per entity and one column per key. Pivoting changes the grain, so it belongs here, not in staging: the staging model keeps the source's key-value shape (`wp_post_id`, `meta_key`, `meta_value`) and hashes `meta_value` for PII keys. Cast each pivoted column here, since `meta_value` is text. Pivot only the keys a mart needs.

```sql
-- Yes: meta_pivoted
-- int_wp_course__meta_pivoted.sql — one row per course, one column per meta key
pivoted as (
    select
        wp_post_id as wp_course_id,
        max(meta_value) filter (where meta_key = '_tutor_course_level') as wp_course_level,
        max(meta_value) filter (where meta_key = '_tutor_course_price_type') as wp_course_price_type
    from {{ ref('stg_wordpress__wp_post_meta') }}
    group by wp_post_id
)

select * from pivoted
```

- **Other dbt-recommended transformations** — joining staging models together, re-graining (fanning out or collapsing to a new grain), isolating complex/hard-to-read logic into its own step. See [dbt Labs: Intermediate](https://docs.getdbt.com/best-practices/how-we-structure/3-intermediate?version=2.0).


## 4. Mart Layer Rules (03_mart)

### 4.1 Mart structural constraints
Materialize as table or incremental, grouped into subfolders by business domain, one dim/fact per file at entity grain.

- **Materialization** — table for dimensions; transaction facts are `incremental` with `incremental_strategy: merge`, a `unique_key` and `on_schema_change: fail` ([Architecture §5](architecture.md#materializations)); view for [role playing dimensions](dimensional-modeling-standards.md#17-role-playing-dimension), since a role-playing dimension is a thin wrapper aliasing the base dimension, not a table of its own.
- **Incremental filter** — an incremental fact reads only rows changed since its last run, by the max updated timestamp already in the table. With `merge` on the `unique_key`, `>=` reprocesses the boundary rows safely. A fact whose source has no reliable updated timestamp stays a table.

```sql
-- Yes: fact_order_line.sql
select ...
from {{ ref('int_order_line__joined_to_header') }}
{% if is_incremental() %}
where updated_at >= (select max(updated_at) from {{ this }})
{% endif %}
```

- **Folder grouping** — subfolders by business domain (e.g. `03_mart/sales`, `03_mart/metabase`). Each domain builds into its own prod schema `mart_<domain>`, so grants to the public Metabase can be set per domain.
- **Contracts** — `contract: {enforced: true}` on every mart model, with every column and type declared ([Architecture §10](architecture.md#10-data-quality-and-docs)).
- **Entity grain** — one model per dimension or fact table; a model must not mix grains.
- **Fact foreign keys** — a fact computes each foreign key from the natural key with the dimension's formula, `generate_surrogate_key` over the same columns. It never joins or `ref()`s a dimension to look a key up, so facts and dimensions build in parallel. Exception: a fact referencing a [Type 6 dimension](dimensional-modeling-standards.md#31-slowly-changing-dimensions-scd) joins it on the natural key and the fact date within `row_effective_date`/`row_expiration_date`, since the key also depends on the effective date.
- **No PII** — mart columns never hold raw PII; `assert_no_pii_in_marts` fails the build otherwise ([Architecture §6](architecture.md#6-pii)).

### 4.2 Apply dimensional modeling standards
The full [Dimensional Modeling Standards](dimensional-modeling-standards.md) doc governs mart-layer table design — don't restate it here, follow the links.

Most directly relevant to mart construction:

- **Denormalized dimensions** — a mart dimension is where a flattened hierarchy from the intermediate layer lands as columns, per [Denormalized Flattened Dimensions](dimensional-modeling-standards.md#13-denormalized-flattened-dimensions).

```sql
-- Yes: dim_product.sql — joins each flattened hierarchy onto the product grain
select
    {{ dbt_utils.generate_surrogate_key(['product.product_id']) }} as product_key,
    product.product_id,
    product.product_name,
    brand.brand_name,
    brand.category_name,
    vendor.vendor_name,
    vendor.region_name
from {{ ref('int_product__inserted_unknown') }} as product
left join {{ ref('int_brand__denormalized') }} as brand on product.brand_id = brand.brand_id
left join {{ ref('int_vendor__denormalized') }} as vendor on product.vendor_id = vendor.vendor_id
```

- **Role playing dimensions** — a mart may expose the same base dimension multiple times under different roles (e.g. `dim_order_date`, `dim_ship_date` from one date dimension), per [Role playing dimension](dimensional-modeling-standards.md#17-role-playing-dimension).

```sql
-- Yes: dim_ship_date.sql — thin role view over the base date dimension
select
    {{ dbt_utils.star(from=ref('dim_date'), prefix="ship_") }}
from {{ ref('dim_date') }}
```

- **Slowly Changing Dimensions (SCD)** — a mart dimension is Type 1 by default; only a dimension whose reports need history is Type 6 (Type 2 row + Type 3 column maintained via Type 1 overwrite), per [Slowly Changing Dimensions (SCD)](dimensional-modeling-standards.md#31-slowly-changing-dimensions-scd). The history comes from a snapshot, see [6](#6-snapshots).


## 5. Dependency Direction (ref() rules)

### 5.1 One-directional layering
Data flows `01_staging` → `02_intermediate` → `03_mart`, never backward. A snapshot, when one exists, sits between the raw source and its staging model.

- **Base models** — a staging model may `ref()` a base model of its own source, and nothing else in `01_staging`.
- **No backward refs** — a staging model must never `ref()` an intermediate or mart model. An intermediate model must never `ref()` a mart model.
- **Snapshots** — a snapshot reads one raw source table; only that table's staging model may `ref()` the snapshot (see [6](#6-snapshots)).
- **Same-layer refs** — intermediate models may `ref()` other intermediate models (see [3.1](#31-intermediate-structural-constraints)); mart models may `ref()` other mart models (role-playing views over a dimension, a fact rolled up from another fact, a fact joining a Type 6 dimension). A fact does not `ref()` a Type 1 dimension for its keys (see [4.1](#41-mart-structural-constraints)).

See [dbt Labs: How we structure](https://docs.getdbt.com/best-practices/how-we-structure/1-guide-overview?version=2.0) for the overall DAG shape ("narrow the DAG, widen the tables").

### 5.2 Skipping intermediate is conditional, not forbidden
A mart model may `ref()` a staging model directly only when no join, re-grain, or complex logic is needed — otherwise build the intermediate step first.

#### Definition
Whether a mart model may reference a staging model directly, bypassing `02_intermediate` entirely.

#### Pros
- Fewer models for genuinely simple dimensions/facts — a 1:1 staging table needing only what staging already did doesn't need a pass-through intermediate model just for the sake of layering
- Shorter DAG for simple cases means less to navigate when tracing lineage

#### Cons
- Easy to rationalize "just one join" directly in a mart model, and the mart layer accumulates undocumented join/business logic that's hard to test or reuse
- Once a mart model mixes staging refs and business logic, refactoring it into an intermediate model later touches every downstream consumer

#### Decision
A mart model may `ref()` a staging model directly only when none of [3.1](#31-intermediate-structural-constraints)'s or [3.2](#32-typical-intermediate-transformations)'s triggers apply — no join, no re-grain, no complex logic to isolate. In practice this is a fact: a dimension always needs its unknown row, which is added in intermediate. The moment a mart model needs to join two or more staging models, or apply non-trivial business logic, that logic belongs in an intermediate model first.

```sql
-- Yes: fact_query_execution.sql — one staging table, no joins, no re-grain
select
    query_execution_id,
    {{ dbt_utils.generate_surrogate_key(['card_id']) }} as card_key,
    executed_at,
    result_row_count
from {{ ref('stg_metabase__query_execution') }}
```

```sql
-- No: fact_order_line.sql — joining two staging models directly in a mart
select
    line.order_line_id,
    order_header.order_date,
    order_header.customer_id,
    line.wp_course_id,
    line.sale_amt
from {{ ref('stg_wordpress__order_line') }} as line
join {{ ref('stg_wordpress__order') }} as order_header on line.order_id = order_header.order_id
-- should be: int_order_line__joined_to_header.sql in 02_intermediate,
-- with fact_order_line.sql in 03_mart referencing that instead
```

## 6. Snapshots

### 6.1 Snapshot the raw source, only for dimensions that need history
A dbt snapshot records how a row changes over time. It is the only source of [Type 2 history](dimensional-modeling-standards.md#31-slowly-changing-dimensions-scd): a source system only holds the current value.

#### Definition
A snapshot compares a source table with what it saw last run and, for every changed row, closes the old version and inserts a new one (`dbt_valid_from`, `dbt_valid_to`). Downstream, the snapshot takes the place of the raw table: it is a source with history.

#### Pros
- Keeps history the source never stores, so a dimension can show the value that was true when a fact happened
- Snapshotting the raw source, not a staging model, keeps history independent of staging logic: a fix to staging applies to every version, past and future
- Only dimensions that need history pay for it

#### Cons
- Snapshot history has no other copy. It is the one part of the warehouse that cannot be rebuilt, so it needs a backup ([Architecture §1](architecture.md#constraints))
- Like raw, it holds unhashed PII, and keeps old values after the source deletes them. Erasing a person means deleting their rows from the snapshot too

#### Decision
- **When** — only for a dimension that needs Type 2 history ([Dimensional Modeling Standards, SCD](dimensional-modeling-standards.md#31-slowly-changing-dimensions-scd)). Every other dimension is Type 1, and its staging model reads `source()` as usual.
- **Input** — one raw source table via `source()`, all columns, no joins, no logic. PII is hashed later, in staging, as for any source ([Architecture §6](architecture.md#6-pii)).
- **Downstream reads the snapshot** — once a source table has a snapshot, its staging model reads `ref('snap_<source>__<table>')` instead of `source()`. The staging model then has one row per version: test `unique` on `dbt_scd_id`, not on the natural key, and rename `dbt_valid_from` / `dbt_valid_to` to `row_effective_at` / `row_expiration_at`.
- **Where** — `snapshots/<source>/snap_<source>__<table>.yml`, named after the raw table. Built into the `snapshots` schema in prod (`dbt_<user>_snapshots` in dev, `ci_pr_<n>_snapshots` in CI). Infras backs up the prod schema nightly.
- **Strategy** — `timestamp` on the table's updated timestamp when it changes on every update; otherwise `check` with `check_cols: all`.
- **Never drop** — `--full-refresh` does not touch snapshots. Never drop or truncate the `snapshots` schema; history lost there is lost for good.

```yaml
# Yes: snapshots/wordpress/snap_wordpress__wp_posts.yml
snapshots:
  - name: snap_wordpress__wp_posts
    relation: source('wordpress', 'wp_posts')
    config:
      schema: snapshots
      unique_key: id
      strategy: timestamp
      updated_at: post_modified_gmt
```

## 7. Column Descriptions

### 7.1 Describe a column once, in a doc block
A column keeps its name from staging to mart, so its description is written once and every model's YAML points to it.

#### Definition
A dbt doc block (`{% docs <column_name> %}…{% enddocs %}`) holds a description's text. A YAML column references it with `description: '{{ doc("<column_name>") }}'`. `dbt docs generate` then shows the same text for the column in every layer.

#### Pros
- One place to edit: the copies cannot drift apart (one file saying "instructor", another "author")
- Built into dbt: no new tool, no machine-written YAML in the PR history

#### Cons
- The text is one step away from the YAML, so a reviewer opens two files
- One column name has one description, so a name that means different things in two models needs a different name

#### Decision
- **One block per column name** — named exactly like the column, in `models/_docs/<source or domain>.md` (`models_external/_docs/<source>.md` for an external dataset). Block names are unique across the project.
- **Where the meaning is set** — write the text for the layer that defines the column: decoded statuses in staging, derived amounts where they are derived. Later layers reuse it.
- **Reference, never repeat** — every column description in a YAML is a `doc()` call. No free text that a block already says.
- **Model description stays in the YAML** — a model's own `description:` is written once per model, so it needs no block.

```yaml
# Yes: models/01_staging/shop/_shop__models.yml and models/03_mart/sales/fact_order_line.yml
columns:
  - name: net_amt
    description: '{{ doc("net_amt") }}'
```

```
{# Yes: models/_docs/shop.md #}
{% docs net_amt %}
What the buyer pays for the line, after sale price and coupon.
{% enddocs %}
```

```yaml
# No: the same text typed in two YAML files
- name: net_amt
  description: What the buyer pays for the line, after sale price and coupon.
```
