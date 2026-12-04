# smart-ui-tester

A label-, text-, and attribute-driven UI test automation framework built on top of **Playwright** and **Pytest**. Designed so both manual QAs and developers can write clean, resilient tests without fragile CSS selectors or XPaths.

## Documentation

* **[Plugin & Configuration Guide (`PLUGIN.md`)](https://github.com/je0rge/smart-ui-tester/tree/main/src/smart_ui_tester/docs/PLUGIN.md)** — CLI flags, `pyproject.toml` defaults, timeouts, viewports, and failure artifacts.
* **[UI Actions Reference (`UI_ACTIONS.md`)](https://github.com/je0rge/smart-ui-tester/tree/main/src/smart_ui_tester/docs/UI_ACTIONS.md)** — Complete method list, `_resolve()` fallback order, `*locator*.yml` schema, iframes, and multi-tab helpers.

> **Offline Docs:** After installing via `pip install smart-ui-tester`, you can also read both guides directly in your terminal using `pytest --ui-docs`.

## Installation

```bash
pip install smart-ui-tester
playwright install chromium
```

## Quick Start

No `conftest.py` or imports are required—the `ui` fixture is auto-registered with Pytest:

```python
def test_user_login(ui):
    ui.open("https://your-app.com/login")
    ui.fill("Email Address", "qa@example.com")
    ui.fill("Password", "SuperSecret123")
    ui.click("Sign In")
    ui.verify_visible("Welcome back!")
```

## Key Features

- **Unified `_resolve()` Engine:** Matches elements by `<label>`, `placeholder`, `title`, `aria-label`, visible text, `id`, `name`, `data-testid`, `data-element-ref`, or custom `data-*` attributes (all case-insensitive).
- **Tag-Agnostic `near=` Scoping:** Disambiguates duplicate labels/buttons by finding the Lowest Common Ancestor container (e.g., `ui.click("Edit", near="Billing Address")`).
- **YAML / JSON Locator Registry (`*locator*.yml` / `*locator*.json`):** Automatically discovers and loads any `.yml`, `.yaml`, or `.json` file containing `locator` in its filename.
- **Iframes & Popups Context Managers:** Clean `with ui.frame("...")` and `with ui.new_tab("...")` scoping with automatic cleanup.
- **Visual Element Highlighting:** Enabled by default (`--no-ui-highlight` to disable).
- **Failure Artifacts:** Automatically captures full-page screenshots and Playwright trace `.zip` files in `test-results/` on failure.

## Sample `app_locators.yml`

```yaml
attributes:
  - data-automation-id
  - data-e2e

popups:
  "We value your privacy": "Accept All"

locators:
  Header:
    Profile Avatar: "header img.user-avatar"
  Checkout:
    Payment Frame: "iframe[name^='__privateStripeFrame']"
```

## CLI Flags

```bash
pytest --headed --slowmo 400 --viewport=1920x1080 --ui-timeout=15000
pytest --browser firefox --no-ui-highlight
```
