# gui

A native Windows UI toolkit for Velocodex, written in pure Velo. It builds
real Win32/GDI desktop applications without compiler intrinsics beyond the
standard library: the package talks to `user32`, `gdi32`, `kernel32` and
`dwmapi` through Velo's own bridge (`@dlopen` / `@dlsym` / `@call_ptr`), so
no C toolchain or native wrapper is needed.

![Velocodex UI showcase](docs/showcase.png?v=2)

## Features

- Native top-level window with a message loop, dark caption, per-monitor DPI
  awareness, resize handling and double-buffered 32-bit DIB rendering.
- Widgets: label, live label, button, checkbox, radio group, single-line
  input, multi-line text area, list, multi-select list, dropdown, slider,
  progress bar (determinate, striped, steps, milestones, timed), tabs,
  spinner, tooltip and panel container.
- Layout: measured column/row cursors, flex boxes (grow, shrink, align,
  justify), nested panel containers with clipping, tab pages and
  margin-based anchors for responsive windows.
- Styling: dark and light themes, custom `Style` tables, reusable `Look`
  style objects, per-widget size, position, radius, colors, opacity and
  padding, and CSS-style hex color parsing.
- Text editing: UTF-8 input with caret and selection, drag-select,
  Shift+arrows/Home/End, Ctrl+A/C/X/V through the system clipboard,
  horizontal scrolling and wrapped lines in the text area.
- Interaction: Tab focus order, focus rings, Space/Enter activation, arrow,
  Home/End and PageUp/PageDown navigation, wheel scrolling, hand/I-beam
  cursors and delayed tooltips.
- Headless mode: the same widgets render into an offscreen framebuffer, so
  tests can assert pixels, callbacks and geometry without a desktop.

## Requirements

- Velocodex compiler with the standard library.
- Windows x64 (Windows 10 or later for the dark title bar; older builds keep
  the system caption).

## Installation

```toml
# your project's velo.toml
[dependencies]
gui = "github:ZFOURTYONE2716/velo-gui"
```

`velocodex add gui` also resolves the `gui` alias through the official package
registry. Import the package without an alias:

```velo
import "pkg:gui"
```

All public functions use the `ui_` prefix (plus `col_`, `fb_`, `win_` helpers
and the `Style`, `Look`, `Window`, `Widget` types), so they do not collide
with other modules in Velo's flat namespace.

## Quick start

```velo
import "pkg:gui" as gui

// State lives in a safe cell managed by the package.
let clicks = gui.state_new(0)

dfn on_click(id: Int, user: Ptr) -> Unit:
    gui.state_add(user, 1)
    return

let w = gui.window("My app", 640, 420)
gui.theme(w, "dark")
gui.user(w, clicks)

let card = gui.panel_box(w, "Controls", 16, 16, 320, 280)
gui.label_in(w, card, "Hello from Velo")
let btn = gui.button_in(w, card, "Click me", on_click)
gui.tooltip(w, btn, "Counts every click")
gui.put(w, card, gui.label_int(w, "Clicks: ", card.x, card.y, clicks))
gui.check_in(w, card, "Enable updates", gui.cb_none())
gui.radio_in(w, card, "Fast", 1, gui.cb_none())
gui.radio_in(w, card, "Accurate", 1, gui.cb_none())
gui.input_in(w, card, "Type here", 280)

gui.run(w)
```

### Toast positions

Toasts appear top-right by default. Change position with:

```velo
gui.toast_pos(w, TOAST_TOP_CENTER)   // also TOP_LEFT, TOP_RIGHT, BOTTOM_LEFT, BOTTOM_CENTER, BOTTOM_RIGHT
gui.toast_pos(w, TOAST_BOTTOM_LEFT)
gui.toast_top(w, "Saved")            // shortcut: top-center
gui.toast_at(w, "Custom", 40, 120)   // exact pixel position
```

`gui.toast`, `gui.toast_ok`, and `gui.toast_error` all follow the current `toast_pos`.
### Readable widget names (CSS-like ids)

Give widgets readable string names instead of remembering numeric ids:

```velo
let btn = gui.button(w, "Save", 20, 20, gui.cb_none())
gui.name(w, btn, "save")
gui.bind(w, "save", on_save)

let chk = gui.checkbox(w, "Enable updates", 20, 60, gui.cb_none())
gui.name(w, chk, "enable_updates")
gui.toast_when(w, "enable_updates", "Updates toggled")

let id = gui.lookup(w, "save")          // numeric id if needed
```

