# Audit schema

Three files, one system — 10 categories, 29 subcategories, covering everything from the earlier taxonomy (features/functions through agent-specific things like prompts and tool schemas).

- **`audit-schema.json`** — the JSON Schema every audit entity must satisfy. Validate your audit data against this.
- **`taxonomy-registry.json`** — the category/subcategory registry. For each subcategory: recommended extra fields (`attributes`), and notes on what "trace" and "verify" mean there specifically, when it's not the default.
- **`examples.json`** — six worked, illustrative entries (not real findings — replace with actual entities from the repo) showing the full status lifecycle and how relationships link entities across categories.

## How the five verbs map to fields

| Verb | Field(s) |
|---|---|
| List | one entity per instance found: `id`, `category`, `subcategory`, `location`, `status: "unaudited"` |
| Document | `description`, `rationale` |
| Track | `status` |
| Trace | `relationships` |
| Verify | `verification` |

Defaults for each verb are in `taxonomy-registry.json` under `verb_defaults`. Per-subcategory overrides live under that subcategory's `verify_note` / `trace_note` — e.g. "verify" means something different for a `tool_schema` (does `parameters_schema` still match the real function signature?) than for a `test` (does it pass *and* meaningfully assert?).

## Suggested workflow

1. **List** — for each subcategory, a scanner/grep pass emits one stub entity (`id`, `category`, `subcategory`, `location`, `status: "unaudited"`) per instance found. This alone already satisfies `audit-schema.json`'s required fields, so the list phase can run before any manual work starts.
2. **Document** — fill `description` (+ `rationale` where the registry recommends it), by hand or review pass. `status -> "documented"`.
3. **Trace** — populate `relationships`. For `internal_coupling` and most `dependency`/`capability` entities this can be scripted from imports and call graphs; the rest is usually manual.
4. **Verify** — run whatever `verification.method` says, record `result`. `status -> "verified"` or `"flagged"`.
5. **Validate as a CI gate** — run your JSON Schema validator of choice against `audit-schema.json` on every audit-data change, so nothing merges in a shape the system doesn't recognize.

## Where "single concern" actually gets checked

`internal_boundary` and `internal_coupling` entities are the ones to watch. A module is genuinely single-concern when every `internal_coupling` edge into it terminates at a documented `internal_boundary` — i.e. nothing reaches around the interface into internals. That check is fully scriptable: diff the coupling graph against the boundary list.
