# Smart UI Tester — `UIActions` Reference (`UI_ACTIONS.md`)

`UIActions` is the core keyword wrapper injected via the `ui` fixture. Every action and assertion routes through a single unified `_resolve()` engine with automatic waiting, visual floating highlight overlays, step logging, and clear timeout diagnostics.

---

## 1. How `_resolve()` Identifies Elements

When you pass an `identifier` string to any method, `_resolve()` evaluates candidates in this order:

1. **Project Registry (`*locator*.yml` / `.json` / `ui.register()`):** Case-insensitive lookup across short names (`"Submit"`), group names (`"Login.Submit"`), and file-scoped names (`"login_locators.Login.Submit"`).
2. **Explicit CSS / XPath Selectors:** Used directly if `identifier` starts with `#`, `.`, `/`, `[`, `(`, or `iframe` (when targeting frames).
3. **User-Facing & Accessibility Attributes (Case-Insensitive):**
   * `<label>` (`get_by_label`)
   * `placeholder` (`get_by_placeholder`)
   * `title` tooltip (`get_by_title`)
   * `data-testid` (`get_by_test_id`)
   * ARIA `button` and `link` roles (`get_by_role`)
   * Visible text (`get_by_text`)
4. **Unique HTML & `data-*` Attributes (Case-Insensitive `[attr="..." i]`):**
   * Default attributes: `id`, `name`, `data-element-ref`, `data-testid`, `data-test`, `data-cy`, `data-qa` + any custom attributes configured via YAML, `pyproject.toml`, or `--ui-attributes`.

### Common Targeting Parameters

Most action and assertion methods accept these optional parameters:
* **`near: str = None`** — Scopes the search to the **Lowest Common Ancestor** (`xpath=ancestor::*`) containing both the `near` anchor (resolved via the full `_resolve()` engine) and your target element. Works across any HTML tag or custom web component.
* **`index: int = 0`** — Selects the Nth matching element (`0` = first, `1` = second, `-1` = last).
* **`timeout: int = None`** — Overrides the global `--ui-timeout` (in milliseconds) for that specific step.

---

## 2. `*locator*.yml` / `.json` Schema & Duplicate Handling

Any `.yml`, `.yaml`, or `.json` file in your project `locators/` folder containing `locator` in its filename supports custom attributes, auto-dismissing popups, and grouped locators:

```yaml
# app_locators.yml
attributes:
  - data-automation-id
  - data-e2e

popups:
  "We value your privacy": "Accept All"

locators:
  Login:
    Submit Button: "button#login-submit"
  Checkout:
    Submit Button: "button#pay-now"
```

### 3-Level Namespacing & Duplicate Warning Tags

Grouped entries are automatically registered under three case-insensitive keys:
1. `Submit Button`
2. `Login.Submit Button`
3. `app_locators.Login.Submit Button`

If two files or groups share the same locator name, `UIActions.register()` emits one of two distinct warning tags:
* **`[UI REGISTRY CONFLICT]`** — Same locator name with **different** selector values (alerts you to a real selector collision).
* **`[UI REGISTRY DUPLICATE]`** — Same locator name with **identical** selector values (alerts you to a redundant definition).

---

## 3. Complete Method Reference

### Navigation & Page Control
* `ui.open(url)` — Navigates to `url`.
* `ui.reload()` — Reloads the current page.
* `ui.go_back()` / `ui.go_forward()` — Navigates browser history.
* `ui.wait_for_url(url_pattern, timeout=None)` — Asserts current URL matches a string or regex.

### Mouse & Click Actions
* `ui.click(identifier, near=None, index=0, timeout=None)` — Left-clicks the resolved element.
* `ui.double_click(identifier, near=None, index=0, timeout=None)` — Double-clicks the element.
* `ui.right_click(identifier, near=None, index=0, timeout=None)` — Context-clicks (`button="right"`).
* `ui.hover(identifier, near=None, index=0, timeout=None)` — Moves the mouse cursor over the element.
* `ui.drag_and_drop(source, target, near=None, timeout=None)` — Drags `source` onto `target`.
* `ui.scroll_to(identifier, near=None, index=0, timeout=None)` — Scrolls element into view if needed.