Also available: `gui.toast_when_ok(w, name, msg)` and `gui.toast_when_error(w, name, msg)`.
### Application chrome: sidebar, top bar, bottom bar

```velo
// Vertical navigation sidebar (clickable items, active highlight)
let side = gui.sidebar(w, ["Dashboard", "Projects", "Settings"], 0, 0, 200, 600, 0)
gui.name(w, side, "nav")
gui.bind(w, "nav", on_nav)

// Top bar with title (supports gradient too)
let top = gui.topbar(w, "My App", 200, 0, 800, 48)
gui.bg_linear(w, top, col_css("#1f2937"), col_css("#111827"), 0)
gui.topbar_title(w, top, "My App - Dashboard")

// Bottom status bar
let bottom = gui.bottombar(w, "Ready", 200, 568, 800, 32)
gui.bottombar_text(w, bottom, "Connected  ·  12 ms")
```

Also available: `sidebar_in`, `topbar_in`, `bottombar_in`, `sidebar_sel`, `sidebar_set`.
### Design system tokens

- Colors: `Style` exposes `bg`, `surface`, `surfaceHover`, `surfaceDown`,
  `text`, `muted`, `accent`, `accentHover`, `accentText`, `border`, `focus`,
  `success`, `warning`, `danger`, `info`, `shadow`.
- Themes: `dark`, `light`, `high-contrast`; override accent with `gui.accent(w, color)`.
- Density: `gui.density(w, "compact")` / `gui.density(w, "comfortable")`.
- Spacing: `SPACE_XS/SM/MD/LG/XL/2XL/3XL` (4..48).
- Radius: `RADIUS_SMALL/MEDIUM/LARGE/PILL`.
- Elevation: `ELEV_PANEL/POPUP/MODAL/DROPDOWN` with `gui.elevation(w, id, level)`.
- State: `gui.set_disabled(w, id, true)`, `gui.set_error(w, id, true)`.
- Motion helpers: `gui.lerp(a, b, pct)`, `gui.color_lerp(a, b, pct)`,
  `MOTION_FAST`, `MOTION_NORMAL`, `MOTION_SLOW`.
- Effects: gradients, opacity/fade, focus ring, rounded anti-aliased rendering.
### Color selector

```velo
let picker = gui.color_in(w, layout, 320, 48, col(255, 100, 80))
gui.color_style(w, picker, COLOR_SWATCH)   // 8x2 preset palette (default)
gui.color_style(w, picker, COLOR_HUE)      // smooth hue rainbow strip
gui.color_style(w, picker, COLOR_RGB)      // three RGB channel bars

let c = gui.color_value(w, picker)
gui.color_set(w, picker, col(80, 180, 255))
```

Color selectors fire callbacks like other widgets, so `gui.bind(w, "color", on_color)` works after `gui.name(w, picker, "color")`.
### Custom callbacks with Window context

For buttons, checkboxes, radios, and other widgets you can pass a regular
`(id: Int, user: Ptr)` callback, or bind a function that receives the window
directly:

```velo
dfn on_save(w: Window, id: Int) -> Unit:
    gui.toast_ok(w, "Saved")
    return

let btn = gui.button(w, "Save", 20, 20, gui.cb_none())
gui.on_click(w, btn, on_save)
```

`gui.on_click(w, id, fn)` works with any widget that fires callbacks, so custom
functions can open toasts, dialogs, or update state using the `Window`.
### Modern components

- **Dialog**: `gui.dialog(w, title, message)`, `gui.dialog_open(w)`, `gui.dialog_result(w)`, `gui.dialog_close(w)`
- **Toast**: `gui.toast(w, msg)`, `gui.toast_ok(w, msg)`, `gui.toast_error(w, msg)`
- **Context menu**: `gui.menu(w, items)`, `gui.menu_at(w, items, x, y)`, `gui.menu_result(w)`
- **Table**: `gui.table(w, headers, rows, x, y, width, height)` or `gui.table_in(w, layout, headers, rows, width, height)`
- **Accent color**: `gui.accent(w, color)` updates the window accent immediately.

```velo
gui.dialog(w, "Confirm", "Save changes?")
gui.toast_ok(w, "Saved")
gui.table_in(w, layout, ["Name", "Status"], [["Build", "pass"], ["Tests", "pass"]], 420, 120)
```
### Gradient backgrounds

