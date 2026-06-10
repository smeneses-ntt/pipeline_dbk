---
name: "sd3-analyst-brief"
description: "Capture a project's discovery brief — client context, business need, scope, success criteria, sources, consumers, constraints, and applicable annexes. The brief is the first artefact in the SD3 inner cycle and the canonical input to the constitution phase."
compatibility: "Requires sd3core project structure with .sd3/ directory"
metadata:
  author: "github-sd3core"
  source: "templates/commands/analyst.brief.md"
---


## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).
The user input typically contains the consultant's discovery notes:
client name, business owner contacts, scope notes, source list, deadlines,
compliance constraints, and any documents referenced during interviews.

## Pre-Execution Checks

**Check for extension hooks (before brief)**:
- Check if `.sd3/extensions.yml` exists in the project root.
- If it exists, read it and look for entries under the `hooks.before_brief` key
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

The text the user typed after `/sd3-analyst-brief` in the
triggering message **is** the discovery context. Assume you always have it
available in this conversation even if `$ARGUMENTS` appears literally below.

The brief is **human-led discovery**: a consultant has met the client,
read existing docs, and captured what they learned. Your job is to:

1. **Structure** the discovery notes into the brief template
2. **Detect concerns** that warrant annexes (PII, SLA, compliance, residency,
   retention) and propose them to the user
3. **Flag missing mandatory fields** so the consultant goes back and asks
   the right questions
4. **Persist** the resulting `brief.md` (plus selected annexes) where
   downstream commands can find it

### 1. Locate or create the brief directory

The brief lives at the project root in `brief/`. If `brief/brief.md`
already exists, load it for an incremental update; otherwise create the
directory and start from the template.

```text
brief/
├── brief.md              # mandatory
└── annexes/
    ├── pii-policy.md             # optional
    ├── sla-requirements.md       # optional
    ├── compliance-gdpr.md        # optional
    ├── compliance-bcbs239.md     # optional
    ├── data-residency.md         # optional
    └── retention-policy.md       # optional
```

Persist the resolved brief path to `.sd3/brief.json` so downstream
commands can find it without scanning:

```json
{
  "brief_directory": "brief",
  "brief_file": "brief/brief.md",
  "annexes_active": ["pii-policy", "sla-requirements"]
}
```

### 2. Load the brief page template

Resolve the template using the standard priority stack:

1. `.sd3/templates/overrides/brief-template.md` (project-local override)
2. `.sd3/presets/<active>/templates/brief-template.md` (preset override)
3. `.sd3/templates/brief-template.md` (core, installed by `sd3 init`)
4. Bundled `.sd3/templates/brief-template.md` (CLI fallback)

Use the FIRST file found. The template defines the section order and
mandatory headings; do not invent new sections.

### 3. Fill the template from the discovery context

Map the consultant's notes to the template structure. **Make informed
guesses** for fields where the user gave partial information; flag with
`[NEEDS DISCOVERY: <specific question>]` only if the answer materially
changes scope or compliance posture. Maximum **3** `[NEEDS DISCOVERY]`
markers — prioritise by impact (compliance > scope > stakeholders).

Required mappings:

| Template field | Where it comes from |
|---|---|
| `client` | First proper noun naming the client; ask if absent |
| `project` | Short name extracted from notes ("sales analytics", "fraud detection"). 2-4 words, action-noun where possible. |
| `business_owner` | Named person + role; if multiple, the one with budget authority |
| `data_owner` | Named person responsible for the source systems |
| `business need` | 1-3 paragraph distillation of WHY |
| `scope` (in/out) | Bullet lists. `out of scope` items go into out, even if mentioned negatively. |
| `success criteria` | At least 3 measurable bullets. Reject "fast", "scalable", "high quality" without quantification. |
| `sources` | Table with name + owner + purpose |
| `consumers` | Table with name + type + owner (BI / ML / pipeline / operational) |

### 4. Detect annex needs

Scan the brief content for triggers and propose the matching annex when
found:

