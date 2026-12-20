# gui

Minimal native windowing for Velocode on Windows, in pure Velo. It calls
Win32 through the language's own bridge - `@dlopen`/`@dlsym`/`@call_ptr` - so
no compiler intrinsic is needed beyond the standard library.

## What it provides

- `app_new(title, w, h)` - register a window class and create a visible window.
- `app_new_timed(title, w, h, ms)` - the same, plus a timer that closes it.
- `app_set_text(a, text)` - set the text painted in `WM_PAINT`.
- `app_run(a)` - run the message loop until the window closes.

The window procedure is a Velo function; per-window state is a heap block
whose address is stored with `SetWindowLongPtrW(GWLP_USERDATA)`, the classic
Win32 pattern (a callback cannot see script variables).

## Installation

```toml
# your project's velo.toml
[dependencies]
gui = "github:ZFOURTYONE2716/velo-gui"
```

## Quick start

```velo
import "pkg:gui" as gui

var a = gui.app_new("velo demo", 640, 400)
if a.ok:
    gui.app_set_text(a, "Hello from Velo")
    gui.app_run(a)
else:
    println(a.err)
```

A windowed application without a console can be requested with a
`[GUI-APP]` marker on the first line of the file: the compiler then writes a
PE with the Windows GUI subsystem instead of the console one.

## Platform support

Windows x64 only for now: the binding loads `user32.dll`, `gdi32.dll` and
`kernel32.dll`. On other platforms `app_new` reports an error instead of
drawing. The same bridge (`dlopen`/`dlsym`/`call_ptr`) is what a Linux or
macOS backend would use with `libX11`/`libcocoa`, plus `@syscall` on Linux.

## Limits

- One window, text painting only: no widgets, no input handling beyond the
  default procedure, no double buffering.
- The paint text is a single string; drawing happens on every `WM_PAINT`.
- No DPI awareness or font selection yet.

## Testing

```sh
velocode run tests/gui_smoke.velo
```

The smoke test opens a 480x320 window that closes itself from a timer after
1.2 seconds, so it runs unattended.