Widgets can use smooth multi-stop gradients with `bg_gradient`, `bg_linear`,
or the built-in rainbow preset:

```velo
import "pkg:gui" as gui

let card = gui.panel_box(w, "Rainbow", 16, 16, 420, 120)
gui.bg_rainbow(w, card.parent, 0)   // 0 horizontal, 1 vertical, 2 diagonal

let btn = gui.button_in(w, card, "Sunset", gui.cb_none())
gui.bg_linear(w, btn, col_css("#ff7a18"), col_css("#af002d"), 0)

// custom stops: any number of colors, linearly interpolated per pixel
let bar = gui.label(w, "", 20, 180)
gui.size(w, bar, 280, 32)
gui.bg_gradient(w, bar, gradient_linear(col(0, 180, 255), col(180, 80, 255)), 1)
```

Direction: `0` horizontal, `1` vertical, `2` diagonal. Use
`gradient_rainbow(steps)` to create a reusable smooth wheel, or
`col_hsv(hue, saturation, value)` to build custom stops.

### Clean short API

Use an alias import and drop the `ui_` prefix. The classic `ui_*` names
remain available as compatible aliases, so existing code keeps working.

```velo
import "pkg:gui" as gui

let w = gui.window("Demo", 800, 600)
gui.theme(w, "dark")

let col = gui.column(24, 24, 12)
gui.label_in(w, col, "Hello")
let btn = gui.button_in(w, col, "Click me", gui.cb_none())

gui.tooltip(w, btn, "Ready")
gui.run(w)
```

Common names: `window`, `window_timed`, `window_offscreen`, `close`, `title`,
`theme`, `style`, `label`, `button`, `input`, `textarea`, `list`, `dropdown`,
`checkbox`, `radio`, `slider`, `progress`, `tabs`, `panel`, `spinner`,
`tooltip`, `column`, `row`, `stack`, `box`, `panel_box`, `put`, `check_in`,
`button_in`, `label_in`, `input_in`, `list_in`, `run`, `frame`, `resize`.

Callbacks receive the widget id and the window's user pointer. Top-level
functions can be passed directly by name:

```velo
let btn = gui.button_in(w, card, "Click me", on_click)
```

Widgets that take no callback use `gui.cb_none()`. For callback state, use the
safe helpers `gui.state_new(value)`, `gui.state_get(p)`, `gui.state_set(p, v)`,
and `gui.state_add(p, delta)` instead of writing manual memory blocks.

To build a standalone windowed executable, put `[GUI-APP]` on the first line
of the entry file. The compiler then emits a Windows GUI-subsystem PE with no
console window:

```sh
velocodex build src/main.velo -o myapp.exe
```

Remove `[GUI-APP]` for a debug build that keeps the console for `println`
output.

## Window and run loop

| Function | Purpose |
|---|---|
| `ui_window(title, width, height)` | Create a top-level window; the client area is `width` x `height` physical pixels. Check `ui_ok(w)` and `ui_error(w)`. |
| `ui_window_timed(title, width, height, ms)` | Same, closing itself after `ms` milliseconds. |
| `ui_window_offscreen(width, height)` | No OS window: a framebuffer plus widgets for headless rendering and tests. |
| `ui_title(w, title)` | Change the window caption. |
| `ui_user(w, ptr)` | Attach an application pointer delivered to every callback. |
| `ui_close(w)` | Destroy the window. |
| `ui_hwnd(w)`, `ui_ok(w)`, `ui_error(w)` | Native handle, creation status and error text. |
| `ui_run(w)` | Run the message loop until the window closes. |
| `ui_run_timed(w, ms)` | Run the loop for at most `ms` milliseconds (`0` = until close). |
| `ui_frame(w)` | Run one frame: layout, input, paint, present. |
| `ui_resize(w, cw, ch)` | Apply a new client size: framebuffer, anchors and boxes reflow. |

The run loop polls the Win32 message queue, applies client-size changes,
processes input, lays out flex boxes, paints the widget tree into the back
buffer, presents it in one `BitBlt`, and sleeps briefly when idle. A window
closes on `WM_QUIT` (the caption X), `WM_CLOSE`, or the timeout.

The older compatibility helpers `app_new_timed`, `app_set_text` and
`app_run` remain for simple window demos.

## Widgets

