# Audit Rubric

Seven categories to check. Categories 1–5 and 7 flag violations against existing rules. Category 6 flags gaps in the rules themselves.

Each violation finding requires: `file`, `line`, `category`, `severity`, `rule_id`, `suggestion`, `design_ref`.

## Categories

| # | Category | File |
|---|----------|------|
| 1 | Missing documentation | [rubric/missing-documentation.md](rubric/missing-documentation.md) |
| 2 | Component substitution | [rubric/component-substitution.md](rubric/component-substitution.md) |
| 3 | Token misuse | [rubric/token-misuse.md](rubric/token-misuse.md) |
| 4 | Deprecated component usage | [rubric/deprecated-component-usage.md](rubric/deprecated-component-usage.md) |
| 5 | Pattern candidates | [rubric/pattern-candidates.md](rubric/pattern-candidates.md) |
| 6 | Rubric candidates | [rubric/rubric-candidates.md](rubric/rubric-candidates.md) |
| 7 | Copy & brand voice | [rubric/copy-and-brand-voice.md](rubric/copy-and-brand-voice.md) |

Run all seven when auditing. Load a single file when you only need one category's detail (e.g. re-checking token misuse after a fix).

## Rule, pattern & heuristic index

One table for everything a review checks. `rule` rows are mechanical (grep or LLM pass, produce `violations`) and are detailed in the category files above. `pattern` rows are documented compositions (concrete, copy-pasteable) from `design-system/references/patterns/`. `heuristic` rows are judgment calls — guidelines, not violations — cited as `design_ref` on Category 6 findings and detailed in `design-system/references/heuristics/`. `meta` rows describe how new rules/patterns get proposed rather than checking anything themselves.