### Text Input & Form Controls
* `ui.fill(identifier, value, near=None, index=0, timeout=None)` — Clears and fills an editable input (`<input>`, `<textarea>`, `[contenteditable]`, `textbox`, `searchbox`, `combobox`). Masks password values in logs.
* `ui.type_text(identifier, value, delay_ms=50, near=None, index=0, timeout=None)` — Types character-by-character (ideal for autocomplete inputs).
* `ui.clear(identifier, near=None, index=0, timeout=None)` — Clears an editable field.
* `ui.check(identifier, near=None, index=0, timeout=None)` — Checks a checkbox or radio button.
* `ui.uncheck(identifier, near=None, index=0, timeout=None)` — Unchecks a checkbox.
* `ui.select_option(identifier, option, near=None, index=0, timeout=None)` — Selects an option from a native `<select>` by label or value.
* `ui.select_dropdown(identifier, option_text, near=None, index=0, timeout=None)` — Smart dropdown helper that works on **both** native `<select>` elements and custom React/MUI/Vue dropdown menus.
* `ui.upload_file(identifier, file_paths, near=None, index=0, timeout=None)` — Uploads one or multiple files to `<input type="file">`.
* `ui.focus(identifier, near=None, index=0)` / `ui.blur(identifier, near=None, index=0)` — Focuses or blurs an element.

### Keyboard Actions
* `ui.press(identifier, key, near=None, index=0, timeout=None)` — Focuses an element and presses a key or shortcut (e.g., `"Enter"`, `"Control+A"`).
* `ui.press_key(key)` — Presses a key or shortcut globally on the active page (e.g., `"Escape"`, `"Control+S"`).
* `ui.key_down(key)` / `ui.key_up(key)` — Holds down or releases a modifier/navigation key (e.g., `"Shift"`, `"ArrowDown"`).
* `ui.keyboard_type(text, delay_ms=50)` — Types raw text into whichever element currently has focus.
* `ui.press_enter(identifier=None, near=None)` — Presses `Enter` on `identifier`, or globally if omitted.
* `ui.press_escape()` / `ui.press_tab()` — Convenience helpers for `Escape` and `Tab`.

### Iframes & Multi-Tab / Popup Windows
* `with ui.frame(identifier, near=None):` — Context manager that switches all actions inside an `<iframe>` (resolved by registry, `title`, `aria-label`, `name`, `id`, `data-*`, or CSS) and automatically restores the parent scope on exit (supports nested iframes).
* `ui.switch_to_frame(identifier, near=None)` / `ui.switch_to_main_content()` — Imperative iframe switching.
* `with ui.new_tab(identifier, near=None, close_on_exit=True):` — Context manager that clicks `identifier`, switches focus to the opened tab/popup, and closes it on exit while restoring the previous tab.
* `ui.click_and_switch_to_new_tab(identifier, near=None)` / `ui.switch_to_tab(index=0)` / `ui.close_current_tab()` — Imperative multi-tab controls.

### Explicit Waits & Popups
* `ui.wait_for_visible(identifier, near=None, index=0, timeout=None)` — Waits until element is visible.
* `ui.wait_for_hidden(identifier, near=None, index=0, timeout=None)` — Waits until element (e.g., spinner) is hidden or detached.
* `ui.wait_for_attached(identifier, near=None, index=0, timeout=None)` — Waits until element exists in the DOM.
* `ui.wait_for_network_idle(timeout=None)` — Waits until there are no active network connections for 500ms.
* `ui.wait_for_page_load(timeout=None)` — Waits for the `load` event.
* `ui.wait(seconds)` — Explicit pause in seconds.
* `ui.auto_dismiss_popup(popup_identifier, close_button_identifier)` — Registers a background handler to dismiss unexpected modals or cookie banners whenever they appear.
* `ui.accept_next_dialog(prompt_text=None)` / `ui.dismiss_next_dialog()` — Handles native browser `alert()`, `confirm()`, and `prompt()` dialogs.

### Assertions (Auto-Retrying)
* `ui.verify_visible(identifier, near=None, index=0, timeout=None)`
* `ui.verify_hidden(identifier, near=None, index=0, timeout=None)`
* `ui.verify_enabled(identifier, near=None, index=0, timeout=None)`
* `ui.verify_disabled(identifier, near=None, index=0, timeout=None)`
* `ui.verify_checked(identifier, near=None, index=0, timeout=None)`
* `ui.verify_unchecked(identifier, near=None, index=0, timeout=None)`
* `ui.verify_text(identifier, expected_text, near=None, index=0, timeout=None)`
* `ui.verify_value(identifier, expected_value, near=None, index=0, timeout=None)`
