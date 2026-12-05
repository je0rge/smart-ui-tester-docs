# Smart UI Tester (`smart-ui-tester`)

A smart hybrid **Playwright + Pytest** UI automation framework that locates web elements primarily by their **visible label, placeholder, accessible role, or text**, while seamlessly falling back to **unique HTML/`data-*` attributes**, **tag-agnostic `near` spatial scoping**, and **auto-discovered `*locator*.yml`/`.json` registries** for unlabeled elements.

Designed so **manual QAs** can write clean, readable, English-like tests while **developers/SDETs** retain full Playwright and Python power.

---

## Key Features

- **User-Facing & Semantic Locators:** Automatically resolves elements by `<label>`, `placeholder`, `title`, `aria-label`, button/link `role`, or visible text.
- **Unique Attribute Fallback:** Matches `id`, `name`, `data-element-ref`, `data-testid`, `data-test`, `data-cy`, `data-qa`, plus custom `data-*` attributes (all case-insensitive).
- **Multi-File YAML / JSON Locator Registry (`locators/`):** Auto-discovers `*locator*.yml`, `*locator*.yaml`, and `*locator*.json` files inside your project's `locators/` directory with 3-level namespacing (`Locator`, `Group.Locator`, `filename.Group.Locator`) and distinct `[UI REGISTRY CONFLICT]` vs. `[UI REGISTRY DUPLICATE]` warnings.
- **Smart Spatial Scoping (`near=`):** Disambiguates duplicate labels or buttons by walking up to the Lowest Common Ancestor shared with any `near` anchor.
- **Ordinal Selection (`index=`):** Target specific occurrences when identical elements appear in a list.
- **Iframe & Multi-Tab Context Managers:** Clean `with ui.frame(...)` and `with ui.new_tab(...)` blocks powered by the same unified resolver.
- **Visual Element Highlighting:** Floating overlay highlights every accessed element by default (with `--no-ui-highlight` option for CI).
- **Auto-Dismissing Popups:** Background handlers clear cookie banners and unexpected modals automatically.
- **Zero-Boilerplate Pytest Plugin:** Auto-registers the `ui` fixture, live `[UI]` console logs, and automatic failure screenshots & Playwright `.zip` traces.

---

## Documentation

