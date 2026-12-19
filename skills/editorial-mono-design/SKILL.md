---
name: editorial-mono-design
description: Editorial monochrome web design guidelines. Follow them when building or changing screens that, like a newspaper page, build hierarchy from rules (lines), whitespace, lightness, and weight. Covers principles, color/type/spacing tokens, page header, section, list, and form patterns, keeping UI bounded as data grows, things to avoid, and screenshot checks; tokens.css lets any website start with the same concept right away. Load this first for any frontend UI, style, or layout work, and also read the project application doc (.claude/editorial-mono-design.md in the project, or project.md in the same folder if that file doesn't exist).
---

# Editorial Monochrome Design Guidelines

This folder has three files.

| File | Contents |
|---|---|
| `SKILL.md` (this file) | Rules for any website. Holds no service names or paths |
| `tokens.css` | Starting values for color, fonts, and type scale (Tailwind v4). New projects start from this file. The brand color sits in the custom block at the top |
| `project.md` | **Custom area.** The files and components that implement the rules in this project, project-only exceptions and rule overrides, verification environment |

The project application doc is `.claude/editorial-mono-design.md` at the project root, or `project.md` in this folder if that file doesn't exist. Wherever these guidelines say `project.md`, they mean that doc.

- If you installed by copying this folder, fill in `project.md` here.
- If you installed it as a plugin, this folder is replaced on updates, so copy `project.md` to `.claude/editorial-mono-design.md` in your project and fill it in there.

When the rules and the application doc disagree, the doc wins — but it holds only exceptions and does not restate the rules. While it is still an empty template, follow this file and the `tokens.css` defaults (section 10).

## 0. Concept

A newspaper or research-index page. Content is the hero; there is no decoration. A new screen placed next to existing ones must look like the same site.

1. **Divide with rules.** Instead of boxes, shadows, or background panels, use thick rules (section start) and thin rules (item separators).
2. **Lightness and weight instead of color.** Build hierarchy from type size and weight plus three lightness levels (foreground, softened foreground, faint meta).
3. **Square corners.** Radius is 0. The only round things are status dots and scrollbars.
4. **Emphasis by inversion.** Primary buttons and selected chips swap foreground and background. The only chromatic color is one brand color, used in narrow places such as active indicators.
5. **High density, fixed heights.** Line clamps and fixed heights keep lists even, and the layout doesn't shift when empty or loading.

Good fit: news, research, and data indexes; document and knowledge tools; admin consoles. Not a fit for marketing landing pages or game screens driven by mood and brand staging.

## 1. Color

Components use only the role tokens below. Don't use hex values or framework palette colors (`emerald-600`, etc.) directly. Values live in `tokens.css`.

| Token | Role |
|---|---|
| `page` | body background. One step deeper than panels |
| `background` (= `card`) | Background of panels, inputs, and floating layers |
| `muted` | Background of highlighted rows, code, table headers |
| `foreground` | Body text and titles, thick rules, the face of inverted buttons |
| `muted-foreground` | Meta and descriptions |
| `border` | Thin separators, input borders |
| `ring` | Keyboard focus ring |
| `destructive` | Errors, danger, delete |
| `success`·`warning` | Status dots and status badges |
| `brand` | Only narrow indicators such as active menu markers (underline, left bar). Never for fills or titles |
| `chrome` | Top header and sidebar band. Dark regardless of theme. Text on it uses the white steps below |

- **Opacity steps — only these**: foreground `/85` (one step softer) and `/70` (two steps), meta `/60` (disabled, separator dots), `muted` fills `/30` and `/50`. Don't invent in-between values such as `/65` or `/75`.
  - Meta on an inverted surface (`bg-foreground`): `text-background/70`.
  - White on `chrome`: text is 100% when active or hovered, `/60` by default, and `/50` for secondary text (headings, ordinals, taglines); no text fainter than that. Thin rules `/12`, thick (4px) rules 100%, hover fill `/[0.055]` (white at 5.5%); on any denser fill, `/50` text drops below 4.5:1 (on `/14` it is 4.33:1). Show selection with a `brand` bar or underline; only an expanded menu list, which has no room for a bar, marks its selected item by inverting it (white surface + `chrome` text, and meta text inside it uses `chrome/70`).
- **Palette character**: one family of cool neutral grays. Light and dark carry the same roles under the same names. Pick one default theme and record it in `project.md`.
- **Contrast**: body text at least 7:1 against its background, meta text at least 4.5:1. Measure on all three backgrounds — `page`, `background`, `muted` — in both themes. Text on inverted surfaces and on `chrome` meets the same bar. Status colors (`destructive`, `success`, `warning`) need 4.5:1 when used as text and 3:1 when used only as dots or icons. Disabled elements and decoration (separator dots) are exempt from the contrast bar and from the `chrome` minimum step.
- **Changing the brand**: a project changes only the `brand` values in the custom block at the top of `tokens.css`. Don't make room for more brand colors.
- **Charts**: draw with `foreground`, `border`, and `muted-foreground`. Only when series must be told apart, pick one low-saturation categorical palette.

## 2. Type

Two fonts: one sans-serif for body text, one mono for numbers, dates, and English labels (e.g., Geist and Geist Mono). Don't use `font-mono` on characters the mono font lacks (Korean, CJK, etc.), and make the body font the next entry in the mono font stack (`tokens.css`).

Size scale. No arbitrary sizes outside it (`text-[13.5px]`, etc.); **the minimum is 10px**.

| Name | Size | Use |
|---|---|---|
| `text-2xs` | 10px | Eyebrows, mono labels, ordinals and counters |
| `text-caption` | 11px | Meta such as source, date, tags |
| `text-xs` | 12px | Secondary descriptions, small buttons |
| `text-ui` | 13px | Buttons, tabs, table body, admin UI |
| `text-sm` | 14px | Summaries, description paragraphs |
| `text-base` | 16px | Section titles (h2) |
| `text-lg`–`text-xl` | 18–20px | List item titles |
| Detail title | 30 → 42px (sm) | Article and document detail |
| Page title | 36 → 48px (sm) | List, landing, and admin screens |

| Element | Weight | Tracking / leading |
|---|---|---|
| Page title | 900 | -0.055em |
| Detail title | 700 | -0.035em, leading 1.13, break long words |
| Section title | 700 | -0.025em |
| Item title | 600–700 | `tracking-tight` |
| Eyebrow | mono 600, English uppercase | +0.14em |
| Dense uppercase labels such as table headers | mono 600 | +0.08em |
| Body and descriptions | 400 | Description paragraphs: leading 1.5rem |

- Use `tabular-nums` wherever numbers stack vertically or update (tables, counters, meta).
- Fix heights with `line-clamp-2` on titles and `line-clamp-1`–`2` on summaries.

## 3. Spacing and width

Based on 4px (Tailwind 1 = 4px). Common rhythm:

| Where | Value |
|---|---|
| Within an item: meta → title → summary | 4–8px (`mt-1`–`mt-2`) |
| Above and below list items | 12–16px (`py-3`–`py-4`) + separator |
| Below a section header | 16px (`mb-4`) |
| Between sections | 40px (`mb-10`) |
| Below the page header | 32px (`mb-8`) |
| Empty and loading blocks | 40px top and bottom (`py-10`) |

- Width: list screens 1152px (`max-w-6xl`, side padding 16→24px), reading screens 768–896px (`max-w-3xl`–`4xl`), admin consoles around 1180px.
- Two-column screens are a main column plus a side column (secondary) and stack into one column on mobile. Don't let the side column grow taller than the main one (section 6).
- **Reserve body height**: so the footer doesn't rise into the first screen while content is empty or loading, set `min-height: viewport height - header height + slack` once on the layout's body area (`main`), e.g. `min-h-[calc(100svh-<header>+8rem)]`. Don't add it per screen; leave out only full-screen tools without a footer (chat, etc.).

## 4. Page structure

- **Page header**: every list, landing, and admin screen uses one component. Between a thick top rule (4px `foreground`) and a thin bottom rule sit eyebrow → title → description (max 42rem, 14px `muted-foreground`), with actions (tabs, buttons, a short English note) attached at the bottom right. On mobile the actions drop below. Screens whose structure keeps them from using the component (login, terms, 404) still reuse the same eyebrow and title classes. Don't create a new h1 style per screen.
- **Eyebrow**: English uppercase only, divided by middle dots (`RESEARCH INDEX · DAILY UPDATE`). Dynamic values such as periods or times go in the description or meta line, not the eyebrow.
- **Detail screens**: put a meta line (source · date) in the eyebrow position and use the single detail-title class.
- **Sections**: open with a thick top rule and a one-line header (title h2, meta in mono with `tabular-nums`, actions on the right). Subsections open with a thin rule.
- **Allowed exceptions**: a home page whose hero acts as the title, and full-screen tool screens (chat, etc.), get only a thin header line. List the exception screens in `project.md`.

Reference implementation (Tailwind classes):

```text
Page header     mb-8 flex flex-col gap-4 border-t-4 border-b border-foreground border-b-border pt-4 pb-6
                sm:flex-row sm:items-end sm:justify-between
Eyebrow         font-mono text-2xs font-semibold uppercase tracking-[0.14em] text-muted-foreground
Page title      text-4xl font-black tracking-[-0.055em] sm:text-5xl
Detail title    text-3xl font-bold leading-[1.13] tracking-[-0.035em] break-words sm:text-[2.65rem]
Description     mt-3 max-w-2xl text-sm leading-6 text-muted-foreground
Section         mb-10 pt-3 border-t-4 border-foreground (subsection: border-t border-border)
Section header  mb-4 flex flex-wrap items-center gap-x-3 gap-y-2
Section title   text-base font-bold tracking-[-0.025em]
```

## 5. Lists, controls, states

- **No card boxes.** Separate items with a bottom rule (`border-b border-border`). Only highlighted items get thick rules above and below plus `bg-muted/30`.
- **Item order**: meta line (source · date, `text-caption`) → title → summary → tags (`#tag`, mono). Numbered lists put mono ordinals `01`, `02` on the left.
- **Hover**: links and items respond only with a title underline (`group-hover:underline underline-offset-4`). No background change, scaling, or shadows. Controls such as buttons respond as described in their variants below.
- **Buttons**: square, 13px 600. Height 32px (default), 28px (small), and a square icon button. Five variants — default (inverted face, 90% on hover), outline (thin rule, inverts on hover), ghost (`muted` fill on hover), destructive (`destructive` face; text is white in light and `page` in dark, since white on the bright dark-theme red is only 3.1:1), link (underline on hover). Disabled is 40% opacity; focus is a 2px `ring` on `focus-visible`.
- **Tabs**: underline tabs. Selected is a 2px `foreground` bottom rule plus `font-semibold`; counts in mono.
- **Selectable chips and filters**: selected is inverted (`bg-foreground text-background`), otherwise a thin rule.
- **Inputs**: square, `border-border`; focus is `border-foreground` or `ring`.
- **Tables**: header on a `muted` background or in mono uppercase (+0.08em), rows divided by thin rules, numeric columns right-aligned with `tabular-nums`.
- **Status**: a 6px dot (`size-1.5 rounded-full`) plus a short label, colored `success`, `warning`, `destructive`, or `muted-foreground`.
- **Empty and loading**: same place and same height as when filled. A dashed block with a short centered message, or `animate-pulse` blocks.
- **Floating layers** (popovers, menus, sheets, dialogs): `background` plus a thin rule. Shadows are allowed only here.
- **Icons**: one line-icon set (lucide), 16px by default, 14px small. Icon-only buttons get an `aria-label` and a tooltip.

## 6. Bounded growth

Data keeps piling up. Don't build UI whose height, width, or number of parts grows without limit as the data grows. When building a screen, ask "what does this look like with 100× the items?" and set a cap wherever something can grow.

- **Show lists in pages.** Render a set number at first (e.g., 20–50) and continue with "show more" or pagination. Put the total count in the section header meta (mono, `tabular-nums`) so people can tell the list is cut. Never render thousands at once.
- **Cap side-column and panel lists by height.** If such a list can grow through "show more" or infinite scroll, give it a max height and scroll inside it (`max-h-[32rem] overflow-y-auto overscroll-contain`). Keep the scrollbar thin and put the "show more" button below the scroll area, outside it. The primary list in the main column uses the page scroll, but still loads in pages as above.
- **Show only the first few chips, tags, or names.** Chip rows that come from data (tags, categories, authors) show one or two lines at most and fold the rest into a mono counter such as `+12` or an expander. Name lists in an item's meta line shrink to the first 2–3 plus `+N more`. A filter whose options keep growing becomes a searchable select (combobox) instead of chips.
- **Don't let data decide the number of tabs or menu items.** Tabs and navigation are a fixed set chosen at design time. Values that come from data, such as projects or categories, go into a filter or a select.
- **Tables grow in rows, not columns.** A table that gains a column per period or item (one column per month, etc.) turns those into rows, or keeps the latest N and moves the rest behind a period selector. Rows are paged like lists. If the table overflows horizontally, scroll inside the table area only.
- **Group chart axes by period.** When one bar or point is one day or one record, the chart gets denser as time passes. Fix the visible window (e.g., the last 30 days) or group long ranges by week or month. Fold series beyond the top few into "Other".
- **Don't add a block per data item.** One section or card per service, user, or source makes the page grow with the data. Gather them into one table or list.
- **Fold time-ordered records by period.** Feeds, timelines, and change logs expand only the recent range. When the whole history must be shown, group older ranges by month or year. Limit and collapse nesting depth (comments, trees).

## 7. Copy

- Write screen and section titles and body text in the user's language; use English uppercase only for eyebrows and mono labels. Don't mix two languages within one line.
- Buttons are short verbs (Save, Delete, Show more); an empty state is one sentence.
- For copy-only changes, don't add tests asserting the copy exists; check with screenshots instead.

## 8. Don't

- Rounded corners (`rounded-sm` or larger). The only round things are status dots and scrollbars (`rounded-full`).
- Card shadows. Shadows only on floating layers.
- Hex or palette colors used directly; new CSS variables defined ad hoc inside components.
- Type sizes or opacities outside the defined steps; text smaller than 10px.
- Gradients, large emoji or illustrations, brand-color fills.
- `font-mono` on characters the mono font lacks; eyebrows that mix two languages.
- Lists, chip rows, tabs, table columns, or chart axes that grow without limit as data grows (section 6).

## 9. Check

1. Open the real screen in a browser (Playwright, etc.) and take **full-page** screenshots at desktop 1440×900 and mobile 390×844. Always the default theme; the other theme too if you changed colors or tokens.
2. Look for: very short and very long text, horizontal overflow on mobile, excessive whitespace, cramped layouts, height when empty and while loading, and whether titles, eyebrows, and rule weights match the neighboring screens.
3. Check what happens with 100× the data: try or imagine a long list, dozens of tags, and years of history, and make sure nothing grows without limit (section 6).
4. Storage location, file names, and local URLs follow `project.md`.

## 10. Applying to a new project

1. Bring `tokens.css` into your global CSS (Tailwind v4). For v3 or plain CSS, take only the variable blocks and map the utility names.
2. Wire up the fonts: point `--font-body` and `--font-code` in `tokens.css` at your body and mono fonts.
3. If you use a class-merge tool (`tailwind-merge`), register the new type steps in the font-size group. Otherwise `text-2xs` collides with color classes such as `text-foreground` and gets dropped.
   ```ts
   extendTailwindMerge({ extend: { classGroups: { "font-size": [{ text: ["2xs", "caption", "ui"] }] } } })
   ```
4. Build the shared parts first: page header (plus eyebrow, page title, detail title, and body-height classes), section, underline tabs, square buttons (if you use shadcn, change them to `rounded-none`), status dot, empty state.
5. Pick one `brand` color in the custom block of `tokens.css` and decide where it is used.
6. Fill in `project.md`: token and component file locations, default theme, exception screens, rule overrides, verification environment (URLs, screenshot storage).
