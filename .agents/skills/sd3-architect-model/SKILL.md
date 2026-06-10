---
name: "sd3-architect-model"
description: "Design the layered data model — entities, granularities, natural and surrogate keys, SCD strategy, and layer transitions. Renders DDL per layer from the active pattern preset's Jinja templates. Pattern-aware (medallion, data-vault, kimball, lakehouse) and stack-pack-aware. Output is model/model.md plus model/<layer>/*.sql."
compatibility: "Requires sd3core project structure with .sd3/ directory"
metadata:
  author: "github-sd3core"
  source: "templates/commands/architect.model.md"
---


## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).
Architect intent typically lands here: preferred pattern (if not
locked by the constitution), key strategy preferences, fact/dimension
identification, and any constraints from existing downstream
consumers.

## Pre-Execution Checks

**Check for extension hooks (before model)**:
- Check if `.sd3/extensions.yml` exists in the project root.
- If it exists, read it and look for entries under the `hooks.before_model` key
- If the YAML cannot be parsed or is invalid, skip hook checking silently and continue normally
- Filter out hooks where `enabled` is explicitly `false`. Treat hooks without an `enabled` field as enabled by default.
- For each remaining hook, do **not** attempt to interpret or evaluate hook `condition` expressions:
  - If the hook has no `condition` field, or it is null/empty, treat the hook as executable
  - If the hook defines a non-empty `condition`, skip the hook and leave condition evaluation to the HookExecutor implementation
- For each executable hook, output the following based on its `optional` flag:
  - **Optional hook** (`optional: true`):
    ```
    ## Extension Hooks

    **Optional Pre-Hook**: {extension}
    Command: `/{command}`
    Description: {description}

    Prompt: {prompt}
    To execute: `/{command}`
    ```
  - **Mandatory hook** (`optional: false`):
    ```
    ## Extension Hooks

    **Automatic Pre-Hook**: {extension}
    Executing: `/{command}`
    EXECUTE_COMMAND: {command}

    Wait for the result of the hook command before proceeding to the Outline.
    ```
- If no hooks are registered or `.sd3/extensions.yml` does not exist, skip silently. Do **not** mention `.sd3/extensions.yml`, the hooks check, or the absence of hooks anywhere in your output to the user

## Outline

The text the user typed after `/sd3-architect-model` in
the triggering message **is** the architect's intent. Assume you
always have it available even if `$ARGUMENTS` appears literally below.

This skill produces TWO deliverables:

1. **`model/model.md`** — the architectural decisions (entities,
   keys, SCD strategy, layer transitions)
2. **`model/<layer>/*.sql`** — DDL files rendered from the active
   pattern preset's Jinja templates

### 1. Locate prior artefacts

Read in priority order; abort if any of the **mandatory** ones are
missing:

| Artefact | Mandatory | Source of |
|---|---|---|
| `.sd3/memory/constitution.md` | yes | naming conventions, pattern principles, PII policy |
| `sources/*.md` (at least one) | yes | upstream entities the model must absorb |
| `cdc/cdc-strategy.md` | yes | per-source strategy that informs SCD choices |
| `plan/plan.md` | recommended | active stack-pack |
| `brief/brief.md` | recommended | high-level entity domains and consumers |

If `sources/` is missing, abort with: *"Run
`/sd3-architect-sources` first; the layered model needs
characterised sources."*

If `cdc/cdc-strategy.md` is missing, abort with: *"Run
`/sd3-architect-cdc` first; SCD decisions cannot precede
CDC strategy."*

Persist the resolved paths to `.sd3/model.json`:

```json
{
  "model_directory": "model",
  "model_file": "model/model.md",
  "active_pattern": "medallion",
  "active_stack_pack": "databricks-python",
  "ddl_files": [
    "model/bronze/customers.sql",
    "model/silver/customers.sql",
    "model/gold/dm_sales.sql"
  ]
}
```

### 2. Resolve the active pattern preset

Determine the pattern by looking at, in priority order:

1. The `pattern:` line in `constitution.md` (highest priority — locks
   the choice)
