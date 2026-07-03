# Category 1 — Missing documentation

**Scope:** `src/ui/` top-level `.tsx` files (not subdirectories like `icons/`)

**How to check:**
1. Glob `src/ui/*.tsx` to get the list of component files
2. Strip the `.tsx` extension and convert to lowercase to get a component name
3. Apply the alias map from `sidebar-data.ts` if applicable
4. Skip any name that appears in the ignore list (`_common`, `layout`, `shared`, `page`, `todo`)
5. Check whether the resolved name appears in `documented-components.json`
6. Any component file NOT in `documented-components.json` is a finding

**Severity:** `warn`
**Rule ID:** `missing-docs`
**Design ref:** `/design` (component documentation guide)
**Suggestion:** "Add a documentation page at `src/app/(internal)/design/components/<name>/page.tsx` following the component-documentation-guide.md template."
