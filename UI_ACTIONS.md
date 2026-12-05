# `UIActions` Reference

The `ui` fixture injected into your Pytest functions is an instance of `smart_ui_tester.UIActions`. Every action, getter, and assertion resolves elements through a single unified `_resolve()` engine, logs every step to the console (`[UI] ...`), highlights the target element visually, and wraps Playwright timeouts in clear diagnostic errors.

---

## 1. How Element Resolution (`_resolve()`) Works

When you pass an `identifier` string to any `ui.*` method, `_resolve()` locates the element in this exact priority order (all lookups are **case-insensitive**):

1. **Custom Registry (`locators/`):** Checks registered friendly names, `Group.Name`, or `filename.Group.Name` keys loaded from `*locator*.yml` / `.yaml` / `.json` files inside `<project_root>/locators/`.
2. **Explicit CSS / XPath Selectors:** If `identifier` starts with `#`, `.`, `/`, `[`, `(`, or `iframe` (when resolving frames), it is passed directly to `locator(...)`.
3. **Semantic & Accessibility Locators:**
   * `<label>` text (`get_by_label`)
   * `placeholder` attribute (`get_by_placeholder`)
   * `title` tooltip attribute (`get_by_title`)
   * `data-testid` (`get_by_test_id`)
   * Button accessible name (`get_by_role("button", name=...)`)
   * Link accessible name (`get_by_role("link", name=...)`)
   * Visible text (`get_by_text`)
4. **Unique HTML & Custom Attributes (Case-Insensitive):** Matches `[attr="<identifier>" i]` across all configured `id_attributes` (default: `id`, `name`, `data-element-ref`, `data-testid`, `data-test`, `data-cy`, `data-qa`, plus any custom attributes added via `locators/`, `pyproject.toml`, or `--ui-attributes`).

> **Tag Filtering:** Input methods (`fill`, `type_text`, `clear`, `get_value`, `verify_value`) automatically restrict matches to editable fields (`<input>`, `<textarea>`, `[contenteditable="true"]`, `textbox`, `searchbox`, `combobox`), preventing accidental clicks on buttons that share the same label.

### Common Targeting Parameters

Most action, getter, and assertion methods accept these optional arguments:

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `near` | `str` | `None` | Scopes the search to the **Lowest Common Ancestor (LCA)** shared with the `near` anchor. Accepts any valid identifier (text, `id`, `data-*`, registry name, or CSS/XPath). |
| `index` | `int` | `0` | Selects a specific match when multiple elements match (`0` = 1st, `1` = 2nd, `-1` = last). |
| `timeout` | `int` | `None` | Per-step timeout override in milliseconds (defaults to `--ui-timeout`, which is `10000` ms). |

---

## 2. `*locator*.yml` / `.json` Schema & Duplicate Handling

Files containing `locator` in their filename inside `<project_root>/locators/` (e.g., `locators/login_locators.yml`) are auto-discovered at test startup.

```yaml
# locators/checkout_locators.yml
metadata:
  url: https://your-app.com
  title: Checkout - Your App
  crawled_at: '2026-12-05T07:25:00+00:00'
  
attributes:
  - data-automation-id
  - data-e2e

popups:
  "We value your privacy": "Accept All"
  "Session Expiring Soon": "Stay Signed In"

locators:
  Checkout:
    Payment Frame: "iframe[name^='__privateStripeFrame']"
    Submit Order: "button[data-element-ref='submit-order-btn']"
```

### 3-Level Namespacing & Warning Tags
Each grouped locator is automatically registered under three case-insensitive keys:
1. **Short Name:** `"Submit Order"`
2. **Group-Scoped:** `"Checkout.Submit Order"`
3. **File + Group-Scoped:** `"checkout_locators.Checkout.Submit Order"`

If two files define the same key, `UIActions` logs one of two distinct warnings (or raises a `ValueError` when `ui_strict_registry = true` or `--ui-strict-registry` is enabled):
* **`[UI REGISTRY CONFLICT]`** — Same locator name, **different** CSS/XPath selector.
* **`[UI REGISTRY DUPLICATE]`** — Same locator name, **identical** CSS/XPath selector (redundant definition).

### Self-Healing Registry Recovery
When a registered selector no longer matches any element on the page (`count() == 0`) and `auto_heal=True`:
1. `_build_candidates()` strips any `filename.Group.` prefix and resolves the element semantically using its friendly name.
2. It computes a fresh smart selector via `get_selector()`, updates `ui.registry` in memory, and logs:
   `[UI HEALED] Locator 'Login.Sign In' broke ('#old-btn'). Recovered using 'Sign In' -> 'button:has-text("Sign In")'.`
