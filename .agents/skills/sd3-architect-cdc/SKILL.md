---
name: "sd3-architect-cdc"
description: "Decide the change-data-capture / incremental strategy per source — full reload, append-only, merge-upsert, SCD Type 2, or streaming CDC. Produces cdc/cdc-strategy.md with watermark, deletion-handling, reconciliation, and late-arriving-data decisions for each source. Closes a real gap left open by source characterisation alone."
compatibility: "Requires sd3core project structure with .sd3/ directory"
metadata:
  author: "github-sd3core"
  source: "templates/commands/architect.cdc.md"
---


## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).
The user input typically contains the architect's intent — preferred
strategy per source, freshness commitments, source capabilities —
plus any reconciliation feed details the source-system team can offer.

## Pre-Execution Checks

**Check for extension hooks (before cdc)**:
- Check if `.sd3/extensions.yml` exists in the project root.
- If it exists, read it and look for entries under the `hooks.before_cdc` key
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

The text the user typed after `/sd3-architect-cdc` in the
triggering message **is** the architect's CDC intent. Assume you
always have it available even if `$ARGUMENTS` appears literally below.

CDC / incremental strategy is **its own decision**, not a side-effect
of contract authoring. The same source could in principle be modelled
as full-reload, SCD2, or streaming-CDC; the choice depends on
freshness, source capability, downstream consumption pattern, and
reconciliation discipline. This skill makes that decision explicit
and per-source.

### 1. Locate prior artefacts

Read in priority order; warn but proceed if any are missing:

1. `sources/<src>.md` — every characterised source (mandatory; if
   missing, abort and tell the user to run
   `/sd3-architect-sources` first)
2. `model/model.md` — if it exists, the chosen layered model already
   has SCD opinions; honour them or document the override
3. `brief/brief.md` and active annexes — `sla-requirements.md` and
   `retention-policy.md` constrain the choice
4. `.sd3/memory/constitution.md` — pattern principles (e.g., medallion
   may forbid full-reload past a threshold)

Persist resolution to `.sd3/cdc.json`:

```json
{
  "cdc_directory": "cdc",
  "cdc_file": "cdc/cdc-strategy.md",
  "sources_indexed": ["crm-customers", "erp-orders", "pim-products"]
}
```

### 2. Derive the source list

The source list **is** `sources/*.md`. Do NOT invent sources here. If
the user mentions a source that has no characterisation file, abort
and tell the user to add it with `/sd3-architect-sources`
first.

### 3. Load the page template

Resolve via the standard priority stack:

1. `.sd3/templates/overrides/cdc-strategy-template.md`
2. `.sd3/presets/<active>/templates/cdc-strategy-template.md`
3. `.sd3/templates/cdc-strategy-template.md`
4. Bundled `.sd3/templates/cdc-strategy-template.md`

Use the FIRST match.

### 4. Decide a strategy per source

For each source, evaluate the candidate strategies in this order
(stop at first feasible):

| Candidate | Feasibility check | Rejected if |
|---|---|---|
| **Streaming CDC** | Source emits a binlog / Snowflake stream / Kafka CDC topic AND freshness commitment ≤ 1 minute AND stack-pack supports it | Any of the above missing |
| **Merge-upsert** | Source provides a `changed-since-X` feed AND has a stable natural key AND deletes are detectable | No natural key OR deletes silently happen |
| **SCD Type 2** | Downstream needs "as-of" queries AND volumetry is bounded AND merge-upsert with history flag is acceptable | Volumetry doubles the storage cost beyond budget |
| **Append-only** | Source produces immutable events AND no updates ever happen AND volumetry is monotonic | Any update path exists OR volumetry not monotonic |
| **Full reload** | (Default fallback) volumetry × frequency is small enough to re-read end-to-end | Full reload would breach SLA freshness commitment |

If NO strategy is feasible (e.g., a 1 TB source with sub-minute SLA
and no CDC capability), surface as `[REVIEW: <strategy options
exhausted; needs source-system-side change>]` and let the architect
decide whether to renegotiate the SLA, add CDC capability upstream,
or scope the source out.

