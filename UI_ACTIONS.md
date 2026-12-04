# `UIActions` API & YAML Locator Reference

`UIActions` is the core engine behind `smart-ui-tester`. It resolves web elements through a single unified pipeline (`_resolve()`) so manual QAs and developers can write clean, readable tests without fragile CSS or XPath selectors.

---

## 1. How Element Resolution Works (`_resolve`)

Whenever you call an action or assertion (e.g., `ui.click("Sign In")`), `UIActions` searches in the following order:

1. **Custom Registry (`*locator*.yml` / `*locator*.json`):** Case-insensitive lookup by friendly name.
2. **Explicit CSS / XPath Selectors:** Any string starting with `#`, `.`, `/`, `[`, or `iframe` (when scoping frames).
3. **User-Facing & Accessibility Attributes (Case-Insensitive):**
   - `<label>` / `aria-label` (`get_by_label`)
   - `placeholder` (`get_by_placeholder`)
   - `title` tooltip (`get_by_title`)
   - `data-testid` (`get_by_test_id`)
   - Accessible `button` and `link` roles (`get_by_role`)
   - Visible text (`get_by_text`)
4. **Unique HTML & Custom `data-*` Attributes (Case-Insensitive):**
   - Defaults: `id`, `name`, `data-element-ref`, `data-testid`, `data-test`, `data-cy`, `data-qa`
   - Plus any custom attributes configured via `locators.yml`, `pyproject.toml`, or `--ui-attributes`.

### Common Targeting Parameters

Every action and assertion supports these optional targeting arguments:

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `near` | `str` | `None` | Scopes the search to the tightest shared container (Lowest Common Ancestor) holding both the `near` anchor and the target element. Accepts any valid identifier (text, label, `id`, `data-*`, or registry name). |
| `index` | `int` | `0` | Selects a specific match when multiple identical elements exist (`0` = 1st, `1` = 2nd, `-1` = last). |
| `timeout` | `int` | `None` | Overrides the global `--ui-timeout` (in milliseconds) for that single step. |

---

## 2. YAML / JSON Locator File Schema (`*locator*.yml`)

Any `.yml`, `.yaml`, or `.json` file whose filename contains `locator` (case-insensitive, e.g., `app_locators.yml`, `login-locator.json`) is automatically discovered and merged.

```yaml
# app_locators.yml

# 1. Optional: Extra HTML / data-* attributes to match globally
attributes:
  - data-automation-id
  - data-e2e
  - data-component

# 2. Optional: Background watchers that auto-dismiss unexpected modals/banners
popups:
  "We value your privacy": "Accept All"
  "Session Expiring Soon": "Stay Signed In"

# 3. Friendly-name -> CSS/XPath mappings (supports flat or grouped sections)
locators:
  Navigation:
    Profile Avatar: "header img.user-avatar"
    Notifications Bell: "[data-testid='notif-bell']"
  Checkout:
    Payment Frame: "iframe[name^='__privateStripeFrame']"
    Loading Spinner: ".loading-overlay .spinner"
```

---

## 3. Complete `UIActions` Method Reference

### Navigation & Page Control
| Method | Description |
| :--- | :--- |
| `ui.open(url)` | Navigates to the specified URL. |
| `ui.reload()` | Reloads the current page. |
| `ui.go_back()` | Navigates back in browser history. |
| `ui.go_forward()` | Navigates forward in browser history. |
| `ui.wait_for_url(url_pattern, timeout=None)` | Waits until the page URL matches a string or regex pattern. |

### Mouse & Click Actions
| Method | Description |
| :--- | :--- |
| `ui.click(identifier, near=None, index=0, timeout=None)` | Clicks an element. |
| `ui.double_click(identifier, near=None, index=0, timeout=None)` | Double-clicks an element. |
| `ui.right_click(identifier, near=None, index=0, timeout=None)` | Right-clicks (context click) an element. |
| `ui.hover(identifier, near=None, index=0, timeout=None)` | Moves the mouse pointer over an element. |
| `ui.drag_and_drop(source, target, near=None, timeout=None)` | Drags `source` element onto `target` element. |
| `ui.scroll_to(identifier, near=None, index=0, timeout=None)` | Scrolls the page until the element is in view. |

### Text Input & Keyboard Actions
| Method | Description |
| :--- | :--- |
| `ui.fill(identifier, value, near=None, index=0, timeout=None)` | Clears an editable input/textarea and enters `value`. Masks values in logs when identifier contains `pass` or `secret`. |
| `ui.type_text(identifier, value, delay_ms=50, near=None, index=0, timeout=None)` | Types character-by-character (ideal for autocomplete/search inputs). |
| `ui.clear(identifier, near=None, index=0, timeout=None)` | Clears an editable input field. |
| `ui.press(identifier, key, near=None, index=0, timeout=None)` | Focuses an element and presses a key or shortcut (e.g., `'Enter'`, `'Control+A'`). |
| `ui.press_key(key)` | Presses a key or shortcut globally on the active page. |
| `ui.key_down(key)` | Holds a modifier or navigation key down (e.g., `'Shift'`). |
| `ui.key_up(key)` | Releases a held key. |
| `ui.keyboard_type(text, delay_ms=50)` | Types directly via the keyboard into whatever currently has focus. |
| `ui.press_enter(identifier=None, near=None, index=0)` | Presses `Enter` on an element, or globally if `identifier` is omitted. |
| `ui.press_escape()` | Presses `Escape` globally. |
| `ui.press_tab()` | Presses `Tab` globally. |