3. If `auto_heal_save=True` (via `--ui-heal-save` or `ui_auto_heal_save = true`), it updates the selector directly inside the source `.yml`/`.yaml`/`.json` file and logs `[UI HEALED SAVED]`.

---

## 3. Navigation & Page Control

| Method | Description |
| :--- | :--- |
| `ui.open(url)` | Navigates to the specified URL. |
| `ui.reload()` | Reloads the current page. |
| `ui.go_back()` | Navigates back in browser history. |
| `ui.go_forward()` | Navigates forward in browser history. |
| `ui.wait_for_url(url_pattern, timeout=None)` | Waits until the active URL matches the string or regex pattern. |

---

## 4. Mouse & Click Actions

| Method | Description |
| :--- | :--- |
| `ui.click(identifier, near=None, index=0, timeout=None)` | Clicks the resolved element. |
| `ui.double_click(identifier, near=None, index=0, timeout=None)` | Double-clicks the resolved element. |
| `ui.right_click(identifier, near=None, index=0, timeout=None)` | Right-clicks (context click) the resolved element. |
| `ui.hover(identifier, near=None, index=0, timeout=None)` | Hovers the mouse cursor over the resolved element. |
| `ui.drag_and_drop(source, target, near=None, timeout=None)` | Drags `source` element onto `target` element. |
| `ui.scroll_to(identifier, near=None, index=0, timeout=None)` | Scrolls the resolved element into view if needed. |

---

## 5. Text Input & Keyboard Actions

| Method | Description |
| :--- | :--- |
| `ui.fill(identifier, value, near=None, index=0, timeout=None)` | Clears an editable field and enters `value` (masks passwords in logs). |
| `ui.type_text(identifier, value, delay_ms=50, near=None, index=0, timeout=None)` | Types text character-by-character (ideal for autocomplete inputs). |
| `ui.clear(identifier, near=None, index=0, timeout=None)` | Clears text from an editable field. |
| `ui.press(identifier, key, near=None, index=0, timeout=None)` | Focuses an element and presses a key or shortcut (e.g., `'Enter'`, `'Control+A'`). |
| `ui.press_key(key)` | Presses a key or shortcut globally on the active page. |
| `ui.key_down(key)` | Holds a keyboard key down (e.g., `'Shift'`, `'Control'`). |
| `ui.key_up(key)` | Releases a held keyboard key. |
| `ui.keyboard_type(text, delay_ms=50)` | Types raw text via keyboard into whatever element currently has focus. |
| `ui.press_enter(identifier=None, near=None, index=0)` | Presses `Enter` on an element if given, or globally otherwise. |
| `ui.press_escape()` | Presses `Escape` globally (useful for closing modals). |
| `ui.press_tab()` | Presses `Tab` globally to advance focus. |

---

## 6. Checkboxes, Radios, Dropdowns & File Uploads

| Method | Description |
| :--- | :--- |
| `ui.check(identifier, near=None, index=0, timeout=None)` | Checks a checkbox or radio button. |
| `ui.uncheck(identifier, near=None, index=0, timeout=None)` | Unchecks a checkbox. |
| `ui.select_option(identifier, option, near=None, index=0, timeout=None)` | Selects an option from a native `<select>` element by label or value. |
| `ui.select_dropdown(identifier, option_text, near=None, index=0, timeout=None)` | **Smart dropdown helper:** works on both native `<select>` elements and custom React/Vue/MUI dropdown menus (`role="option"`, `role="menuitem"`, or visible text). |
| `ui.upload_file(identifier, file_paths, near=None, index=0, timeout=None)` | Uploads a file path or list of file paths to an `<input type="file">`. |

---

## 7. Iframes & Multi-Tab / Popup Windows

### Context Managers (Recommended)
```python
# Automatically returns to parent frame or main page when exiting the `with` block
with ui.frame("Payment Frame", near="Billing"):
    ui.fill("Card Number", "4242424242424242")

# Clicks trigger, switches to new tab, and closes it automatically on exit
with ui.new_tab("Terms & Conditions", near="Footer", close_on_exit=True):
    ui.verify_visible("User Agreement")
```

### Imperative Frame & Tab Helpers

| Method | Description |
| :--- | :--- |
| `ui.switch_to_frame(identifier, near=None, index=0)` | Switches active scope into a matching `<iframe>` (supports nested iframes). |
| `ui.switch_to_main_content()` | Resets active scope back to the top-level page. |
| `ui.click_and_switch_to_new_tab(identifier, near=None, index=0)` | Clicks an element and switches active page focus to the newly opened tab/popup. |
| `ui.switch_to_tab(index=0)` | Switches active page focus to an open tab by zero-based index. |
| `ui.close_current_tab()` | Closes the active popup/tab and returns focus to the main tab. |

