# Pytest Plugin & Configuration Guide (`smart_ui_tester.plugin`)

`smart-ui-tester` registers itself automatically as a Pytest plugin via the `pytest11` entry point. Installing the package immediately enables the `ui` fixture, CLI options, live step logging, and failure artifact collection across any repository.

---

## 1. Provided Fixtures

### `ui` (Function-Scoped)
Injects an initialized `UIActions` instance bound to Playwright's `page` fixture:
- Applies `--ui-timeout` to Playwright action and navigation defaults.
- Auto-discovers and loads all `*locator*.yml`, `*locator*.yaml`, and `*locator*.json` files (or `--ui-registry` paths), merging custom `attributes:`, `popups:`, and 3-level namespaced `locators:`.
- Starts Playwright tracing (`screenshots=True`, `snapshots=True`, `sources=True`) before each test.
- On test failure (`setup` or `call` phase), captures a full-page screenshot (`test-results/<test_name>.png`) and saves the trace archive (`test-results/<test_name>_trace.zip`).
- Discards trace data on passing tests to save disk space.

### `browser_context_args` (Session-Scoped)
Configures the browser viewport size from `--viewport` (`WIDTHxHEIGHT`, default `1280x720`) across all tests in the session.

---

## 2. CLI Options, INI Settings & Environment Variables

| CLI Flag | `pyproject.toml` INI | Env Variable | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `--ui-timeout` | — | `UI_TIMEOUT` | `10000` | Default timeout (ms) for actions and assertions |
| `--viewport` | — | `UI_VIEWPORT` | `1280x720` | Viewport dimensions formatted as `WIDTHxHEIGHT` |
| `--ui-registry` | — | `UI_REGISTRY` | Auto-discovery | File, folder, glob, or comma-separated paths to `*locator*.yml`/`.json` |
| `--ui-attributes` | `ui_attributes` | `UI_ATTRIBUTES` | `[]` | Extra HTML/`data-*` attributes appended to defaults |
| `--no-ui-highlight` | `ui_highlight` | `UI_HIGHLIGHT` | `True` (enabled) | Disables floating red/gold highlight overlays |
| — | `ui_strict_registry` | — | `False` | Fails immediately if two files define conflicting selectors for the same key |
| `--ui-docs` | — | — | `None` | Prints bundled docs (`all`, `plugin`, or `actions`) and exits |
| `--headed` | `addopts` | — | Headless | Built-in `pytest-playwright` flag to show browser UI |
| `--browser` | `addopts` | — | `chromium` | Built-in `pytest-playwright` flag (`chromium`, `firefox`, `webkit`) |
| `--slowmo` | `addopts` | — | `0` | Built-in `pytest-playwright` delay (ms) between actions |

---

## 3. Recommended `pyproject.toml` Setup for Test Projects

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "--browser chromium --headed --slowmo 300 --viewport=1920x1080 --ui-timeout=15000"
ui_highlight = true
ui_strict_registry = false
ui_attributes = [
    "data-automation-id",
    "data-e2e",
]
```

### Overriding for Fast Headless CI/CD

```bash
pytest -o addopts="--browser chromium --viewport=1920x1080 --ui-timeout=10000" --no-ui-highlight
```

---

## 4. Multi-File Registry Discovery & Strict Collision Mode

When `--ui-registry` is not explicitly passed, the plugin recursively scans the project (ignoring `.venv`, `venv`, `.git`, `node_modules`, `dist`, `build`, and `__pycache__`) for any `.yml`, `.yaml`, or `.json` file whose stem contains `locator` (case-insensitive).

- **Default (`ui_strict_registry = false`):** Logs a `[UI REGISTRY]` warning identifying both conflicting filenames when a short or group key is overridden, while preserving unique `filename.Group.Locator` keys.
- **Strict (`ui_strict_registry = true`):** Raises a `ValueError` immediately at test setup if two files define different selectors for the same key.

---

## 5. Inspecting Failure Artifacts

When any test fails, open the saved Playwright trace file to inspect DOM snapshots, network requests, console logs, and screenshots step-by-step:

```bash
playwright show-trace test-results/<test_name>_trace.zip
```