| Trigger phrases (case-insensitive) | Annex |
|---|---|
| "pii", "personal data", "gdpr", "ssn", "national id", "phone number", "email address" | `pii-policy.md` |
| "07:00", "by Xam", "freshness", "SLA", "refresh window", "downtime budget" | `sla-requirements.md` |
| "EU data", "GDPR", "data subject request", "right to be forgotten" | `compliance-gdpr.md` |
| "BCBS 239", "Basel", "risk reporting", "regulatory reporting" | `compliance-bcbs239.md` |
| "data residency", "must stay in", "geographic constraint", "EU only", "US only" | `data-residency.md` |
| "retention", "must retain", "must delete after", "archival", "WORM" | `retention-policy.md` |

For each detected concern:

1. State the trigger you found and the annex you propose.
2. Ask the user to confirm activation (default: yes if any trigger
   matched).
3. If confirmed, scaffold the annex file with mandatory questions
   embedded as `[NEEDS DISCOVERY: ...]` markers. Do NOT make up
   compliance content — the annex is for the human to fill.
4. Append the annex name (without the `.md`) to `annexes_active` in the
   brief frontmatter and `.sd3/brief.json`.

### 5. Validate completeness

After writing, run a self-check against the **Brief Quality Checklist**.
Generate (or update) `brief/checklists/brief-quality.md` with:

```markdown
# Brief Quality Checklist: [PROJECT]

**Purpose**: Validate brief completeness before /sd3-architect-constitution
**Created**: [DATE]
**Brief**: [Link to brief.md]

## Mandatory fields

- [ ] `client` is set
- [ ] `project` is a 2-4 word short name
- [ ] `business_owner` has name + email
- [ ] `business need` is 1-3 paragraphs of WHY (not what / how)
- [ ] `scope.in_scope` has at least 1 bullet
- [ ] `scope.out_of_scope` has at least 1 bullet (anchors expectations)
- [ ] `success criteria` has at least 3 measurable bullets
- [ ] `sources` table has at least 1 row
- [ ] No more than 3 [NEEDS DISCOVERY] markers remain

## Annexes

- [ ] Every annex listed in `annexes_active` has a corresponding
      `brief/annexes/<name>.md` file
- [ ] No annex contains placeholder compliance content (compliance is
      always human-confirmed)

## Stakeholders

- [ ] Business Owner sign-off line present (unchecked is fine; the line
      itself must exist)
- [ ] Data Owner sign-off line present
```

If any item fails, list the failures and update the brief; re-run the
check up to 3 times. After 3 iterations, document remaining issues in
the checklist Notes section and warn the user.

### 6. Report completion

Report to the user with:

- `BRIEF_FILE` — full path to `brief/brief.md`
- `ANNEXES_ACTIVE` — comma-separated list of annex names
- Checklist summary — pass/fail count, remaining `[NEEDS DISCOVERY]`
- Readiness for the next phase: `/sd3-architect-constitution` (preferred
  next step) or `/sd3-analyst-specify` (if the team wants to skip
  constitution and go straight to spec — discouraged but supported)

### 7. Post-execution hooks

**Check for extension hooks (after brief)**:
- Check if `.sd3/extensions.yml` exists in the project root.
- If it exists, read it and look for entries under the `hooks.after_brief` key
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

- **Discovery, not invention**: the brief captures what the consultant
  already knows. Do NOT invent client names, business owner identities,
  or compliance posture. Flag absence with `[NEEDS DISCOVERY]`.
- **Compliance is human-driven**: any annex that touches GDPR / BCBS /
  HIPAA / data residency MUST keep `[NEEDS DISCOVERY]` markers for the
  legal-or-compliance owner to fill. Do not make up regulatory content.
- **Sources are high-level here**: details (format, SLA, schema) come
  later in `/sd3-architect-sources`. The brief just enumerates which
  systems matter and why.
- **Scope discipline**: every brief MUST have an explicit
  `out of scope` section. The most common project failure mode is silent
  scope creep — anchor it on day one.

## What this command does NOT do

- Does NOT create a feature branch (that happens in `/sd3-analyst-specify`).
- Does NOT generate spec.md, plan.md, or any downstream artefact.
- Does NOT validate compliance content (only structure).
- Does NOT modify `.sd3/memory/constitution.md` (that is
  `/sd3-architect-constitution`'s job; this command merely sets up the
  inputs).
