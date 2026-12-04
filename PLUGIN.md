# Smart UI Tester — Pytest Plugin Guide (`PLUGIN.md`)

`smart_ui_tester.plugin` is registered via the `pytest11` entry point in `pyproject.toml`. Once installed, Pytest loads it automatically across any test repository without requiring a `conftest.py`.

---

## 1. Provided Fixtures

### `ui` (Function-Scoped)
Injects an initialized `UIActions` instance bound to Playwright's `page` fixture:
1. Configures global action and navigation timeouts from `--ui-timeout` / `UI_TIMEOUT`.
2. Merges `DEFAULT_ID_ATTRIBUTES` with custom attributes from `ui_attributes` / `--ui-attributes`.
3. Applies `ui_strict_registry` / `--ui-strict-registry` / `UI_STRICT_REGISTRY` collision rules.
4. Auto-discovers and loads all `*locator*.yml`, `*locator*.yaml`, and `*locator*.json` files from `pytestconfig.rootpath` (or loads the explicit path/glob passed to `--ui-registry`).
5. Starts Playwright tracing (`screenshots=True, snapshots=True, sources=True`).
6. **On Test Failure:** Saves a full-page screenshot (`test-results/<test_name>.png`) and a Playwright trace archive (`test-results/<test_name>_trace.zip`), and attaches the screenshot to `pytest-html` if installed.
7. **On Test Pass:** Discards the trace automatically to save disk space.

### `browser_context_args` (Session-Scoped)
Overrides Playwright's session context arguments to apply the configured `--viewport` (`WIDTHxHEIGHT`).

---

## 2. Configuration Reference (CLI, INI & Environment Variables)

| CLI Flag | `pyproject.toml` INI Key | Environment Variable | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `--ui-timeout=<ms>` | — | `UI_TIMEOUT` | `10000` | Global timeout in milliseconds for actions and assertions. |
| `--viewport=<WxH>` | — | `UI_VIEWPORT` | `1280x720` | Viewport dimensions (e.g., `1920x1080`, `390x844`). |
| `--ui-registry=<path>` | — | `UI_REGISTRY` | Auto-scan root | Comma-separated files, directories, or glob patterns for `*locator*` files. |
| `--ui-attributes=<list>` | `ui_attributes = [...]` | `UI_ATTRIBUTES` | Built-in list | Comma-separated extra HTML/`data-*` attributes to match. |
| `--ui-strict-registry` | `ui_strict_registry = true` | `UI_STRICT_REGISTRY` | `false` | Fail immediately with `ValueError` on duplicate or conflicting locator keys. |
| `--no-ui-highlight` | `ui_highlight = false` | `UI_HIGHLIGHT` | `true` (ON) | Disables visual floating highlight boxes on interacted elements. |
| `--ui-docs[=topic]` | — | — | `None` | Prints bundled docs (`all`, `plugin`, or `actions`) and exits. |
| `--headed` | `addopts = "--headed"` | — | Headless | Runs tests in a visible browser window. |
| `--browser=<name>` | `addopts = "--browser ..."` | — | `chromium` | Selects browser engine (`chromium`, `firefox`, `webkit`). |
| `--slowmo=<ms>` | `addopts = "--slowmo ..."` | — | `0` | Slows down Playwright operations by `<ms>` milliseconds. |

---

## 3. Sample Project `pyproject.toml` Setup

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "--browser chromium --headed --slowmo 300 --viewport=1920x1080 --ui-timeout=15000"
ui_highlight = true
ui_strict_registry = true
ui_attributes = [
    "data-automation-id",
    "data-e2e",
]
```

### Overriding for CI/CD Pipelines
```bash
UI_STRICT_REGISTRY=true pytest -o addopts="--browser chromium --viewport=1920x1080 --ui-timeout=10000" --no-ui-highlight
```

---

## 4. Registry Auto-Discovery & Duplicate Diagnostics

When `--ui-registry` is not explicitly specified, the plugin scans `pytestconfig.rootpath` recursively (ignoring `.venv`, `venv`, `.git`, `__pycache__`, `node_modules`, `dist`, and `build`) for any `.yml`, `.yaml`, or `.json` file whose filename contains `locator` (case-insensitive).

### Diagnostic Warning Tags
* **`[UI REGISTRY CONFLICT]`:** Emitted when two files define the same locator key with **different** selectors (e.g., `'button#login'` vs. `'button#pay'`).
* **`[UI REGISTRY DUPLICATE]`:** Emitted when two files define the same locator key with **identical** selectors.

By default, both cases log a warning and the last-loaded file takes precedence for short/group keys (while `filename.Group.Locator` preserves both). When `--ui-strict-registry`, `UI_STRICT_REGISTRY=true`, or `ui_strict_registry = true` is enabled, either condition raises a `ValueError` immediately during test setup.

---

## 5. Inspecting Failure Artifacts

When any test fails, open the saved Playwright trace in `test-results/` to inspect DOM snapshots, network calls, console logs, and highlighted elements step-by-step:

```bash
playwright show-trace test-results/<test_name>_trace.zip
```