### Checkboxes, Radios, Dropdowns & File Uploads
| Method | Description |
| :--- | :--- |
| `ui.check(identifier, near=None, index=0, timeout=None)` | Checks a checkbox or radio button. |
| `ui.uncheck(identifier, near=None, index=0, timeout=None)` | Unchecks a checkbox. |
| `ui.select_option(identifier, option, near=None, index=0, timeout=None)` | Selects an option from a native `<select>` element by label or value. |
| `ui.select_dropdown(identifier, option_text, near=None, index=0, timeout=None)` | Smart dropdown helper: works on **both** native `<select>` tags and custom React/Vue/MUI dropdown menus. |
| `ui.upload_file(identifier, file_paths, near=None, index=0, timeout=None)` | Uploads one or multiple files to an `<input type="file">`. |

### Iframes & Multi-Tab / Popup Windows
| Method | Description |
| :--- | :--- |
| `with ui.frame(identifier, near=None, index=0):` | Context manager that switches into an `<iframe>` and automatically restores the parent scope on exit. Supports nested iframes. |
| `ui.switch_to_frame(identifier, near=None, index=0)` | Manually switches active scope into an `<iframe>`. |
| `ui.switch_to_main_content()` | Manually exits any `<iframe>` back to the top-level page. |
| `with ui.new_tab(identifier, near=None, index=0, close_on_exit=True):` | Clicks a link/button that opens a popup/new tab, switches focus to it, and closes it on exit. |
| `ui.click_and_switch_to_new_tab(identifier, near=None, index=0)` | Clicks a trigger and switches focus to the new tab without auto-closing. |
| `ui.switch_to_tab(index=0)` | Switches focus to an open tab by index (`0` = first tab). |
| `ui.close_current_tab()` | Closes the active popup/tab and returns focus to the main tab. |

### Explicit Waits & Popups
| Method | Description |
| :--- | :--- |
| `ui.wait_for_visible(identifier, near=None, index=0, timeout=None)` | Explicitly waits until an element becomes visible. |
| `ui.wait_for_hidden(identifier, near=None, index=0, timeout=None)` | Explicitly waits until an element (e.g., spinner) disappears. |
| `ui.wait_for_attached(identifier, near=None, index=0, timeout=None)` | Explicitly waits until an element is attached in the DOM. |
| `ui.wait_for_network_idle(timeout=None)` | Waits until there are no active network requests for 500ms. |
| `ui.wait_for_page_load(timeout=None)` | Waits until the page `load` event finishes. |
| `ui.wait(seconds)` | Hard pause in seconds (use sparingly). |
| `ui.auto_dismiss_popup(popup_identifier, close_button_identifier)` | Registers a background watcher that clicks `close_button_identifier` whenever `popup_identifier` appears. |
| `ui.accept_next_dialog(prompt_text=None)` | Accepts the next native browser `alert`, `confirm`, or `prompt`. |
| `ui.dismiss_next_dialog()` | Dismisses the next native browser `confirm` or `prompt`. |

### Auto-Retrying Assertions
| Method | Description |
| :--- | :--- |
| `ui.verify_visible(identifier, near=None, index=0, timeout=None)` | Asserts that the element/text is visible. |
| `ui.verify_hidden(identifier, near=None, index=0, timeout=None)` | Asserts that the element/text is hidden or removed. |
| `ui.verify_enabled(identifier, near=None, index=0, timeout=None)` | Asserts that a control is enabled. |
| `ui.verify_disabled(identifier, near=None, index=0, timeout=None)` | Asserts that a control is disabled. |
| `ui.verify_checked(identifier, near=None, index=0, timeout=None)` | Asserts that a checkbox/radio is checked. |
| `ui.verify_unchecked(identifier, near=None, index=0, timeout=None)` | Asserts that a checkbox/radio is unchecked. |
| `ui.verify_text(identifier, expected_text, near=None, index=0, timeout=None)` | Asserts that the element contains `expected_text`. |
| `ui.verify_value(identifier, expected_value, near=None, index=0, timeout=None)` | Asserts that an editable input has `expected_value`. |

### Dynamic Runtime Helpers
| Method | Description |
| :--- | :--- |
| `ui.register(name, selector)` | Registers a custom selector in memory during a test. |
| `ui.load_registry(path_or_paths)` | Loads additional `*locator*.yml`/`.json` files or folders mid-test. |
| `ui.add_id_attribute(attr_name)` | Registers an additional HTML/data-* attribute name mid-test. |
| `ui.set_timeout(timeout_ms)` | Updates the default action/navigation timeout mid-test. |
