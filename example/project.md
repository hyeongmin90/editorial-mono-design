# Project Application Doc — Open Data Index (example)

<!--
A filled-in copy of the project.md template, for the fictional page in this folder.
Compare it with skills/editorial-mono-design/project.md to see what each blank turns into.
-->

## Tokens, theme, fonts

- Where tokens are defined: `app.css` imports `../skills/editorial-mono-design/tokens.css` unchanged; this example's custom values sit right after the import. Rebuild `style.css` with `npm install && npm run build`.
- Default theme: light. Other theme supported: yes. Switching: `.dark` on `<html>`, toggled by the header button and saved in `localStorage`; `?theme=dark|light` overrides both for screenshots.
- Fonts: body Geist, mono Geist Mono, loaded from Google Fonts in `index.html`. Characters the mono font lacks: none used (English only).
- Where the new type steps are registered with the class-merge tool: none (static HTML, no `tailwind-merge`).
- `brand` color: teal, `#0f766e` light / `#2dd4bf` dark. Used for: the active item underline in the top navigation. Not used anywhere else.
- `chrome` used for: top header (3.5rem tall).
- Where the categorical chart palette is used: none.

## Widths

- List screen `mx-auto max-w-6xl px-4 sm:px-6`, with a main column plus a 20rem side column from `lg` up.

## Components

Static HTML, so there are no components; each pattern is written inline in `index.html`, and comments mark the page header, tabs and chips, the two columns, and the table. A real project would turn these into shared parts first (`SKILL.md` section 10).

## Per-screen application

- Screens using the page header: Catalog (the only screen).
- Where body height is reserved: once, on `main` (`min-h-[calc(100svh-3.5rem+8rem)]`). Screens left out: none.
- Exception screens and why: none.
- Eyebrow examples: `DATA CATALOG · WEEKLY CHECK`.

## Rule overrides

- The side-column status list is capped at `max-h-[18rem]` instead of `32rem`, so the inner scroll shows up in a short demo page.

## Verification environment

1. Local URL: open `index.html` directly (`file://`); no server needed.
2. Browser tool: Playwright chromium.
3. Screenshot location and names: `screenshots/<desktop|mobile>-<light|dark>.png`, full page at 1440×900 and 390×844, linked from the repo README.
