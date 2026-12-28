# Lumina

> A modern **midnight-blue** theme for VS Code with a **cyan** accent — dark & light,
> semantic highlighting, and a fully themed workbench, terminal, and git decorations.

Lumina works in **VS Code, Cursor, Windsurf, and VSCodium**.

## Purpose

Many dark themes are either too low-contrast or too loud. Lumina is a calm midnight-blue theme
with one cyan accent, and a light twin built from the same palette, so code looks the same in
both modes. It also themes the whole workbench, the terminal and git colors, not only the code.

As a portfolio piece it shows a finished, packaged VS Code extension with a designed color
system, semantic token colors, and a release workflow for two marketplaces.

## Status

Active, v1.0.0. Not published yet.

- Done: both themes, icon, CHANGELOG, and a release workflow (`.github/workflows/release.yml`).
  A built `lumina-1.0.0.vsix` sits in the owner's local folder, but `*.vsix` is git-ignored, so a
  fresh clone must run `npm run package` first.
- Before publishing: `publisher` in `package.json` is still `your-publisher-id`, and the
  `repository` / `bugs` / `homepage` URLs use the old repo name `lumina-vscode-extension`
  (the repo is now `lumina-vscode-theme-extension`). So the "From the Marketplace" install
  below does not work yet. Use a `.vsix` or F5.
- No code, so no tests. No environment variables.

## Folder structure

```text
themes/        the two color themes (JSON): colors, tokenColors, semanticTokenColors
images/        icon.png (128x128, for the marketplace)
scripts/       make-icon.ps1 (PowerShell icon generator)
.github/       release.yml: package and publish on a v* tag
package.json   extension manifest (contributes.themes) and vsce/ovsx scripts
QUICKSTART.md  dev, package and publish steps
```

## Prerequisites

- VS Code 1.90+ (or Cursor, Windsurf, VSCodium).
- Only to package or publish: Node.js 18+ and npm (no lockfile in the repo).

## Variants

| Theme               | Mode  | Vibe                                   |
|---------------------|-------|----------------------------------------|
| **Lumina Midnight** | Dark  | Deep blue-black, calm, cyan highlights |
| **Lumina Daylight** | Light | Clean cool-white, crisp contrast       |

## Features

- 🎨 **Designed palette** — a small, consistent color system, not random per-token picks.
- 🧠 **Semantic highlighting** — uses the language server's real understanding of your code.
- 🖥️ **Full workbench theming** — editor, sidebar, tabs, status bar, panels, menus, widgets.
- 🌈 **Bracket pair colorization** — six cycling accent colors.
- 💻 **Themed integrated terminal** — full 16-color ANSI palette.
- 🔀 **Git decorations & diffs** — added / modified / deleted colors throughout.
- ☀️🌙 **Dark *and* light** from one coherent palette.

## The Palette

**Dark (Lumina Midnight)**

| Role       | Hex        |
|------------|------------|
| Background | `#0e1420`  |
| Foreground | `#c8d3e6`  |
| Accent     | `#22d3ee`  |
| Keyword    | `#82aaff`  |
| String     | `#9ece6a`  |
| Function   | `#7dd3fc`  |
| Type       | `#5eead4`  |
| Number     | `#ff9e64`  |

**Light (Lumina Daylight)**

| Role       | Hex        |
|------------|------------|
| Background | `#f8fafd`  |
| Foreground | `#2b3854`  |
| Accent     | `#0891b2`  |
| Keyword    | `#2563eb`  |
| String     | `#15803d`  |
| Function   | `#1063a6`  |
| Type       | `#0f766e`  |
| Number     | `#b45309`  |

## Install

**From the Marketplace / Open VSX:** search **"Lumina"** in the Extensions view,
install, then pick it via `Ctrl/Cmd+K Ctrl/Cmd+T` → **Lumina Midnight** or
**Lumina Daylight**.

**From a .vsix** (build it with `npm run package`): Extensions view > `...` menu > **Install from VSIX...** >
pick `lumina-1.0.0.vsix`. Or: `code --install-extension lumina-1.0.0.vsix`.

**From source (development):** clone the repo, open the folder in VS Code and press **F5** to launch
an Extension Development Host with the theme loaded. Select it with
`Ctrl/Cmd+K Ctrl/Cmd+T`.

## Recommended settings

For the best look, enable semantic highlighting and bracket colorization (both on by
default in recent VS Code):

```jsonc
{
  "editor.semanticHighlighting.enabled": true,
  "editor.bracketPairColorization.enabled": true,
  "editor.guides.bracketPairs": "active"
}
```

## Tweaking the colors

All colors live in [`themes/`](themes/). Edit a value, save, then reload the
Extension Development Host (`Ctrl/Cmd+R`) to see it instantly. See
[QUICKSTART.md](QUICKSTART.md) for the full dev/publish loop.

## Build and publish

```bash
npm install
npm run package          # vsce package -> lumina-<version>.vsix
npm run publish:vsce     # VS Code Marketplace (needs a publisher and a token)
npm run publish:ovsx     # Open VSX (needs a token)
```

Step by step: [QUICKSTART.md](QUICKSTART.md) and [docs/how-to-run.md](docs/how-to-run.md).

## Secrets (release workflow only)

There is no `.env`. The GitHub release workflow needs two repository secrets:

| Name | Required | What it is | Where to get it |
|---|---|---|---|
| `VSCE_PAT` | to publish to the VS Code Marketplace | Azure DevOps personal access token, Marketplace "Manage" scope | dev.azure.com > User settings > Personal access tokens |
| `OVSX_TOKEN` | to publish to Open VSX | Open VSX access token | open-vsx.org > Settings > Access Tokens |

## License

[MIT](LICENSE)