### 5. Fill the per-source sections

For each source, complete the page template's per-source section with:

- **Strategy** + 2-3 sentence rationale
- **Watermark**: column, type, source, guarantee, initial value
- **Deletion handling**: how detected, action, replay safety
- **Reconciliation**: feed, frequency, comparison method, tolerance,
  action on mismatch
- **Late-arriving data**: acceptance window, reprocessing trigger,
  downstream impact
- **Conflict guardrails**: enumerate the failure modes the agent must
  protect against (e.g., watermark column declared but source can
  produce out-of-order rows)

Use `[NEEDS DISCOVERY: ...]` for unknowns; max 3 per source. Use
`[REVIEW: ...]` for cross-source conflicts that need architect
resolution.

### 6. Cross-cutting decisions

Complete the cross-cutting section:

- **Source-of-truth precedence**: when two sources can claim the same
  logical entity, which wins on conflict?
- **Replay window**: the most-restrictive backfill window across
  sources — drives downstream DQ retention defaults
- **Idempotency**: confirm every downstream transformation will be
  idempotent. If not, list exceptions and containment.

### 7. Validation

Generate (or update) `cdc/checklists/cdc-quality.md`:

```markdown
# CDC Strategy Quality Checklist

**Purpose**: Validate completeness before contracts authoring
**Created**: [DATE]
**Sources**: [count]

## Per-source

For each source declared in `cdc-strategy.md`:

- [ ] Strategy chosen (one of the 5 canonical strategies)
- [ ] Rationale present (2-3 sentences justifying the pick)
- [ ] Watermark column declared OR explicit `N/A` with reason
- [ ] Deletion handling stated (not "TBD")
- [ ] Reconciliation method stated (even if "none" — explicitly)
- [ ] Late-arriving data window stated
- [ ] No more than 3 [NEEDS DISCOVERY] markers

## Cross-cutting

- [ ] Source-of-truth precedence stated for every overlapping
      entity (or explicit "no overlaps")
- [ ] Replay window stated (in days or "from inception")
- [ ] Idempotency confirmed OR exceptions documented with
      containment

## Conflict checks

- [ ] No source claims `append-only` AND has an update path
- [ ] No source claims `merge-upsert` AND has no natural key
- [ ] No source claims `streaming-cdc` AND lacks a binlog / stream
- [ ] Replay window does not exceed any source's backfill window
```

### 8. Report completion

Report to the user with:

- `CDC_FILE` — full path to `cdc/cdc-strategy.md`
- Sources covered (comma-separated)
- Checklist summary — pass/fail count, remaining `[NEEDS DISCOVERY]`,
  remaining `[REVIEW]`
- Readiness for the next phase:
  `/sd3-data-steward-contracts` (recommended) or
  `/sd3-data-steward-rules`

### 9. Post-execution hooks

**Check for extension hooks (after cdc)**:
- Check if `.sd3/extensions.yml` exists in the project root.
- If it exists, read it and look for entries under the `hooks.after_cdc` key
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

- **Strategy is per-source, never global**: do not pick one strategy
  for the whole project. Different sources have different capabilities;
  pick the right one per source.
- **No "TBD" deletions**: every source MUST state how deletes are
  detected and handled, even if the answer is "deletes are not
  propagated, source guarantees no deletes".
- **Reconciliation is mandatory in spirit**: if the source provides no
  reconciliation feed, document `none` explicitly so the data steward
  knows DQ has to fill the gap.
- **Idempotency is the default**: if a downstream transformation is
  not idempotent, that's a defect to flag here, not a sin to commit
  silently in the engineer phase.

## What this command does NOT do

- Does NOT generate ODCS contracts (that's `data-steward.contracts`).
- Does NOT generate transformation rules (that's `data-steward.rules`).
- Does NOT design the layered model (that's `architect.model`).
- Does NOT execute CDC against the source — it only documents the
  strategy that the engineer phase will then implement.