2. The user input (`$ARGUMENTS`) if it explicitly names one
3. The `pattern:` line in `plan/plan.md` (proposed during planning)
4. Default fallback: `medallion`

Verify the corresponding pattern preset is installed by checking
`.sd3/presets/sd3-pattern-<name>/preset.yml` exists. If not, abort
with: *"Pattern `<name>` referenced but not installed. Install with
`sd3 preset add sd3-pattern-<name>`."*

### 3. Locate the pattern's Jinja DDL templates

Each pattern preset ships its DDL templates under
`presets/sd3-pattern-<name>/templates/`. Examples:

```
presets/sd3-pattern-medallion/templates/
├── ddl-bronze.sql.j2
├── ddl-silver.sql.j2
├── ddl-silver-quarantine.sql.j2
└── ddl-gold.sql.j2
```

Resolve via the same priority stack as other templates:

1. `.sd3/templates/overrides/ddl-<layer>.sql.j2`
2. `.sd3/presets/<pattern>/templates/ddl-<layer>.sql.j2`
3. `.sd3/templates/ddl-<layer>.sql.j2` (rare — usually pattern-specific)

If no DDL template found for a layer the pattern requires, surface as
`[REVIEW: pattern <X> declares layer <Y> but no DDL template found —
add the template to the pattern preset]` and continue with the layers
that do have templates.

### 4. Load the model page template

Resolve via the standard priority stack:

1. `.sd3/templates/overrides/model-template.md`
2. `.sd3/presets/<pattern>/templates/model-template.md`
3. `.sd3/templates/model-template.md`
4. Bundled `.sd3/templates/model-template.md`

Use the FIRST match.

### 5. Decide entities and write `model/model.md`