* **[Plugin & Configuration Guide (`PLUGIN.md`)](https://github.com/je0rge/smart-ui-tester-docs/blob/main/PLUGIN.md)** — CLI flags, `pyproject.toml` defaults, timeouts, viewports, and failure artifacts.
* **[UI Actions Reference (`UI_ACTIONS.md`)](https://github.com/je0rge/smart-ui-tester-docs/blob/main/UI_ACTIONS.md)** — Complete method list, `_resolve()` fallback order, `*locator*.yml` schema, iframes, and multi-tab helpers.

> **Offline Docs:** After installing via `pip install smart-ui-tester`, you can also read both guides directly in your terminal using `pytest --ui-docs`.

---

## Installation

```bash
pip install smart-ui-tester
playwright install chromium
```

---

## Quick Start (Zero Boilerplate)

Once installed, Pytest automatically registers the `ui` fixture—no `conftest.py` or imports required:

```python
# tests/test_login.py
def test_user_can_login(ui):
    ui.open("https://your-app.com/login")

    # Locate by visible label, placeholder, or text
    ui.fill("Email Address", "qa_tester@example.com")
    ui.fill("Password", "SuperSecret123")
    ui.click("Sign In")

    ui.verify_visible("Welcome to your Dashboard")
```

Run with a visible browser window and slow-motion debugging:

```bash
pytest --headed --slowmo 300
```

---

## How Element Resolution Works (`_resolve`)

Every action and assertion routes through a single unified resolver in this exact order:

1. **Project Locator Registry (`*locator*.yml` / `.json`):** Case-insensitive lookup for friendly names (supports `Locator`, `Group.Locator`, and `filename.Group.Locator` namespaces).
2. **Explicit CSS / XPath Selectors:** Any identifier prefixed with `#`, `.`, `/`, `[` or `(`.
3. **User-Facing & Accessibility Locators:** `get_by_label()`, `get_by_placeholder()`, `get_by_title()`, `get_by_test_id()`, `get_by_role("button")`, `get_by_role("link")`, and `get_by_text()`.
4. **Case-Insensitive HTML & `data-*` Attributes:** Matches `[id="..." i]`, `[name="..." i]`, `[data-element-ref="..." i]`, `[data-testid="..." i]`, `[data-test="..." i]`, `[data-cy="..." i]`, `[data-qa="..." i]`, plus any custom attributes configured via YAML, CLI, or `pyproject.toml`.

---

## Self-Healing Locators

When a CSS/XPath selector stored in `locators/*locator*.yml` breaks after a UI refactor, `smart-ui-tester` automatically falls back to resolving the element by its friendly locator name (label, text, or `data-*` attribute), computes a fresh resilient selector from the live DOM, and logs a `[UI HEALED]` warning:

```bash
# Default (enabled in memory for CI/CD safety): keeps tests green and logs [UI HEALED] warnings
pytest

# Local development: automatically overwrite broken selectors in locators/*.yml with healed ones
pytest --ui-heal-save

# Disable self-healing completely
pytest --no-ui-heal
```

---

## Handling Unlabeled Elements, Duplicates & Scopes

### 1. Multi-File `*locator*.yml` / `.json` Registry
Any `.yml`, `.yaml`, or `.json` file in your project `locators/` folder containing `locator` in its filename (e.g., `locators/app_locators.yml`, `locators/checkout_locator.json`) is **auto-discovered and loaded** before every test:

```yaml
# app_locators.yml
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
    Submit Button: "button#pay-now"
```

Use them in your tests via short name, group namespace, or file namespace:

```python
def test_checkout(ui):
    ui.open("https://your-app.com/checkout")
    ui.click("Profile Avatar")
    ui.click("Checkout.Submit Button")
```

#### Duplicate & Conflict Diagnostics
* **`[UI REGISTRY CONFLICT]`:** Logged when two files define the same locator name with **different** selectors.
* **`[UI REGISTRY DUPLICATE]`:** Logged when two files define the same locator name with the **exact same** selector.
* Enable **Strict Mode** (`--ui-strict-registry`, `UI_STRICT_REGISTRY=true`, or `ui_strict_registry = true` in `pyproject.toml`) to fail fast with a `ValueError` on any conflict or redundant duplicate.

### 2. Disambiguating Duplicate Elements (`near=` and `index=`)
```python
# Tag-agnostic Lowest Common Ancestor scoping (works with any identifier type)
ui.click("Edit", near="Billing Address")
ui.fill("Quantity", "2", near="product-card-101")

# Ordinal indexing (0-based)
ui.click("Add to Cart", index=2)
```

### 3. Iframes & Multi-Tab Context Managers
```python
with ui.frame("Payment Frame"):
    ui.fill("Card Number", "4242424242424242")

with ui.new_tab("Terms & Conditions"):
    ui.verify_visible("User Agreement")
```

---

## CLI Flags, INI Options & Environment Variables

| CLI Flag | `pyproject.toml` INI | Env Variable | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `--ui-timeout` | — | `UI_TIMEOUT` | `10000` | Default action & assertion timeout (ms). |
| `--viewport` | — | `UI_VIEWPORT` | `1280x720` | Browser viewport size (`WIDTHxHEIGHT`). |
| `--ui-registry` | — | `UI_REGISTRY` | Auto-discover | Path, folder, or glob for `*locator*` files. |
| `--ui-attributes` | `ui_attributes` | `UI_ATTRIBUTES` | Built-in list | Extra HTML/`data-*` attributes to match. |
| `--ui-strict-registry` | `ui_strict_registry` | `UI_STRICT_REGISTRY` | `false` | Raise `ValueError` on duplicate/conflicting locators. |
| `--no-ui-highlight` | `ui_highlight` | `UI_HIGHLIGHT` | Highlight ON | Disable floating red/gold highlight overlays. |
| `--ui-docs` | — | — | `None` | Print bundled docs (`all`, `plugin`, `actions`). |
| `--headed` | `addopts` | — | Headless | Run browser in visible headed mode. |
| `--browser` | `addopts` | — | `chromium` | Target browser (`chromium`, `firefox`, `webkit`). |
| `--slowmo` | `addopts` | — | `0` | Delay in ms between Playwright actions. |
| `--no-ui-heal` | `ui_auto_heal` (`true`) | `UI_AUTO_HEAL` | Disable automatic self-healing fallback when a registry selector breaks |
| `--ui-heal-save` | `ui_auto_heal_save` (`false`) | `UI_AUTO_HEAL_SAVE` | Persist healed selectors back into their source `*locator*.yml`/`.json` file |

---

## Offline Documentation

After installing `smart-ui-tester`, view the complete guides anytime in your terminal:

```bash
pytest --ui-docs
pytest --ui-docs=plugin
pytest --ui-docs=actions
```