---

## 8. Explicit Waits & Browser Dialogs

| Method | Description |
| :--- | :--- |
| `ui.wait_for_visible(identifier, near=None, index=0, timeout=None)` | Waits until the element becomes visible. |
| `ui.wait_for_hidden(identifier, near=None, index=0, timeout=None)` | Waits until the element (e.g., a loading spinner) becomes hidden or detached. |
| `ui.wait_for_attached(identifier, near=None, index=0, timeout=None)` | Waits until the element is attached to the DOM. |
| `ui.wait_for_network_idle(timeout=None)` | Waits until there are no active network connections for 500 ms. |
| `ui.wait_for_page_load(timeout=None)` | Waits until the `load` event fires on the active page. |
| `ui.wait(seconds)` | Pauses execution for `seconds` (prefer `wait_for_visible`/`wait_for_hidden` when possible). |
| `ui.accept_next_dialog(prompt_text=None)` | Registers a one-time handler to accept (`OK`) the next browser `alert`/`confirm`/`prompt`. |
| `ui.dismiss_next_dialog()` | Registers a one-time handler to dismiss (`Cancel`) the next browser `confirm`/`prompt`. |

---

## 9. Getters & Element Inspection

All getters log their execution through `[UI]` step logging and support `near=`, `index=`, and `timeout=` where applicable.

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `ui.get_element(identifier, near=None, index=0)` | `Locator` | Returns the resolved Playwright `Locator` for custom Playwright operations. |
| `ui.get_all_elements(identifier, near=None)` | `List[Locator]` | Returns a list of all matching `Locator` objects. |
| `ui.get_count(identifier, near=None)` | `int` | Returns the total number of matching elements. |
| `ui.get_text(identifier, near=None, index=0, timeout=None)` | `str` | Returns the visible `inner_text` of the element. |
| `ui.get_all_texts(identifier, near=None)` | `List[str]` | Returns visible `inner_text` values for all matching elements. |
| `ui.get_value(identifier, near=None, index=0, timeout=None)` | `str` | Returns the current input value of an `<input>`, `<textarea>`, or `<select>`. |
| `ui.get_attribute(identifier, attribute_name, near=None, index=0, timeout=None)` | `str \| None` | Returns the value of an HTML attribute (e.g., `'href'`, `'class'`, `'data-id'`). |
| `ui.get_css_property(identifier, property_name, near=None, index=0, timeout=None)` | `str` | Returns a computed CSS style property (e.g., `'color'`, `'background-color'`, `'display'`). |
| `ui.get_selector(identifier, near=None, index=0, timeout=None)` | `str` | Generates a resilient CSS/Playwright selector (skips dynamic React/MUI/UUID IDs; prioritizes static `id_attributes` $\rightarrow$ `<label>` for form controls $\rightarrow$ `aria-label`/`placeholder`/`title`/`alt`/`href` $\rightarrow$ leaf `:has-text()` $\rightarrow$ landmark/ancestor-scoped path). |
| `ui.get_xpath(identifier, near=None, index=0, timeout=None)` | `str` | Generates a resilient XPath (skips dynamic IDs; prioritizes static `id_attributes` $\rightarrow$ `<label>` for form controls $\rightarrow$ `aria-label`/`placeholder`/`title`/`alt`/`href` $\rightarrow$ leaf `normalize-space()` text $\rightarrow$ landmark/ancestor-scoped XPath). |
| `ui.get_bounding_box(identifier, near=None, index=0, timeout=None)` | `dict \| None` | Returns `{'x', 'y', 'width', 'height'}` coordinates of the element. |
| `ui.is_visible(identifier, near=None, index=0)` | `bool` | Non-throwing check returning `True` if the element is visible. |
| `ui.is_enabled(identifier, near=None, index=0)` | `bool` | Non-throwing check returning `True` if the element is enabled. |
| `ui.is_checked(identifier, near=None, index=0)` | `bool` | Non-throwing check returning `True` if the checkbox/radio is checked. |
| `ui.get_url()` | `str` | Returns the current active page URL. |
| `ui.get_title()` | `str` | Returns the current active page `<title>`. |
| `ui.get_selected_option(identifier, near=None, index=0, timeout=None)` | `str` | Returns the visible label of the currently selected `<option>` in a `<select>` dropdown. |
| `ui.get_text_content(identifier, near=None, index=0, timeout=None)` | `str` | Returns raw `textContent` (includes hidden elements and uncollapsed whitespace). |
| `ui.get_html(identifier, outer=False, near=None, index=0, timeout=None)` | `str` | Returns `innerHTML` (or `outerHTML` when `outer=True`) of the resolved element. |
| `ui.get_table_data(identifier, near=None, index=0, timeout=None)` | `List[dict]` | Parses an HTML `<table>` into a list of dictionaries keyed by `<th>` column headers. |
| `ui.get_cookies(urls=None)` | `List[dict]` | Returns cookies for the current browser context (optionally filtered by URL). |
| `ui.get_local_storage(key)` | `str \| None` | Returns a value from `window.localStorage` by key. |
| `ui.get_session_storage(key)` | `str \| None` | Returns a value from `window.sessionStorage` by key. |

