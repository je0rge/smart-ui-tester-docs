# `UIActions` API Reference (`smart_ui_tester.ui_actions`)

`UIActions` is the core automation engine injected via the `ui` fixture. Every action, assertion, wait, iframe switch, and popup trigger routes through a single unified `_resolve()` engine.

---

## 1. How `_resolve()` Finds Elements

When you pass an `identifier` string to any method, `_resolve()` evaluates candidates in this order:

1. **Custom Registry (`locators.yml` / `.json`):** Case-insensitive lookup against registered short names (`"Submit"`), group names (`"Login.Submit"`), and file-scoped names (`"login_locators.Login.Submit"`).
2. **Explicit CSS / XPath:** Direct selector evaluation if `identifier` starts with `#`, `.`, `/`, `[` , `(` (or `iframe` when targeting frames).
3. **Semantic & Accessibility Locators:**
   - `get_by_label(identifier)`
   - `get_by_placeholder(identifier)`
   - `get_by_title(identifier)`
   - `get_by_test_id(identifier)`
   - `get_by_role("button", name=identifier)`
   - `get_by_role("link", name=identifier)`
   - `get_by_text(identifier)`
4. **Case-Insensitive Unique HTML / `data-*` Attributes:** Matches `[attr="<identifier>" i]` across default attributes (`id`, `name`, `data-element-ref`, `data-testid`, `data-test`, `data-cy`, `data-qa`) plus any custom attributes configured via YAML, `pyproject.toml`, CLI, or `ui.add_id_attribute()`.

### Common Targeting Parameters
- **`near: str = None`**: Resolves `near` using the full `_resolve()` engine, then walks up `xpath=ancestor::*` to find the **Lowest Common Ancestor (LCA)** containing both `near` and the target element—working on any HTML tag or custom web component.
- **`index: int = 0`**: Zero-based index (`0` = first match, `1` = second match, `-1` = last match).
- **`timeout: int = None`**: Per-step timeout override in milliseconds.

---

## 2. Multi-File Locator Schema (`*locator*.yml` / `.json`)

```yaml
attributes:
  - data-automation-id
  - data-e2e

popups:
  "We value your privacy": "Accept All"
  "Session Expiring Soon": "Stay Signed In"

locators:
  Header:
    Profile Avatar: "header img.user-avatar"
    Notifications Bell: "[data-testid='notif-bell']"
  Checkout:
    Payment Frame: "iframe[name^='__privateStripeFrame']"
```

### 3-Level Namespacing & Duplicate Protection
Every grouped entry in a file (e.g., `Login` -> `Submit Button` inside `admin_login_locators.yml`) is automatically registered under three case-insensitive keys:
1. `"Submit Button"` (short name)
2. `"Login.Submit Button"` (group-scoped)
3. `"admin_login_locators.Login.Submit Button"` (file + group-scoped, guaranteed unique across files)

If two files define the same key with different selectors, `UIActions` logs a warning naming both source files (or raises `ValueError` when `ui_strict_registry = true`).

---

## 3. Complete Method Reference

### Registry & Configuration
- `ui.register(name, selector, source="code")` — Register a custom selector dynamically.
- `ui.load_registry(path_or_paths)` — Load a `*locator*.yml`/`.json` file, folder, glob, or comma-separated list.
- `ui.add_id_attribute(attr_name)` — Add a custom HTML/`data-*` attribute at runtime.
- `ui.set_timeout(timeout_ms)` — Update the default timeout mid-test.
- `ui.auto_dismiss_popup(popup_identifier, close_button_identifier)` — Register a background watcher that closes unexpected overlays whenever they block actions.

### Navigation & Page Control
- `ui.open(url)` — Navigate to `url`.
- `ui.reload()` — Reload the active page.
- `ui.go_back()` / `ui.go_forward()` — Browser history navigation.
- `ui.wait_for_url(url_pattern)` — Assert current URL matches string or regex.

### Mouse & Click Actions
- `ui.click(identifier, near=None, index=0, timeout=None)`
- `ui.double_click(identifier, near=None, index=0, timeout=None)`
- `ui.right_click(identifier, near=None, index=0, timeout=None)`
- `ui.hover(identifier, near=None, index=0, timeout=None)`
- `ui.drag_and_drop(source, target, near=None, timeout=None)`
- `ui.scroll_to(identifier, near=None, index=0, timeout=None)`

