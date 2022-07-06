# Quartz Development Guide
This guide will teach you how to set up the development environment on Quartz.\
This assumes you are using VSCode as your editor.

## Prerequisites
1. Install [devkitPro](https://devkitpro.org/wiki/Getting_Started) for your respective platform.
2. Install `switch-dev` package using devkitPro-pacman on Unix platforms or select Switch in the windows installer.

## Setup
Install these extensions
* [C/C++ Extension Pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools-extension-pack)
* [clangd](https://marketplace.visualstudio.com/items?itemName=llvm-vs-code-extensions.vscode-clangd)

### Clangd
Clangd 14 has a known issue when recognizing headers, you could use an older version of clang or download the [snapshot release](https://github.com/clangd/clangd/releases).\
If using the snapshot build change the `clangd.path` option in VSCode JSON settings to point toward the clangd binary.

**Configuring clangd properly**
1. Open the command palette (CTRL+SHIFT+P)
2. Open `clangd: Open user configuration file`
3. Paste
```yaml
---

If:
  PathMatch: /opt/devkitpro/.* # Change this to the devkitPro path if you are on windows

CompileFlags:
  Add: [-D__DEVKITA64__]
  Remove: [-mtp=*]
```

### Active Kit
Change the cmake active kit to `devkitPro`
## Write code
Everything else is taken care of by the toolchain file and the configurations in `.vscode`.