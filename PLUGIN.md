# Smart UI Tester — Pytest Plugin Guide (`PLUGIN.md`)

`smart_ui_tester.plugin` is registered via the `pytest11` entry point in `pyproject.toml`. Once installed, Pytest loads it automatically across any test repository without requiring a `conftest.py`.

---

## 1. Auto-Registered Fixtures

### `ui` (Function Scope)
Injects an initialized `UIActions` instance into any test function (`def test_example(ui):`).

**Setup Lifecycle:**
1. Applies `--ui-timeout` (`UI_TIMEOUT`) to Playwright actions and page navigations.
2. Starts Playwright tracing (`screenshots=True`, `snapshots=True`, `sources=True`).
3. Merges built-in HTML/`data-*` attributes with `--ui-attributes` / `ui_attributes`.
4. Loads custom locators, attributes, and auto-popup rules:
   * If `--ui-registry` / `UI_REGISTRY` is provided, loads that explicit path, folder, or glob pattern.
   * Otherwise, automatically scans `<project_root>/locators/` (including nested subdirectories) for any `.yml`, `.yaml`, or `.json` file containing `locator` in its filename.
5. Applies `ui_strict_registry` / `--ui-strict-registry` (`UI_STRICT_REGISTRY`) rules during registry loading.

**Teardown Lifecycle:**
* **On Pass:** Discards trace recording to save disk space.
* **On Failure (Setup or Call):** Creates `test-results/` and saves:
  * `<test_name>.png` — Full-page screenshot of the active tab.
  * `<test_name>_trace.zip` — Full Playwright trace archive (also attached to `pytest-html` reports if installed).

### `browser_context_args` (Session Scope)
Configures every browser context with the `--viewport` (`UI_VIEWPORT`) dimensions (`WIDTHxHEIGHT`).

---

## 2. Configuration Reference

All options can be passed via CLI flags, configured permanently in `pyproject.toml`, or injected via environment variables in CI/CD:

| CLI Flag | `pyproject.toml` INI | Environment Variable | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `--ui-timeout` | *(via `addopts`)* | `UI_TIMEOUT` | `10000` | Global timeout in milliseconds |
| `--viewport` | *(via `addopts`)* | `UI_VIEWPORT` | `1280x720` | Viewport dimensions as `WIDTHxHEIGHT` |
| `--ui-registry` | *(via `addopts`)* | `UI_REGISTRY` | *(auto `locators/`)* | Explicit path, folder, or glob for `*locator*` files |
| `--ui-attributes` | `ui_attributes` (list) | `UI_ATTRIBUTES` | `[]` | Comma-separated or list of extra `data-*` attributes |
| `--ui-strict-registry` | `ui_strict_registry` (bool) | `UI_STRICT_REGISTRY` | `false` | Fail immediately on duplicate/conflicting locators |
| `--no-ui-highlight` | `ui_highlight` (bool) | `UI_HIGHLIGHT` | `true` | Disable floating red/gold highlight overlay |
| `--ui-docs` | — | — | — | Print bundled docs (`all`, `plugin`, or `actions`) and exit |
| `--headed` | *(via `addopts`)* | — | `false` | Run browser with visible UI window |
| `--browser` | *(via `addopts`)* | — | `chromium` | Target browser (`chromium`, `firefox`, `webkit`) |
| `--slowmo` | *(via `addopts`)* | — | `0` | Slow down Playwright operations by N milliseconds |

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

### Auto-Discovery Rules (`locators/` Directory)
When `--ui-registry` is not explicitly set, the plugin scans `<project_root>/locators/` (including subfolders) for files matching:
* Extension: `.yml`, `.yaml`, or `.json`
* Filename: Contains `locator` (case-insensitive, e.g., `locators/login_locators.yml`, `locators/admin/modalLocator.json`)

Files outside `locators/` or files without `locator` in their name (such as `test_data.json` or `docker-compose.yml`) are safely ignored unless explicitly loaded via `--ui-registry` or `ui.load_registry()`.

### Conflict vs. Duplicate Warnings
* **`[UI REGISTRY CONFLICT]`:** Logged when two files define the same locator name with **different** selectors (e.g., `button#login` vs. `button#pay`).
* **`[UI REGISTRY DUPLICATE]`:** Logged when two files define the same locator name with the **exact same** selector.
* **Strict Mode (`ui_strict_registry = true` / `--ui-strict-registry` / `UI_STRICT_REGISTRY=true`):** Converts both `[UI REGISTRY CONFLICT]` and `[UI REGISTRY DUPLICATE]` into an immediate `ValueError` during fixture setup.

---

## 5. Inspecting Failure Artifacts

When any test fails, open the saved Playwright trace in `test-results/` to inspect DOM snapshots, network calls, console logs, and highlighted elements step-by-step:

```bash
playwright show-trace test-results/<test_name>_trace.zip
```