### Text Input & Keyboard Actions
- `ui.fill(identifier, value, near=None, index=0, timeout=None)` — Restricts matches to editable elements (`input`, `textarea`, `[contenteditable]`, `textbox`, `searchbox`, `combobox`) and masks sensitive fields (`pass`/`secret`) in logs.
- `ui.type_text(identifier, value, delay_ms=50, near=None, index=0, timeout=None)` — Types character-by-character.
- `ui.clear(identifier, near=None, index=0, timeout=None)` — Clears an editable field.
- `ui.press(identifier, key, near=None, index=0, timeout=None)` — Focuses an element and presses a key or shortcut (`"Enter"`, `"Control+A"`).
- `ui.press_key(key)` — Presses a key or shortcut globally on the active page.
- `ui.key_down(key)` / `ui.key_up(key)` — Holds or releases a modifier/navigation key (`"Shift"`, `"Control"`, `"ArrowDown"`).
- `ui.keyboard_type(text, delay_ms=50)` — Types directly into whatever element currently has focus.
- `ui.press_enter(identifier=None, near=None)` — Presses `Enter` on an element or globally.
- `ui.press_escape()` / `ui.press_tab()` — Global `Escape` or `Tab` key helpers.

### Forms, Dropdowns, Checkboxes & Files
- `ui.check(identifier, near=None, index=0, timeout=None)`
- `ui.uncheck(identifier, near=None, index=0, timeout=None)`
- `ui.select_option(identifier, option, near=None, index=0, timeout=None)` — Native `<select>` selection by label or value.
- `ui.select_dropdown(identifier, option_text, near=None, index=0, timeout=None)` — Smart dropdown handler supporting **both** native `<select>` elements and custom React/Vue/MUI dropdown triggers + option menus.
- `ui.upload_file(identifier, file_paths, near=None, index=0, timeout=None)`

### Iframes & Multi-Tab / Popup Windows
- `with ui.frame(identifier, near=None, index=0):` — Context manager that enters a matching `<iframe>` (supporting nested frames) and automatically restores the previous scope on exit.
- `ui.switch_to_frame(identifier, near=None, index=0)` / `ui.switch_to_main_content()` — Manual iframe switching.
- `with ui.new_tab(identifier, near=None, index=0, close_on_exit=True):` — Clicks a trigger, switches focus to the new tab/popup, and automatically closes it and restores the original tab on exit.
- `ui.click_and_switch_to_new_tab(identifier, near=None, index=0)` / `ui.switch_to_tab(index=0)` / `ui.close_current_tab()` — Manual tab management.

### Focus, Dialogs & Explicit Waits
- `ui.focus(identifier, near=None, index=0)` / `ui.blur(identifier, near=None, index=0)`
- `ui.accept_next_dialog(prompt_text=None)` / `ui.dismiss_next_dialog()`
- `ui.wait_for_visible(identifier, near=None, index=0, timeout=None)`
- `ui.wait_for_hidden(identifier, near=None, index=0, timeout=None)`
- `ui.wait_for_attached(identifier, near=None, index=0, timeout=None)`
- `ui.wait_for_network_idle(timeout=None)` / `ui.wait_for_page_load(timeout=None)`
- `ui.wait(seconds)`

### Auto-Retrying Assertions
- `ui.verify_visible(identifier, near=None, index=0, timeout=None)`
- `ui.verify_hidden(identifier, near=None, index=0, timeout=None)`
- `ui.verify_enabled(identifier, near=None, index=0, timeout=None)`
- `ui.verify_disabled(identifier, near=None, index=0, timeout=None)`
- `ui.verify_checked(identifier, near=None, index=0, timeout=None)`
- `ui.verify_unchecked(identifier, near=None, index=0, timeout=None)`
- `ui.verify_text(identifier, expected_text, near=None, index=0, timeout=None)`
- `ui.verify_value(identifier, expected_value, near=None, index=0, timeout=None)`
