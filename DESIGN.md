# Every Day Design System

## 1. Atmosphere & Identity

Every Day is a personal paper planner: warm neutral surfaces, serif headings, thin borders and a restrained terracotta accent keep planning calm and legible. Category colours identify the user's own subjects; they are data, not decoration.

## 2. Color

The app supports six appearance presets and light/dark themes. New UI uses the existing role tokens so the user's selected preset applies consistently.

| Role | Token | Default light | Default dark | Usage |
|---|---|---|---|---|
| Page surface | `--bg` | `#F4EEE3` | `#1C1A17` | Document background |
| Main surface | `--card` | `#FBF8F2` | `#25221E` | Cards and controls |
| Secondary surface | `--card2` | `#F7F1E6` | `#2B2823` | Quiet selected and hover states |
| Primary text | `--ink` | `#2B2A26` | `#EDE6DA` | Headings and task names |
| Secondary text | `--mute` | `#645D52` | `#A79E90` | Dates and metadata |
| Border | `--line` / `--line2` | `#E3D9C8` / `#D6C9B3` | `#3A352E` / `#4A443B` | Card edges and separators |
| Accent | `--accent` / `--accent-ink` | `#B04D31` / `#9C4129` | `#E07856` / `#EE9373` | Primary actions and focus |
| Success | `--done` | `#4B6B3E` | `#8FB07C` | Completed tasks |
| Danger | `--danger` | `#9E2A2B` | `#E8706A` | Destructive and missed states |

Rules: use CSS variables rather than new literal colours. Calendar category markers use the existing `--c1` … `--c8` category palette.

Appearance preference: the user can select one of the existing six accent swatches as a global override across all appearance presets. Clearing the override restores the active preset's authored accent. Light and dark values keep the selected hue while meeting contrast needs.

## 3. Typography

| Role | Token / value | Usage |
|---|---|---|
| Headings | `--head`: Lora, Georgia, serif; 600 | Page and section headings |
| Body | `--sans`: Onest, system sans-serif; 15.5px / 1.5 | App text and controls |
| Metadata | `--mute`; `.sm` / `.tag` | Dates, counts and supporting labels |
| Numeric values | tabular numerals | Timers, totals and aligned counts |

The application can swap its typography through the existing appearance presets. New calendar labels inherit these roles.

## 4. Spacing & Layout

- Content is limited to 1240px and centred. Main page padding is 16px; cards use 16px 18px and a 16px section gap.
- Existing responsive breakpoints are 520px, 700px, 900px, 1000px and 1100px.
- The document owns vertical scrolling. The sticky header and mobile bottom navigation remain app-shell regions; calendar content has no nested scroll area.
- New region: `Layout: Calendar - show a month of dates alongside the selected day's tasks -> dense-grid (https://github.com/changeroa/StyleGallery/blob/main/patterns/grid-repetition/dense-grid.md); scroll owner: document; avoid nested scrollbars and shrinking the seven weekday columns below readable date controls.`
- New region: `Layout: Calendar selected-day statistics and tasks - stack the day summary above its task list in the detail rail -> stack (https://github.com/changeroa/StyleGallery/blob/main/patterns/stacking/stack.md); scroll owner: document; avoid a third column and nested scroll regions; reveal session entries beyond the first four with an explicit control.`

## 5. Components

### Existing planner card and controls
- **Structure**: `.card` with `.card-h`, `.head`, `.row`; controls use `.primary`, `.secondary`, `.ghost` or `.icon`.
- **Variants**: light/dark appearance, selected, pressed, disabled, empty.
- **Spacing**: existing card, row and control spacing tokens/classes.
- **States**: default, hover, focus-visible, pressed and disabled.
- **Accessibility**: native buttons and inputs, visible focus ring, labels for icon-only controls.
- **Motion**: existing short transitions; global reduced-motion rule.
- **Layout**: stack or grid inside the document scroll region.

