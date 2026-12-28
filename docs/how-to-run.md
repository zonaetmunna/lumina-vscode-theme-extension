# How to run

Last checked: 28 Dec 2026 (by reading the code; not run)

## 1. Tools

- VS Code 1.90+ (or Cursor / Windsurf / VSCodium)
- Only for packaging: Node.js 18+ and npm

## 2. Try the theme from source

```bash
git clone https://github.com/zonaetmunna/lumina-vscode-theme-extension.git
code lumina-vscode-theme-extension
```

1. In that window press F5. A second window ("Extension Development Host") opens with Lumina loaded.
2. In the new window: `Ctrl+K Ctrl+T` (Mac: `Cmd+K Cmd+T`) and pick Lumina Midnight or Lumina Daylight.
3. Edit a color in `themes/*.json`, save, and press `Ctrl+R` in the dev host window to reload.

## 3. Package and install a .vsix

`*.vsix` files are git-ignored, so build one first:

```bash
npm install
npm run package                              # -> lumina-1.0.0.vsix
code --install-extension lumina-1.0.0.vsix
```

## 4. Publish (later)

1. Set a real `publisher` in `package.json` and fix the repository URLs.
2. Follow [../QUICKSTART.md](../QUICKSTART.md) sections 5 and 6 (tokens, `vsce publish`, `ovsx publish`, or push a `v*` tag for the workflow).

## Troubleshooting

- F5 does nothing: open the repo folder itself (the one with `package.json`) as the workspace.
- `vsce package` complains about the publisher or a missing repository field: see step 4.1.
- `make-icon.ps1` needs PowerShell (`pwsh`). On Linux you can install it, or drop in your own 128x128 `images/icon.png`.
