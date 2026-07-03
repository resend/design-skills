# Category 5 — Pattern candidates

**Scope:** `src/app/(dashboard)*/**/*.tsx`

**How to identify:**
1. Read `documented-patterns.json` for the current list of documented patterns
2. Look for structural compositions that repeat across ≥ 3 dashboard files, such as:
   - Empty state layouts (icon + heading + description + action button)
   - Filter bars (search input + dropdown filters + tag list)
   - Confirm dialogs with title + description + cancel/confirm buttons
   - Table toolbar patterns (bulk action bar + count + primary action)
   - Settings sections (heading + description + control on the right)
3. A candidate must NOT already exist in `documented-patterns.json`

**Output:** Emit as `pattern_candidates` in the report, not as `violations`. These are proposed improvements, not errors.

**Fields required:**
- `proposed_name` — a slug name for the pattern (e.g. `empty-state`, `confirm-dialog`)
- `occurrences` — array of `file:line` where the pattern appears
- `rationale` — one sentence on why this should be a documented pattern
