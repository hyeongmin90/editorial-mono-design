# Editorial Mono Design

**English** · [한국어](README.ko.md)

Editorial monochrome web design guidelines, packaged as a Claude Code skill — plain Markdown and CSS, so any coding agent or person can follow them too.

Screens read like a newspaper or research index. Hierarchy comes from rules (lines), whitespace, lightness, and weight — not boxes, shadows, or color. Corners are square, emphasis is inversion, and one brand color is kept for narrow indicators only.

- **Good fit**: news, research, and data indexes; docs and knowledge tools; admin consoles
- **Not a fit**: mood-driven marketing landing pages, game screens

## What's inside

Two self-contained copies of the same skill. Install one language.

| Path | Language |
|---|---|
| [`en/editorial-mono-design/`](en/editorial-mono-design/) | English |
| [`ko/editorial-mono-design/`](ko/editorial-mono-design/) | 한국어 |

Each folder holds three files:

| File | What it is | Do you edit it? |
|---|---|---|
| `SKILL.md` | Rules for any site: concept, color, type, spacing, page structure, lists and controls, copy, don'ts, screenshot checks | No |
| `tokens.css` | Tailwind v4 starter tokens for light and dark. The brand color sits in the **custom block** at the top | The custom block only |
| `project.md` | **Custom area**: a template you fill in for your project — token and component locations, default theme, brand usage, exception screens, rule overrides, verification setup | Yes |

Where `project.md` and `SKILL.md` disagree, `project.md` wins. That way, project decisions never require editing the shared rules, and you can pull upstream updates to `SKILL.md` without merge pain.

## Install

### Claude Code

Copy one language folder into your skills directory. Both copies use the same skill name, so install only one.

```bash
git clone --depth 1 https://github.com/hyeongmin90/editorial-mono-design.git emd-tmp
mkdir -p .claude/skills
cp -r emd-tmp/en/editorial-mono-design .claude/skills/   # or ko/editorial-mono-design
rm -rf emd-tmp
```

Use `~/.claude/skills/` instead of `.claude/skills/` to make it available in every project. Claude loads the skill for frontend UI, style, and layout work; you can also invoke it with `/editorial-mono-design`.

### Other agents or humans

Put the folder anywhere in your repo and point to it from `AGENTS.md` (or your contributor guide), for example:

> For UI work, follow `docs/design/SKILL.md`, with project specifics in `docs/design/project.md`.

## Customize

1. **Fill in `project.md`.** Replace each `<...>` and delete the lines that don't apply. Put deviations in the "Rule overrides" section instead of editing `SKILL.md`.
2. **Set your brand color** in the custom block at the top of `tokens.css`, for light and dark.
3. **Import the tokens**: paste `tokens.css` right after `@import "tailwindcss";` in your global CSS, and point `--font-body` / `--font-code` at your fonts.
4. **If you use `tailwind-merge`**, register `2xs`, `caption`, and `ui` as font sizes (`SKILL.md` section 9). Otherwise `text-2xs` gets dropped when merged with color classes.

To update later, replace `SKILL.md` and the base part of `tokens.css` with the new version. Your `project.md` and brand block stay as they are.

## License

[MIT](LICENSE)
