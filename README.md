# smart-ui-tester

A smart, label- and text-first UI test automation framework built on top of **Playwright** and **Pytest**. Designed so both **developers/SDETs** and **manual QAs** can write clean, readable, self-healing tests without fragile CSS selectors or XPaths.

## Key Features

- **User-Facing & Semantic Locators:** Automatically resolves elements by `<label>`, `placeholder`, `title`, `aria-label`, button/link `role`, or visible text.
- **Unique Attribute Fallback:** Matches `id`, `name`, `data-element-ref`, `data-testid`, `data-test`, `data-cy`, `data-qa`, plus custom `data-*` attributes (all case-insensitive).
- **Multi-File YAML / JSON Locator Registry:** Auto-loads `*locator*.yml`, `*locator*.yaml`, and `*locator*.json` files with 3-level namespacing (`Locator`, `Group.Locator`, and `filename.Group.Locator`) plus optional strict collision checking.
- **Smart Spatial Scoping (`near=`):** Disambiguates duplicate labels or buttons by walking up to the Lowest Common Ancestor shared with any `near` anchor.
- **Ordinal Selection (`index=`):** Target specific occurrences when identical elements appear in a list.
- **Iframe & Multi-Tab Context Managers:** Clean `with ui.frame(...)` and `with ui.new_tab(...)` blocks powered by the same unified resolver.
- **Visual Element Highlighting:** Floating overlay highlights every accessed element by default (with `--no-ui-highlight` option for CI).
- **Auto-Dismissing Popups:** Background handlers clear cookie banners and unexpected modals automatically.
- **Zero-Boilerplate Pytest Plugin:** Auto-registers the `ui` fixture, live `[UI]` console logs, and automatic failure screenshots & Playwright `.zip` traces.

## Documentation

* **[Plugin & Configuration Guide (`PLUGIN.md`)](https://github.com/je0rge/smart-ui-tester-docs/blob/main/PLUGIN.md)** — CLI flags, `pyproject.toml` defaults, timeouts, viewports, and failure artifacts.
* **[UI Actions Reference (`UI_ACTIONS.md`)](https://github.com/je0rge/smart-ui-tester-docs/blob/main/UI_ACTIONS.md)** — Complete method list, `_resolve()` fallback order, `*locator*.yml` schema, iframes, and multi-tab helpers.

> **Offline Docs:** After installing via `pip install smart-ui-tester`, you can also read both guides directly in your terminal using `pytest --ui-docs`.

## Installation

```bash
pip install smart-ui-tester
playwright install chromium
```

## Quick Start

Create a test file (e.g., `tests/test_login.py`). No imports or `conftest.py` required:

```python
def test_user_login(ui):
    ui.open("https://your-app.com")

    ui.fill("Email Address", "qa_tester@example.com")
    ui.fill("Password", "SuperSecret123")
    ui.click("Sign In")

    ui.verify_visible("Welcome to your Dashboard")
```

Run your tests:

```bash
pytest --headed
```

## Multi-File Locator Registry (`*locator*.yml` / `.json`)

Any `.yml`, `.yaml`, or `.json` file containing `locator` in its filename (e.g., `login_locators.yml`, `checkout_locator.json`) is auto-discovered and loaded:

```yaml
attributes:
  - data-automation-id
  - data-e2e

popups:
  "We value your privacy": "Accept All"

locators:
  Login:
    Submit Button: "button#login-submit"
    Profile Avatar: "header img.user-avatar"
```

Use short names, group namespaces, or file-prefixed namespaces in tests:

```python
ui.click("Profile Avatar")
ui.click("Login.Submit Button")
ui.click("login_locators.Login.Submit Button")
```

## CLI & Configuration Options

```bash
pytest --headed --slowmo=400 --viewport=1920x1080 --ui-timeout=15000
```

| Flag | INI Option | Default | Description |
| :--- | :--- | :--- | :--- |
| `--ui-timeout` | — | `10000` | Default timeout in milliseconds |
| `--viewport` | — | `1280x720` | Browser viewport (`WIDTHxHEIGHT`) |
| `--ui-registry` | — | Auto-scan | Comma-separated files, folders, or globs |
| `--ui-attributes` | `ui_attributes` | Built-in list | Extra HTML/`data-*` attributes to match |
| `--no-ui-highlight` | `ui_highlight` | Enabled (`True`) | Disable floating element highlight |
| — | `ui_strict_registry` | `false` | Raise error if duplicate locator keys conflict |
| `--ui-docs` | — | — | Print bundled `PLUGIN.md` and `UI_ACTIONS.md` docs |

## Offline Documentation

After installing `smart-ui-tester`, view the complete guides anytime in your terminal:

```bash
pytest --ui-docs
pytest --ui-docs=plugin
pytest --ui-docs=actions
```