Every widget constructor takes the window and absolute coordinates. Each
`*_in` form takes a layout cursor instead (see [Layout](#layout)) and returns
the widget id. All ids are positive integers; state is read back through the
accessors below.

### Labels

- `ui_label(w, text, x, y)` / `ui_label_in(w, l, text)` - static text.
- `ui_label_int(w, prefix, x, y, cell)` - live label rendering `prefix` plus
  the 64-bit integer stored at the pointer `cell`, so a callback can update
  text without closures.
- A label with an explicit background becomes a centered badge pill.

### Buttons

- `ui_button(w, text, x, y, cb)` / `ui_button_in(w, l, text, cb)`.
- Fires `cb(id, user)` on click, Space or Enter while focused.

### Checkboxes and radio groups

- `ui_checkbox(w, text, x, y, cb)` / `ui_check_in(w, l, text, cb)`.
- `ui_checked(w, id)`, `ui_set_checked(w, id, on)`; click, Space or Enter
  toggles and fires the callback.
- `ui_radio(w, text, x, y, group, cb)` / `ui_radio_in(w, l, text, group, cb)`.
  Radios sharing a `group` number are mutually exclusive.
- `ui_radio_on(w, id)`, `ui_radio_sel(w, group)` (index in creation order,
  `-1` when none), `ui_radio_set(w, id)` (programmatic, no callback).
  Arrow keys move the selection inside the group.

### Text input and text area

- `ui_input(w, text, x, y, width)` / `ui_input_in(w, l, text, width)` -
  single-line editor with horizontal scrolling.
- `ui_textarea(w, text, x, y, width, height)` /
  `ui_textarea_in(w, l, text, width, height)` - multi-line editor: Enter
  inserts a newline, long lines wrap at spaces, the caret line stays in view,
  and the wheel scrolls vertically.
- Shared API: `ui_text(w, id)`, `ui_set_text(w, id, s)`, `ui_sel(w, id)`,
  `ui_set_sel(w, id, i)`, `ui_sel_start(w, id)`, `ui_sel_end(w, id)`,
  `ui_sel_text(w, id)`, `ui_select_all(w, id)`, `ui_clear_sel(w, id)`,
  `ui_copy(w, id)`, `ui_cut(w, id)`, `ui_paste(w, id)`.
- Keyboard: Left/Right, Home/End, Shift+arrows/Home/End extend the
  selection, Backspace/Delete replace or delete it, Ctrl+A selects all,
  Ctrl+C/X/V use the system clipboard.

### Lists

- `ui_list(w, items, x, y, width, height)` / `ui_list_in(w, l, items, width, height)` -
  single-selection list with a scrollbar when the rows overflow.
  `ui_sel(w, id)` reads the selected row; `ui_set_sel(w, id, i)` sets it.
- `ui_multilist(w, items, x, y, width, height, cb)` /
  `ui_multilist_in(w, l, items, width, height, cb)` - multi-selection list:
  click selects one row, Ctrl+click toggles, Shift+click extends from the
  anchor, arrows move the focus (Shift+arrows extend), Space toggles the
  focused row, Home/End/PageUp/PageDown navigate.
- Multi-select API: `ui_picked(w, id) -> [Int]`, `ui_is_picked(w, id, i)`,
  `ui_pick_set(w, id, i, on)`, `ui_pick_toggle(w, id, i)`,
  `ui_pick_clear(w, id)`.

### Dropdown

- `ui_dropdown(w, items, x, y, width, cb)` /
  `ui_dropdown_in(w, l, items, width, cb)`.
- The popup is painted after every widget, so it overlays the content below;
  it flips above the control when there is no room. One popup is open at a
  time. A click anywhere else dismisses it without activating what is below.
- `ui_open(w, id)`, `ui_sel(w, id)`, `ui_set_sel(w, id, i)`.
- Keyboard: Enter/Space opens, Up/Down steps the highlight, Enter/Space
  commits and fires the callback, Esc closes the popup.

### Slider and progress bar

- `ui_slider(w, x, y, width, val, cb)` /
  `ui_slider_in(w, l, width, val, cb)` - horizontal 0..100 control.
  Clicks and drags map the mouse x onto the value, arrows step 1,
  Shift+arrows step 10, Home/End/PageUp/PageDown jump, and the callback fires
  only when the value changes. Read with `ui_slider_value(w, id)`, set
  without firing with `ui_slider_set(w, id, v)`.
- `ui_progress(w, x, y, width, val)` /
  `ui_progress_in(w, l, width, val)` - read-only 0..100 bar. Like a panel it
  is decoration and never takes clicks. `ui_progress_value`,
  `ui_progress_set`.
- Progress styles (`ui_progress_style(w, id, style)` switches an existing
  widget and resizes it to its natural height):

  | Style | Constructor | Look |
  | --- | --- | --- |
  | `PG_BAR` | `ui_progress` | Rounded track with a solid accent fill. |
  | `PG_STRIPES` | `ui_progress_indeterminate(w, x, y, width)` | Indeterminate fill with scrolling diagonal stripes. |
  | `PG_STEPS` | `ui_progress_steps(w, x, y, width, labels, cur)` | Numbered circles joined by connectors, labels above: completed steps are accent discs with a check mark, the active step an accent ring with its number, upcoming steps outlined rings. |
  | `PG_MILESTONE` | `ui_progress_milestones(w, x, y, width, labels, cur)` | Milestone nodes with labels below: completed nodes show a check mark, the active node an accent ring with a dot, upcoming nodes empty circles. |
  | `PG_TIME` | `ui_progress_time(w, x, y, width, val, label, caption)` | Determinate bar with a header row (label left, accent percentage right) and a caption line with a clock icon below. |

- Each style has an `_in(w, l, ...)` layout variant. `ui_progress_h(w, g)`
  reports the natural height for the current style, label and caption, so
  measured layouts reserve the right space.
- `ui_progress_indeterminate` fills 50% of the track by default; move it with
  `ui_progress_set`. Stripes animate from the clock unless
  `ui_progress_phase(w, id, phase)` freezes them (`-1` resumes animation).
- `ui_progress_label(w, id, text)` sets the header label above a bar,
  `ui_progress_caption(w, id, text)` the line under a timed bar.
- `ui_progress_step(w, id)` reads and `ui_progress_step_set(w, id, n)` moves
  the active index of a step or milestone bar (`0..len(labels)`, clamped;
  `len(labels)` marks every node complete).
- `ui_pct(v)` clamps a value to 0..100.

### Tabs

- `ui_tabs(w, items, x, y, width, height, cb)` /
  `ui_tabs_in(w, l, items, width, height, cb)`.
- `ui_tabs_page(w, tabs, n)` creates the content box of page `n` and returns
  its box id; add children through `ui_box_body(w, pageId)`. Only the active
  page's box is visible, so hidden pages are neither painted nor clickable.
- `ui_tab(w, id)` reads the active page, `ui_tab_set(w, id, n)` switches
  without firing the callback. Clicking a header or using Left/Right/Home/End
  on the strip switches tabs and fires on a real change.

### Panels, spinner and tooltip

- `ui_panel(w, title, x, y, width, height)` / `ui_panel_in` - rounded card
  with an optional bold title. `ui_panel_body(w, id)` returns a layout for
  its content, inset by the padding and starting under the title; children
  added through it are clipped to the card and cannot be clicked outside it.
  `ui_panel_box(w, title, x, y, width, height)` and `ui_panel_box_in` create
  the panel and return the body layout in one call.
- `ui_spinner(w, x, y, size)` / `ui_spinner_in(w, l, size)` - animated eight-dot
  busy indicator (decoration, never hit-tested). `ui_spinner_phase(w, id, phase)`
  freezes the phase (`-1` animates).
- `ui_tooltip(w, id, text)` - hint bubble that appears after the pointer
  rests on the widget for 600 ms, drawn above every clip and flipped when it
  would leave the window.

## Layout

### Cursors

`ui_col(x, y, gap)` stacks widgets downward and `ui_row(x, y, gap)` runs to
the right. The cursor is a `Layout` value shared by reference:

```velo
var col = ui_col(24, 24, 10)
ui_label_in(w, col, "Name")
ui_input_in(w, col, "", 260)
ui_button_in(w, col, "Save", ui_cb_none())
println(str(ui_layout_w(col)) + "x" + str(ui_layout_h(col)))
```

`ui_put(w, l, id)` places an already-created widget at the cursor and
advances it by the widget's measured size; the `*_in` constructors are
shorthands for `ui_put(w, l, ui_*(...))`. `ui_spacer(l, n)` skips `n` pixels.
`ui_slot(l, h)` and `ui_slot_x(l, w)` reserve a fixed advance on one axis.

### Flex boxes

`ui_box(w, x, y, width, height, row, gap)` creates an invisible container
(`row = 0` column, `row = 1` row). Add children through
`ui_box_body(w, boxId)`:

- `ui_box_pad(w, id, p)`, `ui_box_gap(w, id, gap)`.
- `ui_box_align(w, id, a)` sets the cross axis: `AL_START`, `AL_CENTER`,
  `AL_END`, `AL_STRETCH`.
- `ui_box_justify(w, id, j)` sets the main axis: `JS_START`, `JS_CENTER`,
  `JS_END`, `JS_BETWEEN`.
- `ui_grow(w, id, weight)` gives a child a flex weight;
  `ui_put_grow(w, l, id, weight)` places it and sets the weight at once.

The box positions its children every frame from their natural size, so a
resized box reflows live; when the content no longer fits, grow items shrink
proportionally down to 1 px.

### Anchors

`ui_anchor(w, id, ax, ay)` makes a widget follow its container (the window,
or the widget's parent panel/box):

- `AN_FIXED` keeps the position and size.
- `AN_STRETCH` keeps the margins and grows/shrinks with the container.
- `AN_END` keeps the distance to the far edge and moves with it.

`ui_fill(w, id)` is `ui_anchor(w, id, AN_STRETCH, AN_STRETCH)`. Anchors are
margin-based and recomputed from the current container size, so shrinking and
growing back restores the exact geometry. Children of a resized container
follow it through the parent chain.

## Styling and theming

`ui_theme(w, "dark")` and `ui_theme(w, "light")` select a built-in theme;
`ui_style(w, style)` installs a custom `Style` table and `ui_style_get(w)`
returns the current one. A `Style` holds the palette and metrics: `bg`,
`surface`, `surfaceHover`, `surfaceDown`, `text`, `muted`, `accent`,
`accentHover`, `accentText`, `border`, `focus`, `radius`, `radiusSm`, `pad`,
`gap`, `btnH`, `rowH`, `fontH`, `fontTitleH`. Metric fields scale with the
window DPI (`ui_scale(w, v)` converts a logical 96-dpi length to physical
pixels). `style_dark()`, `style_light()`, `theme_get(name)` and
`theme_names()` are available for building custom themes.

Per-widget overrides are inline styles; each setter takes the widget id and
returns it, so calls can be nested inside `ui_put`:

- `ui_size(w, id, width, height)`, `ui_pos(w, id, x, y)`
- `ui_radius(w, id, r)`, `ui_bg(w, id, c)`, `ui_fg(w, id, c)`,
  `ui_border(w, id, c)`, `ui_opacity(w, id, pct)`
- `ui_padding(w, id, p)` for container insets
- `ui_clear_style(w, id)` drops all overrides

A `Look` is a reusable style object (the closest thing to a CSS class):
`look_new()` starts with every field unset (`-1`); set `w`, `h`, `radius`,
`bg`, `fg`, `border`, `opa` and apply it with `ui_look(w, id, look)`.

Colors are 32-bit ARGB integers:

- `col(r, g, b)`, `argb(a, r, g, b)`, `col_hex(0xRRGGBB)`,
  `col_hex_a(0xAARRGGBB)`, `col_css("#rrggbb")` (also `#rgb`, `#rrggbbaa`,
  with or without `#`; invalid input returns magenta).
- `col_r/g/b/a(c)`, `col_alpha(c, a)`, `col_fade(c, pct)`,
  `col_mix(a, b, pct)`, `col_lighten(c, pct)`, `col_darken(c, pct)`,
  `col_over(top, under)`.

## Keyboard and mouse

| Input | Action |
|---|---|
| Tab / Shift+Tab | Move focus across focusable widgets |
| Space / Enter | Activate a focused button, toggle a checkbox, pick a radio, open/commit a dropdown |
| Arrows | Move list selection/focus, radio group selection, slider value, dropdown highlight |
| Home / End / PageUp / PageDown | Jump to the first/last row, page through lists, jump the slider |
| Esc | Close an open dropdown popup, otherwise close the window |
| Shift+arrows / Shift+Home/End | Extend a text selection |
| Ctrl+A / C / X / V | Select all, copy, cut, paste in text fields |
| Mouse click / drag | Click widgets, drag sliders and text selections, click dropdown rows |
| Ctrl+click / Shift+click | Toggle or extend a multi-select list selection |
| Wheel | Scroll the hovered list, multi-select list or text area |

The pointer over a widget sets the cursor kind (`ui_cursor(w)`: 0 arrow,
1 hand, 2 I-beam). Hovering and pressing are tracked per widget for visual
feedback, and focus is shown with an accent ring.

## Input injection and testing hooks

The same input path a real mouse and keyboard take is available
programmatically, which is how the package tests run headless:

- `ui_click(w, x, y)`, `ui_move(w, x, y)`, `ui_key(w, vk)`,
  `ui_type(w, codepoint)` (key codes `VK_*` are exported by the package).
- `ui_focus(w, id)`, `ui_hover_id(w)`, `ui_cursor(w)`,
  `ui_cursor_of(w, id)`, `ui_fired(w)`.
- `ui_window_offscreen` + `ui_frame` render deterministic pixels into the
  framebuffer; `fb_get(fb, x, y)` reads a pixel and `ui_find(w, id)` returns
  the widget record (`Widget`) for geometry assertions.

## Modules

| Import | Contents |
|---|---|
| `pkg:gui` | facade: window lifecycle, widgets, layout, styling, run loop |
| `pkg:gui/theme` | `Style`, `Look`, dark/light themes, style scaling |
| `pkg:gui/paint` | framebuffer, anti-aliased shapes, GDI text, color helpers |
| `pkg:gui/widget` | widget record, widget kinds, hit-test and focus rules |
| `pkg:gui/win32` | Win32 window, message loop, DPI, cursors, clipboard |

`import "pkg:gui"` already brings the whole flat namespace in, so the
submodules are listed for reference rather than required for normal use.

## Package layout

```text
velo.toml          package manifest (entry src/gui.velo)
src/gui.velo       window, widgets, layout, input and run loop
src/paint.velo     framebuffer, shapes, text and colors
src/theme.velo     Style, Look and built-in themes
src/widget.velo    Widget record and helpers
src/win32.velo     Win32 bridge, message pump, DPI and clipboard
tests/velo.toml    test project manifest (gui = { path = ".." })
tests/gui_*.velo   headless, window and snapshot tests
docs/showcase.png  screenshot of tests/gui_showcase.velo
```

## Testing

Every test imports the package through its public entry
(`import "pkg:gui"`), resolved by `tests/velo.toml`. Run one test from the
package directory:

```sh
velocodex run tests/gui_layout_test.velo
```

Headless tests cover clipping and panel nesting, layout and anchors, widget
behaviour, keyboard/mouse input, text selection and clipboard, dropdowns,
tabs, radio groups, multi-select lists, sliders, progress styles, tooltips
and spinners, styling, rendering and a golden hash across themes:

```text
tests/gui_clip_test.velo      tests/gui_layout_test.velo      tests/gui_slider_test.velo
tests/gui_dropdown_test.velo  tests/gui_multilist_test.velo   tests/gui_style_test.velo
tests/gui_golden_test.velo    tests/gui_progress_test.velo    tests/gui_tabs_test.velo
tests/gui_input_test.velo     tests/gui_radio_test.velo       tests/gui_textarea_test.velo
tests/gui_render_test.velo    tests/gui_tipspin_test.velo     tests/gui_widgets_test.velo
```

Real-window tests open an actual Win32 window and read pixels back from the
window DC (`tests/gui_window_test.velo`, `tests/gui_smoke.velo`); the demo
(`tests/gui_demo.velo`) and interactive showcase (`tests/gui_showcase.velo`)
run as timed or interactive apps. `tests/gui_snapshot.velo` renders the
widget set offscreen and writes PNG snapshots to `build/gui_shot.png` and
`build/gui_shot_light.png` using a self-contained PNG writer.

## Platform support and limits

- Windows x64 only. `ui_window` reports an error when the Win32 bridge cannot
  create the window; the offscreen mode still requires Windows GDI for text
  and DIB rendering.
- One active window per process is the supported model; the run loop drives
  one window at a time.
- Callbacks are top-level functions with the signature
  `(id: Int, user: Ptr) -> Unit`; there are no closures, so application state
  is passed through `ui_user` or heap cells.
- Text uses GDI's single default UI font (regular and bold); there is no rich
  text, inline styling, IME composition or multi-font layout.
- The package is allocation-free on per-frame paths: scratch buffers live in
  the framebuffer and widget records rather than being allocated each frame.