### Calendar month and selected-day panel
- **Structure**: `.calendar-layout` contains a month panel and selected-day panel. The month panel has month controls, weekday labels and a seven-column date grid. Each date is a button with up to two task previews; the selected-day panel holds the complete task list and a `+` action.
- **Variants**: selected date, today, date outside the current month, date with tasks, and empty day.
- **Spacing**: inherits `.card`, `.row`, `.ghost`, `.icon`, and `.primary` spacing; the date grid uses the existing compact day-cell density.
- **States**: default, hover, focus-visible, selected, today, empty and populated.
- **Accessibility**: each date button has a full date and task count in its accessible name; `aria-pressed` marks selection and `aria-current="date"` marks today. The add action names the target date. The complete task list remains in reading order below the calendar on narrow screens.
- **Motion**: no new animation; respect the global reduced-motion rule.
- **Layout**: dense seven-column grid; selected-day detail sits beside it on wide screens and below it on narrow screens. The document owns scrolling.

### Calendar day statistics and sessions
- **Structure**: a standalone statistics card sits above the selected day's task card. Category rings show tracked time against that category's daily target, or the category's share of tracked time when it has no daily target. Session rows show exact intervals where available.
- **Variants**: no plan or no time, plan without tracked time, populated categories, four visible sessions, expanded session history.
- **Accessibility**: rings have text alternatives with category, time and basis; “Показать все” expands the remaining session list without changing the reading order.
- **Data constraint**: existing timer records contain daily totals only, so historic timer sessions cannot show start and end times. Keep their totals in the rings and show exact time intervals only for existing manual interval records and newly captured sessions.
- **Layout**: the statistics and task cards form one vertical stack in the selected-day detail rail; the document remains the only scroll owner.

## 6. Motion & Interaction

Use existing immediate button feedback and short transitions. Calendar date selection and month navigation update in place. Do not animate layout changes; the existing `prefers-reduced-motion` rule remains in force.

## 7. Depth & Surface

The app uses bordered paper cards with a subtle shadow, then tonal shifts for secondary surfaces. Calendar panels reuse `.card`; no extra card is nested inside another.

| Token | Value | Usage |
|---|---|---|
| `--r` | 4px | Planner card corners |
| `--r2` | 6px | Controls and small surfaces |
| `--shadow` | `0 1px 0 rgb(80 60 30 / .05), 0 2px 8px rgb(80 60 30 / .07)` | Subtle card separation |

## 8. Accessibility Constraints & Accepted Debt

### Constraints
- Meet WCAG 2.2 AA for text and control contrast, visible keyboard focus, keyboard operation and reflow at 320 CSS px.
- Pointer targets are at least 24x24 CSS px; touch controls use the app's existing 44px expansion rule.
- Do not convey selected/today/task states by colour alone; retain text, shape or accessible names.
- Respect `prefers-reduced-motion`.

### Accepted Debt

| Item | Location | Why accepted | Owner / Exit |
|---|---|---|---|

## 9. Ideal State & Gap Ledger

- **Sources**: project README and existing `index.html`; WCAG 2.2, https://www.w3.org/TR/WCAG22/ (keyboard operation, focus, contrast, reflow and target size); StyleGallery dense-grid pattern, https://github.com/changeroa/StyleGallery/blob/main/patterns/grid-repetition/dense-grid.md. The supplied photo is treated as a broad cue for a date-based task overview, not a pixel-matching target.
- **Persona and journey**: a student or independent planner checks what is scheduled on a date, then adds or updates a task for that date.
- **Ideal daily check**: the month, selected date, and that date's tasks are visible together; date navigation and a path back to today are available.
- **Ideal task creation**: the `+` action opens the existing task form with the selected calendar date prefilled; saving returns to the same month with the task visible.
- **Initial gap**: no calendar tab or month overview existed; users could only step through dates on the summary and add a task from that date's task list.
- **Resolution**: add a month grid with task previews, selected-day task details and a date-specific add action, reusing existing task data, task rendering and modal behavior.