---

## 10. Auto-Retrying Assertions

| Method | Description |
| :--- | :--- |
| `ui.verify_visible(identifier, near=None, index=0, timeout=None)` | Asserts the element or text is visible. |
| `ui.verify_hidden(identifier, near=None, index=0, timeout=None)` | Asserts the element or text is hidden or absent. |
| `ui.verify_enabled(identifier, near=None, index=0, timeout=None)` | Asserts the element is enabled. |
| `ui.verify_disabled(identifier, near=None, index=0, timeout=None)` | Asserts the element is disabled. |
| `ui.verify_checked(identifier, near=None, index=0, timeout=None)` | Asserts the checkbox or radio button is checked. |
| `ui.verify_unchecked(identifier, near=None, index=0, timeout=None)` | Asserts the checkbox or radio button is unchecked. |
| `ui.verify_text(identifier, expected_text, near=None, index=0, timeout=None)` | Asserts the element contains `expected_text`. |
| `ui.verify_value(identifier, expected_value, near=None, index=0, timeout=None)` | Asserts the input field's value equals `expected_value`. |

---

## 11. Runtime Configuration & Registry Helpers

| Method / Attribute | Description |
| :--- | :--- |
| `ui.register(name, selector, source="code")` | Registers a single custom CSS/XPath mapping at runtime. |
| `ui.load_registry(path_or_paths)` | Loads one or more `*locator*.yml` / `.yaml` / `.json` files, directories, or glob patterns. |
| `ui.add_id_attribute(attr_name)` | Adds a custom HTML/data attribute (e.g., `'data-custom-id'`) to `_resolve()`. |
| `ui.auto_dismiss_popup(popup_id, close_btn_id)` | Registers a background watcher that clicks `close_btn_id` whenever `popup_id` appears. |
| `ui.set_timeout(timeout_ms)` | Updates the default timeout dynamically mid-test. |
| `ui.highlight` | Boolean flag (`True` by default) toggling the floating visual highlight overlay. |
| `ui.strict_registry` | Boolean flag (`False` by default) controlling whether duplicate locator names raise a `ValueError`. |
| `ui.page` | Direct access to the underlying Playwright `Page` object for advanced network/API interception. |
| `ui.registry_metadata` | Dictionary mapping loaded filenames (e.g., `"login_locators.yml"`) to their `metadata` block (`{"url": ..., "title": ..., "crawled_at": ...}`). |
| `ui.auto_heal` | Boolean flag (`True` by default) enabling automatic self-healing fallback for broken registry selectors. |
| `ui.auto_heal_save` | Boolean flag (`False` by default) enabling automatic write-back of healed selectors to disk. |

---

## 12. DOM Crawler & Auto-Locator Generator

`ui.crawl_locators()` scans the active page (or opens a URL first), extracts all visible interactive controls and leaf text/labels, filters out dynamic auto-generated IDs (React 18/19 `_r_1_`, Radix, MUI, UUIDs, timestamps), highlights discovered elements with numbered green badges, and generates a ready-to-use `*locator*.yml` or `.json` file.

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `ui.crawl_locators(url=None, output_path="locators/crawled_locators.yml", group_name=None, highlight_all=True, highlight_step_ms=0, auto_load=True, include_text=True)` | `dict` | Crawls the active page (or navigates to `url`), saves page `metadata` (`url`, `title`, `crawled_at`), `attributes`, and smart `locators` to `output_path`, overlays numbered badges (`highlight_all=True`) or steps through them one-by-one (`highlight_step_ms=400`), and immediately loads the generated file into `ui.registry` when `auto_load=True` (regardless of filename). |

### Example Usage
```python
def test_generate_locators(ui):
    ui.open("https://your-app.com")

    # Crawl the page, highlight all captured elements with numbered green badges, and save YAML
    ui.crawl_locators(
        output_path="locators/login_locators.yml",
        group_name="Login",
        highlight_all=True,
        include_text=True,
    )
```
