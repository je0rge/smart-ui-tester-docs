# Pytest Plugin Documentation (`smart_ui_tester.plugin`)

The `smart_ui_tester` Pytest plugin automatically hooks into Pytest via the `pytest11` entry point. Once the package is installed, **no `conftest.py` or manual imports are required**—the `ui` fixture, CLI flags, live step logging, and failure artifact capture work out of the box.

---

## 1. How the Plugin Auto-Loads

In `pyproject.toml`, the plugin is registered under the `pytest11` entry point:

```toml
[project.entry-points.pytest11]
smart_ui_tester = "smart_ui_tester.plugin"
```

Whenever `pytest` starts, it automatically loads `src/smart_ui_tester/plugin.py` and exposes:
- The `ui` function-scoped fixture
- Custom CLI flags and `pyproject.toml` (`ini`) configuration options
- Session-level browser viewport configuration
- Real-time `[UI]` console step logging
- Automatic full-page screenshots and Playwright trace archives (`.zip`) on test failure

---

## 2. Provided Fixtures

### `ui` (Function-Scoped)
Injects an initialized `UIActions` instance bound to Playwright's `page` fixture.

```python
def test_example(ui):
    ui.open("https://example.com")
    ui.click("More information")
```

**What `ui` automatically performs on setup and teardown:**
1. **Timeouts:** Applies `--ui-timeout` (default `10000` ms) to default action and navigation timeouts.
2. **Custom Attributes:** Merges `DEFAULT_ID_ATTRIBUTES` with any attributes configured via `ui_attributes` (`pyproject.toml`) or `--ui-attributes` (CLI).
3. **Highlighting:** Enables visual element outlining (`True` by default unless `--no-ui-highlight` or `ui_highlight = false` is set).
4. **Auto-Discovery of Locator Files:** Loads the path passed to `--ui-registry`, or automatically scans the project directory for any `.yml`, `.yaml`, or `.json` file containing `locator` in its filename (e.g., `locators.yml`, `login_locators.yaml`, `checkout_locator.json`).
5. **Tracing & Failure Capture:** Starts Playwright tracing (`screenshots=True, snapshots=True, sources=True`) before the test. If setup or test execution fails, it saves:
   - `test-results/<test_name>.png` (full-page screenshot of the active tab)
   - `test-results/<test_name>_trace.zip` (Playwright Trace Viewer archive)
   - Automatically attaches the screenshot to `pytest-html` reports if `pytest-html` is installed.

### `browser_context_args` (Session-Scoped)
Extends `pytest-playwright`'s `browser_context_args` fixture to apply the `--viewport` dimensions (`WIDTHxHEIGHT`) across all browser contexts.

---

## 3. CLI Flags & Configuration Options

You can pass these options on the command line or configure them permanently in `pyproject.toml` / `pytest.ini`.

| CLI Flag | `pyproject.toml` (`ini`) | Environment Variable | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `--ui-timeout <ms>` | `addopts = "--ui-timeout=15000"` | `UI_TIMEOUT` | `10000` | Default timeout in milliseconds for actions and assertions. |
| `--viewport <WxH>` | `addopts = "--viewport=1920x1080"` | `UI_VIEWPORT` | `1280x720` | Browser viewport resolution (e.g., `1920x1080`, `390x844`). |
| `--ui-registry <paths>` | `addopts = "--ui-registry=locators/"` | `UI_REGISTRY` | Auto-scan `*locator*` | File path, directory, glob, or comma-separated list of `*locator*.yml`/`.json` files. |
| `--ui-attributes <list>` | `ui_attributes = ["data-e2e"]` | `UI_ATTRIBUTES` | `[]` (merged with defaults) | Extra HTML or `data-*` attributes matched by `_resolve()`. |
| `--no-ui-highlight` | `ui_highlight = false` | `UI_HIGHLIGHT=false` | Highlight enabled (`True`) | Disables the temporary red/gold visual outline on accessed elements. |

### Built-in `pytest-playwright` Flags Supported Alongside Plugin Options

| Flag | Example | Description |
| :--- | :--- | :--- |
| `--headed` | `pytest --headed` | Runs tests in a visible browser window instead of headless mode. |
| `--browser <name>` | `pytest --browser firefox` | Selects browser engine (`chromium`, `firefox`, or `webkit`). |
| `--slowmo <ms>` | `pytest --headed --slowmo 500` | Pauses `<ms>` milliseconds between Playwright actions for visual debugging. |

---

## 4. Recommended `pyproject.toml` Configuration

Teams using your package can configure defaults in their project's `pyproject.toml`:

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "--browser chromium --headed --slowmo 300 --viewport=1920x1080 --ui-timeout=10000"
ui_highlight = true
ui_attributes = [
    "data-automation-id",
    "data-e2e",
]
```

To run in **headless CI/CD mode** without modifying `pyproject.toml`:

```bash
pytest -o addopts="--browser chromium --viewport=1920x1080 --ui-timeout=10000" --no-ui-highlight
```

---

## 5. Viewing Failure Artifacts

When any test fails, open `test-results/` to inspect the screenshot or launch Playwright's interactive timeline viewer:

```bash
playwright show-trace test-results/<test_name>_trace.zip
```
