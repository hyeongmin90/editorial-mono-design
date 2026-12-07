# Project Application Doc

<!--
This file is the custom area. Each project edits only this file.
- If you installed the skill as a plugin, copy this file to `.claude/editorial-mono-design.md` in your project and fill in that copy; the skill folder is replaced on updates.
- Fill in the `<...>` blanks and delete lines that don't apply. Values after "e.g." are for reference.
- Record only how this project implements the rules in `SKILL.md`, and its exceptions. Don't restate the rules.
- When this file and `SKILL.md` disagree, this file wins.
- If everything is still blank, follow `SKILL.md` and the `tokens.css` defaults.
-->

## Tokens, theme, fonts

- Where tokens are defined: `<e.g. src/app/globals.css>`. When you change values, update `tokens.css` in this folder too.
- Default theme: `<dark | light>`. Other theme supported: `<yes | no>`. Switching: `<e.g. next-themes, enableSystem={false}>`
- Fonts: body `<e.g. Geist>`, mono `<e.g. Geist Mono>`, wired in `<e.g. src/app/layout.tsx>`. Characters the mono font lacks: `<e.g. Korean>`
- Where the new type steps are registered with the class-merge tool: `<e.g. cn() in src/lib/utils.ts>`. Add any new type token there as well.
- `brand` color: `<name and value>`. Used for: `<e.g. active menu indicator (underline, left bar)>`. Not used anywhere else.
- `chrome` used for: `<e.g. top header (3.5rem tall), admin sidebar>`
- Where the categorical chart palette is used: `<none | screen names>`

## Widths

- List screens `<e.g. mx-auto max-w-6xl px-4 sm:px-6>`, reading screens `<e.g. max-w-3xl>`, admin screens `<e.g. max-w-[1180px]>`

## Components

Use these before building new ones.

- Page header: `<path and exports, e.g. PageHeader, eyebrowClass, pageTitleClass, detailTitleClass from @/components/page-header>`
- Base UI (buttons, dialogs, menus, etc.): `<path, e.g. @/components/ui/* — shadcn made square>`
- Section, tabs, table, status dot, empty state: `<path>`
- Icons: `<e.g. lucide-react>`

## Per-screen application

- Screens using the page header component: `<screen list>`
- Screens reusing only the classes: `<e.g. login, terms, 404>`
- Screens using the detail-title class: `<screen list>`
- Where body height is reserved: `<e.g. once, on the layout's main>`. Screens left out: `<e.g. chat (no footer)>`
- Exception screens and why: `<e.g. home — the hero acts as the title>`
- Eyebrow examples: `<e.g. RESEARCH INDEX · DAILY UPDATE>`

## Rule overrides

List only what differs from `SKILL.md`, with the reason. If nothing, write "None".

- `<e.g. inputs alone may use a 2px radius — company brand guide>`

## Verification environment

1. Local URL: `<e.g. http://localhost:3000>`
2. Browser tool: `<e.g. the chromium bundled with @playwright/test>`
3. Screenshot location and names: `<e.g. ~/shots/<YYYY-MM-DD>-<task>/<screen>-<d|m>[-<state>].png>`. Include this path when reporting.
