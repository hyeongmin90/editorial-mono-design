# Editorial Mono Design

**English** · [한국어](README.ko.md)

Editorial monochrome web design guidelines, packaged as a Claude Code skill — plain Markdown and CSS, so any coding agent or person can follow them too. The skill is written in English; Claude follows it just as well when the UI itself is in another language.

Screens read like a newspaper or research index. Hierarchy comes from rules (lines), whitespace, lightness, and weight — not boxes, shadows, or color. Corners are square, emphasis is inversion, and one brand color is kept for narrow indicators only.

- **Good fit**: news, research, and data indexes; docs and knowledge tools; admin consoles
- **Not a fit**: mood-driven marketing landing pages, game screens

## Example

<table>
  <tr>
    <td width="40%"><a href="example/screenshots/desktop-light.png"><img src="example/screenshots/desktop-light.png" alt="Example catalog page, desktop, light theme"></a></td>
    <td width="40%"><a href="example/screenshots/desktop-dark.png"><img src="example/screenshots/desktop-dark.png" alt="Example catalog page, desktop, dark theme"></a></td>
    <td width="20%"><a href="example/screenshots/mobile-light.png"><img src="example/screenshots/mobile-light-top.png" alt="Example catalog page, mobile, light theme, first screen"></a></td>
  </tr>
  <tr>
    <td align="center">Desktop · light</td>
    <td align="center">Desktop · dark</td>
    <td align="center">Mobile · light (first screen; click for full page)</td>
  </tr>
</table>

[`example/`](example/) is a fictional open data catalog built only with this skill: page header, underline tabs, chips, a highlighted item, list items, an ordinal list, a height-capped side list, a table, status dots, an empty state, and a theme toggle. Open `example/index.html` in a browser — the CSS is prebuilt, so there is nothing to install. Add `?theme=dark` to the URL for the dark theme.

It imports `tokens.css` unchanged and overrides only the custom values (a teal brand and Geist fonts) in [`example/app.css`](example/app.css). [`example/project.md`](example/project.md) is the custom-area template filled in for this page. To rebuild the CSS after editing: `cd example && npm install && npm run build`.

## What's inside

The skill lives in [`skills/editorial-mono-design/`](skills/editorial-mono-design/), and `.claude-plugin/` makes the repo installable as a Claude Code plugin. The skill folder holds three files:

| File | What it is | Do you edit it? |
|---|---|---|
| `SKILL.md` | Rules for any site: concept, color, type, spacing, page structure, lists and controls, bounded growth as data piles up, copy, don'ts, screenshot checks | No |
| `tokens.css` | Tailwind v4 starter tokens for light and dark. The brand color sits in the **custom block** at the top | The custom block only |
| `project.md` | **Custom area**: a template you fill in for your project — token and component locations, default theme, brand usage, exception screens, rule overrides, verification setup. Plugin installs copy it to `.claude/editorial-mono-design.md` | Yes |

Where `project.md` and `SKILL.md` disagree, `project.md` wins. That way, project decisions never require editing the shared rules, and you can pull upstream updates to `SKILL.md` without merge pain.

## Install

### Claude Code plugin (recommended)

```bash
claude plugin marketplace add hyeongmin90/editorial-mono-design
claude plugin install editorial-mono-design@editorial-mono-design
```

Inside a Claude Code session the same works as `/plugin marketplace add hyeongmin90/editorial-mono-design` and `/plugin install editorial-mono-design@editorial-mono-design`. Add `--scope project` to the install command to record it in the repo's `.claude/settings.json`, so everyone on the project gets the skill.

A plugin's files are replaced on every update, so your project's application doc lives in your repo instead, at `.claude/editorial-mono-design.md`. Create it from the template once. The download goes to a temporary file that is renamed only when complete, so an interrupted or failed download leaves nothing behind and exits non-zero; an existing doc is never overwritten, even one created while the download runs.

```bash
doc=.claude/editorial-mono-design.md
if [ -e "$doc" ]; then
  echo "$doc already exists; nothing changed" >&2; false
else
  mkdir -p .claude && tmp=$(mktemp "$doc.XXXXXX") &&
  curl -fsSL -o "$tmp" https://raw.githubusercontent.com/hyeongmin90/editorial-mono-design/main/skills/editorial-mono-design/project.md &&
  chmod 644 "$tmp" && ln "$tmp" "$doc"
  rc=$?
  rm -f "$tmp"
  if [ "$rc" -eq 0 ]; then echo "created: $doc"; else echo "not created (download failed or $doc appeared meanwhile); nothing changed" >&2; false; fi
fi
```

To update later:

```bash
claude plugin marketplace update editorial-mono-design
claude plugin update editorial-mono-design@editorial-mono-design
```

### Copy the folder

Without the plugin system, extract the skill folder into your skills directory. Here the `project.md` inside the folder is your application doc.

```bash
skills=.claude/skills   # or ~/.claude/skills for every project
dest="$skills/editorial-mono-design"
if [ -e "$dest" ]; then
  echo "$dest already exists; nothing changed" >&2; false
else
  tmp=$(mktemp -d) &&
  curl -fsSL https://github.com/hyeongmin90/editorial-mono-design/archive/refs/heads/main.tar.gz |
    tar -xz -C "$tmp" --strip-components=2 editorial-mono-design-main/skills/editorial-mono-design &&
  mkdir -p "$skills" && mv "$tmp/editorial-mono-design" "$dest"
  rc=$?
  rm -rf "$tmp"
  if [ "$rc" -eq 0 ]; then echo "installed: $dest"; else echo "install failed; nothing changed" >&2; false; fi
fi
```

The files are unpacked into a fresh temporary folder and moved into place only when the download succeeds. If it fails, nothing is left behind and the exit status is non-zero, so you can simply run it again. If `editorial-mono-design` already exists, nothing is changed — your filled-in `project.md` stays safe. To update, replace `SKILL.md` and the base part of `tokens.css` with the new version.

Either way, Claude loads the skill for frontend UI, style, and layout work.

### Other agents or humans

Put the folder anywhere in your repo and point to it from `AGENTS.md` (or your contributor guide), for example:

> For UI work, follow `docs/design/SKILL.md`, with project specifics in `docs/design/project.md`.

## Customize

1. **Fill in the application doc** — `.claude/editorial-mono-design.md` for a plugin install, or `project.md` in the copied folder. Replace each `<...>` and delete the lines that don't apply. Put deviations in the "Rule overrides" section instead of editing `SKILL.md`.
2. **Import the tokens**: paste `tokens.css` right after `@import "tailwindcss";` in your global CSS (or ask Claude to do it), and point `--font-body` / `--font-code` at your fonts.
3. **Set your brand color** in the custom block at the top of the pasted tokens, for light and dark.
4. **If you use `tailwind-merge`**, register `2xs`, `caption`, and `ui` as font sizes (`SKILL.md` section 10). Otherwise `text-2xs` gets dropped when merged with color classes.

Updates never touch your application doc or the brand block in your own CSS.

## License

[MIT](LICENSE)
