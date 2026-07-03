# Category 6 — Rubric candidates

**Scope:** Everything observed during the full audit run.

**What to look for:**

A rubric candidate is a recurring misuse or anti-pattern that appears in ≥ 3 dashboard files but is **not covered by any existing rule** in the rubric. Examples:
- A `Tooltip` always composed without an `aria-label` on its trigger
- A layout idiom (e.g. a card header with icon + title + action) that bypasses a primitive but also doesn't match any existing substitution rule
- A CSS utility or custom class recreating something the DS already provides, but not caught by the token-misuse grep patterns
- Consistent `className` overrides on a primitive that suggest a missing variant
- A heuristic from `design-system/references/heuristics/` repeatedly drifted from (e.g. dialogs used where steppers fit, hidden controls where disabling would be clearer, columns shown that are mostly empty). Cite the heuristic file as the `design_ref` and frame the candidate as a recurring judgment call, not a hard violation.

**How to identify:**
1. While running categories 1–5, note anything that feels like a systemic problem but doesn't fit an existing rule
2. Look for it in at least 3 files before flagging — one-offs are noise
3. Confirm it's not already covered by an existing rule ID

**Output:** Emit as `rubric_candidates` in the report, not as `violations`. These are proposed additions to the design skill or the rubric.

**Fields required:**
- `proposed_rule_id` — a slug for the new rule (e.g. `tooltip-accessible-trigger`, `card-header-primitive`)
- `occurrences` — array of `file:line` showing the pattern
- `rationale` — one sentence on why this should be a rule
- `suggested_fix` — what the rule should prescribe (a primitive to use, a prop to set, a pattern to follow)
