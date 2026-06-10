---
name: "sd3-architect-sources"
description: "Characterise every source feeding the project — format, access method, frequency, volumetry, partitioning, high-level schema, SLA, known issues, and backfill approach. Produces one source/<id>.md per source so downstream phases (model, contracts, profile) have the technical anchor they need."
compatibility: "Requires sd3core project structure with .sd3/ directory"
metadata:
  author: "github-sd3core"
  source: "templates/commands/architect.sources.md"
---


## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).
The user input typically contains technical hand-off material from
each source-system owner: API specs, file format samples, schema
exports, SLA documents, partitioning conventions.

## Pre-Execution Checks

**Check for extension hooks (before sources)**:
- Check if `.sd3/extensions.yml` exists in the project root.
- If it exists, read it and look for entries under the `hooks.before_sources` key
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

The text the user typed after `/sd3-architect-sources` in
the triggering message **is** the technical hand-off material for one
or more sources. Assume you always have it available even if
`$ARGUMENTS` appears literally below.

This skill produces **one Markdown file per source** under `sources/`
at the project root. Sources are the **upstream boundary** of the SD3
lineage graph — their `inputs:` frontmatter is empty by definition;
their `outputs:` declare the bronze landing tables they feed.

### 1. Locate prior artefacts

Read in priority order; missing files are tolerated but the agent
must mention each:

1. `brief/brief.md` — the canonical source list the project committed to
2. `specs/<feature>/spec.md` — the high-level domain entities (verifies
   no source listed in the spec is missing here)
3. `plan/plan.md` — the stack-pack the project chose (informs valid
   access methods; e.g., a Databricks plan implies cluster-mounted
   storage rather than ad-hoc SFTP)
4. `.sd3/memory/constitution.md` — naming conventions, PII policy,
   data-residency constraints

Persist the resolved paths to `.sd3/sources.json`:

```json
{
  "sources_directory": "sources",
  "sources_indexed": ["crm-customers", "erp-orders", "pim-products"]
}
```

### 2. Establish the source list

Reconcile the user input, the brief, and the spec. The list of source
IDs is the **union** of all three, after resolving aliases (the brief
might say "Salesforce" while the user input says "CRM" — pick one
canonical id; record the alias in the `aliases` frontmatter field of
the source file).

**Naming rule for source IDs**:

- Lowercase
- Hyphens separate words (`crm-customers`, not `crm_customers`)
- 2-4 segments max, prefixed by the system name (e.g., `crm-customers`,
  `erp-orders`, `erp-order-lines`, `pim-products`, `clickstream-web`)
- Match `^[a-z][a-z0-9-]*$`

If the project's constitution defines a different naming convention,
the constitution wins.

### 3. Load the source page template

Resolve via the standard priority stack:

1. `.sd3/templates/overrides/source-template.md`
2. `.sd3/presets/<active>/templates/source-template.md`
3. `.sd3/templates/source-template.md`
4. Bundled `.sd3/templates/source-template.md`

Use the FIRST match.

### 4. Fill one file per source

For each source ID:

- Output path: `sources/<source-id>.md`
- Pre-fill the template with whatever the user input + brief + spec
  provided
- Use `[NEEDS DISCOVERY: <specific question>]` for unknown values —
  prioritise compliance and SLA fields. Maximum **5** markers per
  source file (deeper than brief because sources are the most
  technical phase).
- For SLA fields not specified in the brief, propose a sensible
  default and mark it with `[ASSUMED: <default>]` so the architect can
  confirm.

### 5. Cross-reference checks

Before reporting completion, verify:

- [ ] Every source listed in `brief/brief.md` (Sources section) has a
      corresponding file
- [ ] No source file exists for a system NOT mentioned in the brief
      (warn — orphan sources usually mean scope creep)
- [ ] All access methods are compatible with the active stack-pack
      (e.g., a Databricks stack-pack reasonably supports SFTP via
      Auto-Loader; a Snowflake stack-pack may require external stages)
- [ ] PII-classified sources match the brief's `pii-policy.md` annex
      (if active) — surface conflicts as `[REVIEW: ...]` notes for
      the data steward
- [ ] Output table names follow the naming convention from
      `constitution.md` and match the active pattern preset's bronze
      layer convention

### 6. Generate the source quality checklist

Generate (or update) `sources/checklists/sources-quality.md`:

```markdown
# Source Quality Checklist: [PROJECT]

**Purpose**: Validate every source is characterised before
/sd3-data-steward-contracts
**Created**: [DATE]
**Sources**: [count]

## Per-source mandatory fields

For each source under `sources/`:

- [ ] Format declared
- [ ] Access method declared (with vault alias for credentials, never
      inline)
- [ ] Frequency + arrival window declared
- [ ] Volumetry (typical and peak) declared
- [ ] High-level schema with at least the natural primary key
- [ ] SLA freshness commitment declared (or explicit "not contracted")
- [ ] Backfill approach declared (or explicit "none, once-only")

## Cross-source consistency

- [ ] Naming follows constitution
- [ ] PII classifications match the active PII annex
- [ ] No `[NEEDS DISCOVERY]` markers in compliance-relevant fields
      (data-residency, retention, PII)
```

### 7. Report completion

Report to the user with:

- `SOURCES_DIRECTORY` — full path to `sources/`
- `SOURCES_INDEXED` — comma-separated list of source IDs created/updated
- `[NEEDS DISCOVERY]` count per source
- `[REVIEW]` notes count per source (cross-reference issues)
- Readiness: pointers to `/sd3-data-profiler-profile`
  (recommended next — empirical view), `/sd3-architect-model`
  (the layered model design), and `/sd3-data-steward-contracts`
  (formal ODCS contracts)

### 8. Post-execution hooks

**Check for extension hooks (after sources)**:
- Check if `.sd3/extensions.yml` exists in the project root.
- If it exists, read it and look for entries under the `hooks.after_sources` key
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

- **One file per source — never lump**: even if two sources are similar,
  give them their own file. Lineage and impact analysis depend on
  per-source granularity.
- **Credentials never go in source files**: store as vault references
  by alias. The source file declares which secret it needs, not the
  secret itself.
- **High-level schema only — leave column-level for contracts**: this
  phase produces architectural understanding; the formal contract
  (`/sd3-data-steward-contracts`) does the column-level work.
- **Backfill is non-negotiable**: every source must answer "can we
  re-read history?". If the answer is "no", that's a real risk —
  document it explicitly so the architect plans accordingly.

## What this command does NOT do

- Does NOT generate ODCS contracts (that's `data-steward.contracts`).
- Does NOT define the layered model (that's `architect.model`).
- Does NOT produce DQ rules (that's `data-steward.dq`).
- Does NOT execute the source — it only documents how to.