For each source, propose the corresponding bronze entity. Then design
silver entities (typically 1:1 with bronze, but may merge or split)
and gold outputs (driven by `brief/brief.md`'s consumer table).

Fill the `model-template.md` sections:

- **Entities** (per layer)
- **Surrogate keys** (strategy + reproducibility note)
- **SCD strategy** per silver entity (must match `cdc-strategy.md`)
- **Layer transitions** (silver→gold join graph)
- **DDL files** (filename map)
- **Naming convention** (cite constitution; document any project-local
  refinements)
- **Pattern-specific considerations** (only fill the section for the
  active pattern)

Use `[NEEDS DISCOVERY: ...]` for unknowns; max 5 markers per model.
Use `[REVIEW: ...]` for cross-artefact conflicts (e.g., a silver
entity wants SCD2 but `cdc-strategy.md` says append-only — irreconcilable;
the architect must pick).

### 6. Render the DDL files

For each entity in each layer:

1. Identify the right Jinja template (e.g.,
   `ddl-bronze.sql.j2` for a bronze entity).
2. Build the Jinja context from the model decisions:
   ```python
   context = {
       "catalog": <from constitution>,
       "schema": <layer name>,
       "table": <entity name>,
       "columns": [{"name": ..., "type": ..., "nullable": ..., "description": ...}, ...],
       "primary_key": [...],
       "partitioned_by": [...],
       "audit_columns": True,  # bronze layer convention
       "scd_columns": False,   # bronze never SCD
       "owner": "<from constitution or brief>",
   }
   ```
3. Render the template — produce the SQL DDL string.
4. Write to `model/<layer>/<table>.sql`.
5. Validate the rendered SQL parses (use `sqlglot` if available;
   otherwise basic parens balance check).

If a column type is not supported by the active stack-pack (e.g.,
`ARRAY<STRUCT>` on a Snowflake stack-pack that requires VARIANT),
substitute with the stack-pack-supported alternative and document
the substitution in the model.md "Pattern-specific considerations"
section.

### 7. Cross-reference checks

- [ ] Every source has a corresponding bronze entity
- [ ] Every silver entity has at least one upstream bronze
- [ ] Every gold output has at least one upstream silver
- [ ] Every SCD declaration matches `cdc-strategy.md`'s strategy
- [ ] Every PII column declared in `brief/annexes/pii-policy.md` is
      either masked in silver or quarantined (cite the rule the data
      steward will later author)
- [ ] No bronze→gold direct edge (medallion only)
- [ ] No table name collides with a constitution-reserved name

### 8. Generate the model quality checklist

Generate (or update) `model/checklists/model-quality.md`:

```markdown
# Model Quality Checklist

**Purpose**: Validate the layered model before contracts authoring
**Created**: [DATE]
**Pattern**: [active pattern]

## Per-entity completeness

For each entity in `model.md`:

- [ ] Layer assignment (bronze / silver / gold)
- [ ] Natural key declared
- [ ] Grain declared
- [ ] SCD strategy declared (or explicit N/A) and matches cdc-strategy.md
- [ ] DDL file exists at `model/<layer>/<table>.sql`
- [ ] DDL file is syntactically valid (sqlglot or basic parse)

## Cross-cutting

- [ ] All sources covered by at least one bronze entity
- [ ] No orphan silver / gold entities (every entity is reachable
      from at least one source via the join graph)
- [ ] Naming conventions match constitution
- [ ] Pattern-specific considerations section is filled (only the
      relevant pattern's subsection)

## Conflict checks

- [ ] No SCD2 on a source declared append-only in cdc-strategy.md
- [ ] No bronze→gold direct edge for medallion
- [ ] No name collisions with constitution-reserved names
- [ ] No PII column landing in gold without explicit masking citation
```

### 9. Report completion

Report to the user with:

- `MODEL_FILE` — full path to `model/model.md`
- `DDL_FILES_GENERATED` — count and per-layer breakdown
- Pattern: name + version
- Stack-pack: name + version (if active)
- `[NEEDS DISCOVERY]` count
- `[REVIEW]` notes count (cross-artefact conflicts)
- Readiness for `/sd3-data-steward-contracts` (recommended
  next), `/sd3-data-steward-rules`, or
  `/sd3-data-steward-lineage`

### 10. Post-execution hooks

**Check for extension hooks (after model)**:
- Check if `.sd3/extensions.yml` exists in the project root.
- If it exists, read it and look for entries under the `hooks.after_model` key
- If the YAML cannot be parsed or is invalid, skip hook checking silently and continue normally
- Filter out hooks where `enabled` is explicitly `false`. Treat hooks without an `enabled` field as enabled by default.
- For each remaining hook, do **not** attempt to interpret or evaluate hook `condition` expressions:
  - If the hook has no `condition` field, or it is null/empty, treat the hook as executable
  - If the hook defines a non-empty `condition`, skip the hook and leave condition evaluation to the HookExecutor implementation
- For each executable hook, output the following based on its `optional` flag:
  - **Optional hook** (`optional: true`):
    ```
    ## Extension Hooks

    **Optional Hook**: {extension}
    Command: `/{command}`
    Description: {description}

    Prompt: {prompt}
    To execute: `/{command}`
    ```
  - **Mandatory hook** (`optional: false`):
    ```
    ## Extension Hooks

    **Automatic Hook**: {extension}
    Executing: `/{command}`
    EXECUTE_COMMAND: {command}
    ```
- If no hooks are registered or `.sd3/extensions.yml` does not exist, skip silently. Do **not** mention `.sd3/extensions.yml`, the hooks check, or the absence of hooks anywhere in your output to the user

## Quick Guidelines

- **DDL is generated, not authored**: never hand-edit the .sql files.
  If a column needs to change, update `model.md` and re-run.
- **Pattern preset owns the templates**: the model skill stays
  pattern-agnostic. Different pattern → different templates → different
  output.
- **SCD must match CDC**: a silver entity declaring SCD2 over a source
  declared append-only in `cdc-strategy.md` is a contract violation.
  The skill must surface this as `[REVIEW]`.
- **No bronze→gold direct edges in medallion**: silver layer is
  mandatory by pattern. The doctor will check this later anyway, but
  catch it here.

## What this command does NOT do

- Does NOT generate ODCS contracts (that's `data-steward.contracts`).
- Does NOT generate transformation rules (that's `data-steward.rules`).
- Does NOT execute the DDL — it only renders the files. The engineer
  phase runs them.
- Does NOT create the pattern preset — if the constitution names a
  pattern not installed, the command aborts and points the user to
  `sd3 preset add`.
