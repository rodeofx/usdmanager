# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

USD Manager is a PyQt/PySide desktop application for browsing, editing, and managing text-based files (primarily Pixar USD, but any hierarchical text format) that reference other files. It behaves like a hybrid web browser + text editor: clickable file-path links, an address bar with history, tabbed browsing, and syntax highlighting.

It uses the [Qt.py](https://github.com/mottosso/Qt.py) compatibility shim, so all Qt imports go through `from Qt.QtWidgets import ...` etc. — **never import `PyQt5`/`PySide2` directly**. The code must run unchanged on PyQt4, PyQt5, PySide, and PySide2. Branch on `Qt.IsPySide2`, `Qt.IsPyQt5`, etc. when binding-specific behavior is needed.

## Commands

```bash
# Install (personal dev install)
python setup.py install --user
pip install -r docs/requirements.txt

# Run the app
usdmanager                 # after install
python -c "from usdmanager import run; run()"   # without install
usdmanager shot.usd        # open file(s) directly
usdmanager -debug          # verbose logging (-info for less)
usdmanager -theme dark     # override saved theme preference

# Build docs (run before submitting doc changes)
sphinx-build -b html docs/ docs/_build
```

There is **no test suite and no linter configured** in this repo. The contributing guide specifies PEP 8 with these project conventions: 4-space indents (no tabs), ~120-char lines, `\n` line endings. Naming follows Qt conventions — `CapitalizedWords` classes, `mixedCase` methods/variables, `UPPER_CASE` global constants (avoid `names_with_underscores` elsewhere).

## Architecture

The entry point is `usdmanager/__init__.py` `run()` → `App` (a `QtCore.QObject`, not a window). `App.run()` parses argv, loads `config.json`, builds the `DEFAULTS` preferences dict, sets up icon themes, and instantiates `UsdMngrWindow` (defined in the same file, ~5000 lines — the bulk of the app). UI layout comes from the Qt Designer `.ui` files (`main_window.ui`, etc.), loaded at runtime.

Key collaborating classes, all in `__init__.py`: `BrowserTab` (one open file; owns a text widget + highlighter + parser), `TabWidget`/`TabBar`, `TextBrowser` (read/link-navigation mode) and `TextEdit` (editing mode), `AddressBar`, `RecentFile`, and `Settings` (a `QSettings` subclass with `boolValue()` to work around bool-as-string storage).

### Three pluggable, dynamically-discovered subsystems

All three are loaded at startup by scanning a package directory via `utils.findModules(subdir)`, which `glob`s `*.py` (skipping `_`/`~` prefixes) and imports each. **To add support for a new file type, you drop a new module into the relevant directory — no central registration.**

1. **Parsers** (`usdmanager/parsers/`) — subclass `parser.AbstractExtParser` (which extends `FileParser`). Parsers turn file text into clickable HTML links via a compiled regex. Set the class `exts` tuple for simple extension matching, or override `acceptsFile()` for complex logic. A parser may declare `self.plugins` (a list of `addAction` arg-tuples) to inject items into the **Commands** menu when that file type is active — e.g. `parsers/usd.py` adds "Open in usdview...". The default/fallback parser is excluded from the custom-parser scan. See `parsers/usd.py` and `parsers/log.py`.

2. **Highlighters** (`usdmanager/highlighters/`) — subclass `highlighter.MasterHighlighter`; discovered via `highlighter.findHighlighters()`. Set the class `extensions` list. One `MasterHighlighter` per language holds shared rules; per-document `highlighter.Highlighter` instances reference it. Existing: `usd`, `lua`, `python`, `xml`.

3. **Plugins** (`usdmanager/plugins/`) — subclass `plugins.Plugin`, constructed with the main window as parent. Free-form UI extension (add menus, actions, etc.). Note: plugins reach deep into `UsdMngrWindow` internals, so they can break across releases.

### Configuration

`usdmanager/config.json` (loaded via `resource_filename`) holds site-customizable defaults: `defaultPrograms` (extension → external command, or `""` to open in-app), `diffTool`, `textEditor`, `usdview` command, and icon `iconTheme`/`iconThemes`/`themeSearchPaths`. User preferences are stored separately via `QSettings`. The `$EDITOR` env var overrides the configured `textEditor`. See `docs/development.md` for the full key list.

Icons come from system icon themes (freedesktop standard names); the bundled default set is `crystal_small` (PyPI). Bundled image resources are compiled into `images_rc.py` from `images.qrc` (and `plugins/images_rc.py` from `plugins/images.qrc`) using `pyrcc`; edit the `.qrc` then regenerate the `_rc.py`.

### USD specifics

USD crate (binary) files are converted to temporary ASCII via `usdcat` (see `utils.generateTemporaryUsdFile`); `App.fileCache` maps original→temp paths to avoid reconverting when the cache is still newer. A USD install is recommended but not required — without it, crate files and USD path resolvers are unavailable.

## Contributing constraints

- This is a fork of DreamWorks Animation's `usdmanager`. Upstream PRs target the `dev` branch, must be rebased + squashed, and **every commit must be `Signed-off-by`** (`git commit --signoff`) per the Apache 2.0 / DCO requirement.
- New source files need the Apache 2.0 license boilerplate header (copy from any existing `.py`).
