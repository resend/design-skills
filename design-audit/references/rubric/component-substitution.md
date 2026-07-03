# Category 2 — Component substitution

**Scope:** `src/app/(dashboard)*/**/*.tsx` and `src/components/**/*.tsx`

**What to grep for:**

| Pattern | Rule ID | Suggestion |
|---------|---------|------------|
| `<button` (HTML element, not component) | `use-button-primitive` | Use `<Button>` from `@/ui/button` |
| `<input` | `use-text-field-primitive` | Use `TextField.Input` from `@/ui/text-field/text-field` |
| `<select` | `use-select-primitive` | Use `Select.Root/Trigger/Content/Item` from `@/ui/select` |
| `<dialog` | `use-dialog-primitive` | Use `Dialog.Root/Content` from `@/ui/dialog` |
| `<textarea` | `use-text-area-primitive` | Use `TextField.Input` with `asChild` or a dedicated textarea primitive |

Also flag files that appear to re-implement primitives already in `src/ui/`. The list is **derived from `documented-components.json`** (loaded in Step 1) so it stays in sync as new components are documented.

**Rule ID:** `reimplements-primitive`

**How to check:**
1. Build the set of documented component names from `documented-components.json`, applying the alias map from `sidebar-data.ts` in reverse (e.g. `combobox` is also matched by an export named `Command`).
2. Remove names on the **generic denylist** below — these are too common to enforce without high false-positive rates:
   - `Card`, `Text`, `Heading`, `Tag`, `Badge`, `Avatar`, `Spinner`, `Label`, `Link`, `Image`, `Icon`
3. For each remaining name, search files **outside `src/ui/`** for a top-level export whose name matches case-insensitively (`export function <Name>`, `export const <Name> =`, `export default function <Name>`, `export { <Name> }`).
4. A match is a finding **only if** the file does not also `import { <Name> } from '@/ui/<name>'` — files that wrap or re-export the primitive are not re-implementations.
5. `TextInput` is an additional alias for `TextField` — keep matching it even though it isn't in `documented-components.json`.

**Severity:** `warn`
**Suggestion:** "Use `<Name>` from `@/ui/<name>` instead of re-implementing it. If a wrapper is genuinely needed, import the primitive and extend it."
**Design ref:** `/design/components/<name>`

**Hand-rolled button state management — `use-state-prop`**

Files that import `Button` or `IconButton` from `@/ui/` but manage disabled or loading states manually instead of using the `state` prop.

Detect when a file matches **any** of these signals:

1. A `Button` or `IconButton` has `disabled={<expression>}` where the expression is not a static `true`/`false` — e.g. `disabled={isLoading}`, `disabled={disabled || isLoading}`.
2. A `Button` or `IconButton` has `appearance` conditionally set based on a loading or disabled variable — e.g. `appearance={isLoading ? 'gray' : 'fade'}`, `appearance={isSubmitDisabled ? 'gray' : 'fade'}`.
3. A `Button` or `IconButton` has `className` conditions that gate accent/interactive styles on a loading or disabled variable — e.g. `!disabled && !isLoading && 'bg-accent!'`, `!isSubmitDisabled && 'text-on-accent!'`.
4. An `IconButton` uses `asChild` and wraps a `<button disabled={...}>` child to work around the component's own disabled handling.

**Severity:** `warn`
**Rule ID:** `use-state-prop`
**Suggestion:** Replace manual disabled/loading wiring with the `state` prop: `state="disabled"` or `state="loading"`. The `state` prop is self-sufficient — it handles the visual style, prevents interaction, and does not need to be combined with `disabled={}`, `appearance` overrides, or conditional `className` guards.
**Design ref:** `/design/components/button`

---

**Hand-rolled dropdown menus — `use-dropdown-tokens`**

Files outside `src/ui/` that compose their own dropdown / menu surface instead of reusing `DropdownMenu` from `@/ui/dropdown-menu` or the shared `dropdown.*` token groups in `src/ui/shared.ts`.

Detect when a file matches **both** of these signals:
1. Imports or renders `Popover.Content` (from `@/ui/popover`) — or a floating `div` with `max-h-[` and `overflow-y-auto` — as the menu surface.
2. Contains child item elements (`<button>`, `<a>`, or role="menuitem") whose `className` re-creates dropdown item styles: a combination of `rounded-(lg|xl)`, `px-2`, and any of `bg-gray-a2`, `text-gray-9`, `text-gray-10`, `text-gray-a10`, or selected-state pairs like `bg-gray-a2 text-gray-10`.

**Severity:** `warn`
**Suggestion:** Compose with `DropdownMenu.Root/Content/Item` from `@/ui/dropdown-menu`. If a custom surface is genuinely required (e.g. a typeahead anchored to an editor), reuse the `dropdown.content.appearance`, `dropdown.item.sizing`, and `dropdown.item.appearance.gray` token groups exported from `@/ui/shared` instead of redefining the classes inline.
**Design ref:** `/design/components/dropdown-menu`
