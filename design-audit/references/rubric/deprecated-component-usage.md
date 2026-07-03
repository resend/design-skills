# Category 4 — Deprecated component usage

**Scope:** `src/app/(dashboard)*/**/*.tsx`

**How to check:**
1. For each component in `documented-components.json`, read its design page at `src/app/(internal)/design/components/<name>/page.tsx`
2. Search that file for a `Deprecated` section header or a `deprecated` prop example
3. If found, note the component name as deprecated
4. Grep `src/app/(dashboard)*` for `from '@/ui/<deprecated-component-name>'` imports
5. Each importer is a finding

**Severity:** `warn`
**Rule ID:** `deprecated-component`
**Suggestion:** "Check the `/design/components/<name>` page for the recommended replacement."
**Design ref:** `/design/components/<name>`
