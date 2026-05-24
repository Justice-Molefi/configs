
## Install

**Requirements:** Node.js and `vsce` installed globally.

```bash
npm install -g @vscode/vsce
```

Clone the repo and package it:

```bash
git clone https://github.com/you/just-theme
cd just-theme
vsce package
```

Then in VS Code: `Ctrl+Shift+P` → `Extensions: Install from VSIX` → select `just-theme-1.0.0.vsix`.

Activate via `Ctrl+K Ctrl+T` → **Just**.

## Update

Pull the latest changes and repackage:

```bash
git pull
vsce package
```

Reinstall from VSIX — VS Code will replace the existing version.