| Type | ID | Check / decision | Severity | Source |
|------|----|-------------------|----------|--------|
| rule | `missing-docs` | `src/ui/` component file not in `documented-components.json` | warn | [rubric/missing-documentation.md](rubric/missing-documentation.md) |
| rule | `use-button-primitive` | Raw `<button>` instead of `<Button>` | warn* | [rubric/component-substitution.md](rubric/component-substitution.md) |
| rule | `use-text-field-primitive` | Raw `<input>` instead of `TextField.Input` | warn* | [rubric/component-substitution.md](rubric/component-substitution.md) |
| rule | `use-select-primitive` | Raw `<select>` instead of `Select.*` | warn* | [rubric/component-substitution.md](rubric/component-substitution.md) |
| rule | `use-dialog-primitive` | Raw `<dialog>` instead of `Dialog.*` | warn* | [rubric/component-substitution.md](rubric/component-substitution.md) |
| rule | `use-text-area-primitive` | Raw `<textarea>` instead of `TextField.Input`/dedicated primitive | warn* | [rubric/component-substitution.md](rubric/component-substitution.md) |
| rule | `reimplements-primitive` | Component re-implemented outside `src/ui/` instead of imported | warn | [rubric/component-substitution.md](rubric/component-substitution.md) |
| rule | `use-state-prop` | Button/IconButton wires disabled/loading manually instead of `state` prop | warn | [rubric/component-substitution.md](rubric/component-substitution.md) |
| rule | `use-dropdown-tokens` | Hand-rolled dropdown surface instead of `DropdownMenu` / shared tokens | warn | [rubric/component-substitution.md](rubric/component-substitution.md) |
| rule | `use-sizing-scale` | Arbitrary Tailwind width/height (`w-[..]`, `h-[..]`) | info | [rubric/token-misuse.md](rubric/token-misuse.md) |
| rule | `use-text-scale` | Arbitrary font size (`text-[..]`) | warn | [rubric/token-misuse.md](rubric/token-misuse.md) |
| rule | `use-color-token` | Hex color or deprecated Tailwind palette instead of semantic token | warn | [rubric/token-misuse.md](rubric/token-misuse.md) |
| rule | `prefer-semantic-token` | Gray/red/yellow/green/blue primitive used where a semantic token exists | warn | [rubric/token-misuse.md](rubric/token-misuse.md) |
| rule | `deprecated-component` | Import of a component marked `Deprecated` on its design page | warn | [rubric/deprecated-component-usage.md](rubric/deprecated-component-usage.md) |
| rule | `use-sentence-case` | Title Case in UI copy instead of sentence case | warn | [rubric/copy-and-brand-voice.md](rubric/copy-and-brand-voice.md) |
| rule | `copy-typo` | Misspelling or misleading copy | error | [rubric/copy-and-brand-voice.md](rubric/copy-and-brand-voice.md) |
| rule | `avoid-vague-cta` | Vague CTA text ("Click here", "Read more") | info | [rubric/copy-and-brand-voice.md](rubric/copy-and-brand-voice.md) |
| rule | `brand-terminology` | Inconsistent brand/feature terminology | warn | [rubric/copy-and-brand-voice.md](rubric/copy-and-brand-voice.md) |
| rule | `brand-voice` | Marketing superlatives or off-brand tone | info | [rubric/copy-and-brand-voice.md](rubric/copy-and-brand-voice.md) |
| meta | `pattern-candidates` | Composition repeats ≥ 3 dashboard files, not yet documented | n/a (proposal) | [rubric/pattern-candidates.md](rubric/pattern-candidates.md) |
| meta | `rubric-candidates` | Recurring anti-pattern not covered by any rule or heuristic | n/a (proposal) | [rubric/rubric-candidates.md](rubric/rubric-candidates.md) |
| pattern | *(see `documented-patterns.json`)* | Rows land here as Category 5 candidates get promoted to pages under `src/app/(internal)/design/patterns/` | n/a | [patterns/README.md](../../design-system/references/patterns/README.md) |
| heuristic | `dialog-stepper-fullscreen-drawer` | Which container pattern fits a task | guideline | [heuristics/dialog-stepper-fullscreen-drawer.md](../../design-system/references/heuristics/dialog-stepper-fullscreen-drawer.md) |
| heuristic | `disable-vs-hide` | When to disable an action vs remove it | guideline | [heuristics/disable-vs-hide.md](../../design-system/references/heuristics/disable-vs-hide.md) |
| heuristic | `api-first` | How API and dashboard capabilities relate | guideline | [heuristics/api-first.md](../../design-system/references/heuristics/api-first.md) |
| heuristic | `error-and-alert-communication` | Inline error vs alert vs notification vs page error | guideline | [heuristics/error-and-alert-communication.md](../../design-system/references/heuristics/error-and-alert-communication.md) |
| heuristic | `table-required-fields` | Which columns belong in a table's main view | guideline | [heuristics/table-required-fields.md](../../design-system/references/heuristics/table-required-fields.md) |
| heuristic | `button-appearance` | Primary/secondary/destructive/ghost choice, Button vs IconButton | guideline | [heuristics/button-appearance.md](../../design-system/references/heuristics/button-appearance.md) |
| heuristic | `complementary-information` | Tooltip vs placeholder vs label vs drawer for helper content | guideline | [heuristics/complementary-information.md](../../design-system/references/heuristics/complementary-information.md) |
| heuristic | `affordance` | Whether an element looks interactive when it shouldn't (or vice versa) | guideline | [heuristics/affordance.md](../../design-system/references/heuristics/affordance.md) |
| heuristic | `using-time` | Relative vs absolute time, formats, thresholds | guideline | [heuristics/using-time.md](../../design-system/references/heuristics/using-time.md) |
| heuristic | `friendly-names-over-ids` | When to show aliases instead of raw IDs | guideline | [heuristics/friendly-names-over-ids.md](../../design-system/references/heuristics/friendly-names-over-ids.md) |
| heuristic | `expose-debuggable-data` | Surfacing raw payloads, error codes, sources | guideline | [heuristics/expose-debuggable-data.md](../../design-system/references/heuristics/expose-debuggable-data.md) |
| heuristic | `tag-colors-for-status` | Reserving Tag/Badge color for status, not decoration | guideline | [heuristics/tag-colors-for-status.md](../../design-system/references/heuristics/tag-colors-for-status.md) |
| heuristic | `keyboard-shortcuts` | Adding shortcut hints/handlers to buttons, dialogs, global surfaces | guideline | [heuristics/keyboard-shortcuts.md](../../design-system/references/heuristics/keyboard-shortcuts.md) |

\* Category 2's substitution table (`use-*-primitive` rows) doesn't state severity per row in its prose — shown as `warn` to match the sibling rules in the same category (`reimplements-primitive`, `use-state-prop`, `use-dropdown-tokens`).

## Setup

Before running any category, read `sidebar-data.ts` to extract the **alias map** and **ignore list**. The alias map normalises component names (e.g. `"command"` → `"combobox"`, `"avatar team"` → `"avatar"`). Apply it when matching `src/ui/` filenames against `documented-components.json`.
