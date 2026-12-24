
# Documentation

Namespaces: [main](#main)

---

# main

## Aliases for 'main'

```js
alias MockBackend for TestBackend
alias Modal for Dialog
alias ProgressBar for Gauge
alias Throbber for Spinner
```

## Enums for 'main'

```js
// Horizontal text alignment used by `Block` titles, `Paragraph` lines, `Table` columns, and `Divider`.
+ enum Alignment { left, center, right }
// Box-drawing border style for a `Block`.
+ enum BorderType { none, plain, rounded, double, thick, dashed, ascii }
// The representation of a terminal color.
+ enum ColorKind { reset, ansi, indexed, rgb }
// Terminal color capability level used for automatic color downgrading.
+ enum ColorProfile { no_color, ansi16, ansi256, truecolor }
// Kind of sizing rule for a `Constraint`.
+ enum ConstraintKind { fixed, percent, ratio, min, max, fill }
// Hardware terminal cursor shape (DECSCUSR `CSI Ps SP q`).
+ enum CursorShape { default_shape, blinking_block, steady_block, blinking_underline, steady_underline, blinking_bar, steady_bar }
// Axis along which a `Layout` splits an area.
+ enum Direction { horizontal, vertical }
// Distribution strategy when allocated child sizes are smaller than the available space.
+ enum Flex { start, center, end, space_between, space_around }
// Plot mode for a `Dataset` inside a `Chart`.
+ enum GraphType { line, scatter }
// Logical key codes produced by the terminal input parser.
+ enum Key { char, enter, tab, backtab, backspace, delete, esc, up, down, left, right, home, end, page_up, page_down, insert, f1, f2, f3, f4, f5, f6, f7, f8, f9, f10, f11, f12, unknown }
// Sub-cell marker rendering style for `Canvas` and `Chart`.
+ enum Marker { braille, half_block, dot, block }
// Mouse button associated with a `MouseEvent`.
+ enum MouseButton { left, middle, right, none }
// Kind of mouse action in a `MouseEvent`.
+ enum MouseKind { down, up, drag, move, scroll_up, scroll_down }
// Severity level for a `Toast` notification.
+ enum ToastLevel { info, success, warning, error }
// Screen anchor corner/edge for `ToastManager` overlays.
+ enum ToastPosition { top_right, top_left, bottom_right, bottom_left, top_center, bottom_center }
// Viewport presentation mode for `Terminal`.
+ enum ViewportMode { fullscreen, inline }
```

### Alignment

Horizontal text alignment used by `Block` titles, `Paragraph` lines, `Table` columns, and `Divider`.

### BorderType

Box-drawing border style for a `Block`.

### ColorKind

The representation of a terminal color.

### ColorProfile

Terminal color capability level used for automatic color downgrading.

### ConstraintKind

Kind of sizing rule for a `Constraint`.

### CursorShape

Hardware terminal cursor shape (DECSCUSR `CSI Ps SP q`).

### Direction

Axis along which a `Layout` splits an area.

### Flex

Distribution strategy when allocated child sizes are smaller than the available space.

### GraphType

Plot mode for a `Dataset` inside a `Chart`.

### Key

Logical key codes produced by the terminal input parser.

### Marker

Sub-cell marker rendering style for `Canvas` and `Chart`.

### MouseButton

Mouse button associated with a `MouseEvent`.

### MouseKind

Kind of mouse action in a `MouseEvent`.

### ToastLevel

Severity level for a `Toast` notification.

### ToastPosition

Screen anchor corner/edge for `ToastManager` overlays.

### ViewportMode

Viewport presentation mode for `Terminal`.

## Functions for 'main'

```js
// Returns whether stdout supports ANSI escape codes (delegates to `valk.ansi.supported()`).
+ fn ansi_supported() bool
// Zero-copy display width computation in terminal columns over a UTF-8 byte slice.
+ fn bytes_width(bytes: local &[u8]) uint
// Returns the terminal display width in columns of a Unicode codepoint: `0`, `1`, or `2`.
+ fn char_width(cp: u32) uint
// Detects the active terminal `ColorProfile` from environment variables (`NO_COLOR`, `COLORTERM`, `TERM`, and `WT_SESSION` on Windows).
+ fn detect_color_profile() ColorProfile
// Pure helper that determines a `ColorProfile` from explicit environment variable values.
+ fn detect_color_profile_from(no_color: String, colorterm: String, term: String) ColorProfile
// Runs an Elm/MVC-style `App` loop on `term`, handling events, periodic ticks, event batching / resize coalescing, and diffed redraws.
+ fn run_app(term: Terminal, app: App, options: AppOptions (AppOptions{})) void !TuiError
// Runs a functional TUI event loop on `term` using allocation-free `local fn` hooks for event handling (`on_event`) and rendering (`on_render`).
+ fn run_loop(term: Terminal, on_event: local fn(Event)(bool), on_render: local fn(Frame)(), options: AppOptions (AppOptions{})) void !TuiError
// Returns the terminal display width in columns of a UTF-8 string.
+ fn string_width(s: String) uint
// Decodes a single UTF-8 codepoint starting at byte `offset` in `s`.
+ fn utf8_decode_at(s: String, offset: uint) (u32, uint)
// Zero-copy UTF-8 decoder operating directly on a byte slice starting at `offset`.
+ fn utf8_decode_bytes(bytes: local &[u8], offset: uint) (u32, uint)
// Encodes a Unicode codepoint as a UTF-8 string.
+ fn utf8_encode(cp: u32) String
// Encodes a Unicode codepoint as UTF-8 into caller-provided `out` slice without heap allocation.
+ fn utf8_encode_in(cp: u32, out: local mut &[u8]) uint
// Returns whether console output expects UTF-8 (delegates to `valk.ansi.utf8_supported()`).
+ fn utf8_supported() bool
```

### ansi_supported

Returns whether stdout supports ANSI escape codes (delegates to `valk.ansi.supported()`).

### bytes_width

Zero-copy display width computation in terminal columns over a UTF-8 byte slice.

### char_width

Returns the terminal display width in columns of a Unicode codepoint: `0`, `1`, or `2`.

### detect_color_profile

Detects the active terminal `ColorProfile` from environment variables
(`NO_COLOR`, `COLORTERM`, `TERM`, and `WT_SESSION` on Windows).

### detect_color_profile_from

Pure helper that determines a `ColorProfile` from explicit environment variable values.

### run_app

Runs an Elm/MVC-style `App` loop on `term`, handling events, periodic ticks, event batching
/ resize coalescing, and diffed redraws.

When `options.manage_terminal` is `true` (the default), manages terminal setup and
restores the terminal via `defer term.close()` on exit.

### run_loop

Runs a functional TUI event loop on `term` using allocation-free `local fn` hooks for
event handling (`on_event`) and rendering (`on_render`).

Return `false` from `on_event` to exit cleanly.

### string_width

Returns the terminal display width in columns of a UTF-8 string.

### utf8_decode_at

Decodes a single UTF-8 codepoint starting at byte `offset` in `s`.

Returns `(codepoint, byte_length)`. Invalid bytes decode as U+FFFD with length 1.

### utf8_decode_bytes

Zero-copy UTF-8 decoder operating directly on a byte slice starting at `offset`.

Returns `(codepoint, byte_length)`. Invalid or truncated sequences, overlong encodings,
and UTF-16 surrogates decode as U+FFFD with length 1.

### utf8_encode

Encodes a Unicode codepoint as a UTF-8 string.

UTF-16 surrogates (`0xd800..0xdfff`) and invalid codepoints (`> 0x10ffff`) return `"\u{fffd}"`.

### utf8_encode_in

Encodes a Unicode codepoint as UTF-8 into caller-provided `out` slice without heap allocation.

UTF-16 surrogates (`0xd800..0xdfff`) and out-of-range codepoints (`> 0x10ffff`) are encoded
as U+FFFD (`EF BF BD`). Returns the number of bytes written (`1..4`), or `0` if `out` is too small.

### utf8_supported

Returns whether console output expects UTF-8 (delegates to `valk.ansi.utf8_supported()`).

## Classes for 'main'

```js
// Real TTY backend using POSIX `termios`/`ioctl`/`poll` on Linux and macOS, or Win32 virtual terminal console APIs on Windows.
+ class AnsiBackend is Backend {
    // Enables raw mode on the terminal and installs a `SIGWINCH` resize handler on POSIX, saving the previous signal handler so `leave_raw_mode()` restores it cleanly.
    + fn enter_raw_mode() void !TuiError
    // Returns whether the input and output descriptors are connected to a TTY.
    + fn is_tty() bool
    // Restores the saved terminal mode settings and previous `SIGWINCH` handler. Safe to call multiple times.
    + fn leave_raw_mode() void !TuiError
    // Creates an `AnsiBackend` attached to standard input (`0`) and standard output (`1`).
    + static fn new(in_fd: i32 (0), out_fd: i32 (1)) AnsiBackend
    // Reads the next event, waiting up to `timeout_ms` milliseconds.
    + fn read_event(timeout_ms: uint) ?(Event) !TuiError
    // Queries the current terminal dimensions `(width, height)`. Defaults to `(80, 24)` if unavailable.
    + fn size() (uint, uint)
    // Writes all `bytes` to the terminal output descriptor, retrying on `EINTR`.
    + fn write(bytes: local &[u8]) void !TuiError
}
```

### AnsiBackend

Real TTY backend using POSIX `termios`/`ioctl`/`poll` on Linux and macOS, or Win32
virtual terminal console APIs on Windows.

#### enter_raw_mode

Enables raw mode on the terminal and installs a `SIGWINCH` resize handler on POSIX,
saving the previous signal handler so `leave_raw_mode()` restores it cleanly.

#### is_tty

Returns whether the input and output descriptors are connected to a TTY.

#### leave_raw_mode

Restores the saved terminal mode settings and previous `SIGWINCH` handler. Safe to call multiple times.

#### new

Creates an `AnsiBackend` attached to standard input (`0`) and standard output (`1`).

#### read_event

Reads the next event, waiting up to `timeout_ms` milliseconds.

Retries cleanly on `EINTR` and throws `TuiError.io_error` on EOF/hangup so event loops
terminate instead of busy-spinning.

#### size

Queries the current terminal dimensions `(width, height)`. Defaults to `(80, 24)` if unavailable.

#### write

Writes all `bytes` to the terminal output descriptor, retrying on `EINTR`.

```js
// Elm/MVC-style application interface driven by `run_app()`.
+ interface App {
    // Processes an incoming `Event` (key, mouse, resize, paste, or tick).
    + fn update(event: Event) bool
    // Draws the current application state into `frame`.
    + fn view(frame: Frame) void
}
```

### App

Elm/MVC-style application interface driven by `run_app()`.

#### update

Processes an incoming `Event` (key, mouse, resize, paste, or tick).

Return `true` to continue running or `false` to exit the event loop cleanly.

#### view

Draws the current application state into `frame`.

```js
// Configuration options for `run_app()` and `run_loop()`.
+ class AppOptions {
    // Whether to enable terminal focus gain/loss reporting (`?1004h`) when `manage_terminal` is true.
    + focus_events: bool
    // When `> 0` and `manage_terminal` is true, configures an inline viewport of this height instead of entering the alternate screen buffer.
    + inline_height: uint
    // Whether to enable Kitty keyboard protocol enhancement when `manage_terminal` is true.
    + kitty_keyboard: bool
    // Whether `run_app()` should enter raw mode, alternate screen (unless `inline_height > 0`), hide cursor, and restore everything automatically on exit. Set to `false` for custom or headless setups.
    + manage_terminal: bool
    // Maximum number of immediately queued events drained in a single batch before redrawing (coalesces rapid key repeat, mouse drag, and resize bursts; `1` disables batching).
    + max_batch_events: uint
    // Maximum number of loop iterations (`0` means unlimited; useful for bounded headless tests).
    + max_iterations: uint
    // Whether to enable SGR 1006 mouse tracking when `manage_terminal` is true.
    + mouse: bool
    // Whether to also track mouse hover movement (`?1003h`) when `mouse` is true.
    + mouse_motion: bool
    // Tick interval in milliseconds (`0` disables periodic `TickEvent`s).
    + tick_ms: uint
}
```

### AppOptions

Configuration options for `run_app()` and `run_loop()`.

#### focus_events

Whether to enable terminal focus gain/loss reporting (`?1004h`) when `manage_terminal` is true.

#### inline_height

When `> 0` and `manage_terminal` is true, configures an inline viewport of this height instead
of entering the alternate screen buffer.

#### kitty_keyboard

Whether to enable Kitty keyboard protocol enhancement when `manage_terminal` is true.

#### manage_terminal

Whether `run_app()` should enter raw mode, alternate screen (unless `inline_height > 0`),
hide cursor, and restore everything automatically on exit. Set to `false` for custom or headless setups.

#### max_batch_events

Maximum number of immediately queued events drained in a single batch before redrawing
(coalesces rapid key repeat, mouse drag, and resize bursts; `1` disables batching).

#### max_iterations

Maximum number of loop iterations (`0` means unlimited; useful for bounded headless tests).

#### mouse

Whether to enable SGR 1006 mouse tracking when `manage_terminal` is true.

#### mouse_motion

Whether to also track mouse hover movement (`?1003h`) when `mouse` is true.

#### tick_ms

Tick interval in milliseconds (`0` disables periodic `TickEvent`s).

```js
// Axis configuration for `Chart` (`min >= max` triggers automatic data-bounds detection).
+ struct Axis {
    // Optional tick labels distributed evenly along the axis.
    + labels: Array[String]
    // Maximum axis value (auto-computed when `min >= max`).
    + max: f64
    // Minimum axis value (auto-computed when `min >= max`).
    + min: f64
    // Axis line and label style.
    + style: Style
    // Optional axis title.
    + title: String
}
```

### Axis

Axis configuration for `Chart` (`min >= max` triggers automatic data-bounds detection).

#### labels

Optional tick labels distributed evenly along the axis.

#### max

Maximum axis value (auto-computed when `min >= max`).

#### min

Minimum axis value (auto-computed when `min >= max`).

#### style

Axis line and label style.

#### title

Optional axis title.

```js
// Pluggable terminal I/O backend implemented by `AnsiBackend` (real TTY) and `TestBackend`.
+ interface Backend {
    // Switches the underlying terminal into raw mode.
    + fn enter_raw_mode() void !TuiError
    // Restores the terminal's original cooked mode settings.
    + fn leave_raw_mode() void !TuiError
    // Waits up to `timeout_ms` milliseconds for the next input or resize event.
    + fn read_event(timeout_ms: uint) ?(Event) !TuiError
    // Returns the current terminal dimensions as `(width, height)` in cells.
    + fn size() (uint, uint)
    // Writes raw bytes (such as ANSI escape sequences and UTF-8 text) to the terminal.
    + fn write(bytes: local &[u8]) void !TuiError
}
```

### Backend

Pluggable terminal I/O backend implemented by `AnsiBackend` (real TTY) and `TestBackend`.

#### enter_raw_mode

Switches the underlying terminal into raw mode.

#### leave_raw_mode

Restores the terminal's original cooked mode settings.

#### read_event

Waits up to `timeout_ms` milliseconds for the next input or resize event.

Returns `null` when the timeout elapses with no event.

#### size

Returns the current terminal dimensions as `(width, height)` in cells.

#### write

Writes raw bytes (such as ANSI escape sequences and UTF-8 text) to the terminal.

```js
// A single labeled bar entry in a `BarChart`.
+ struct Bar {
    // Category label displayed beneath the bar.
    + label: String
    // Optional per-bar style override (defaults to `BarChart.bar_style` when `null`).
    + style: ?Style
    // Numeric value determining bar height.
    + value: uint

    // Creates a `Bar` with `label`, `value`, and optional `style`.
    + static fn new(label: String, value: uint, style: ?Style (null)) Bar
}
```

### Bar

A single labeled bar entry in a `BarChart`.

#### label

Category label displayed beneath the bar.

#### style

Optional per-bar style override (defaults to `BarChart.bar_style` when `null`).

#### value

Numeric value determining bar height.

#### new

Creates a `Bar` with `label`, `value`, and optional `style`.

```js
// Vertical bar chart widget for terminal dashboards with auto-scaling, optional value labels, and per-bar styling.
+ class BarChart is Widget {
    // Horizontal gap in columns between adjacent bars.
    + bar_gap: uint
    // Default style for filled bar columns.
    + bar_style: Style
    // Width of each bar in columns (minimum `1`).
    + bar_width: uint
    // Bars to render left-to-right.
    + bars: Array[Bar]
    // Optional surrounding `Block`.
    + block: ?Block
    // Style for bottom category labels.
    + label_style: Style
    // Explicit maximum scale (`0` auto-scales to the highest bar value).
    + max_value: uint
    // Whether to display the numeric value above/inside each bar.
    + show_values: bool
    // Base style for the chart area.
    + style: Style
    // Style for numeric value labels.
    + value_style: Style

    // Creates a `BarChart` from `bars`.
    + static fn new(bars: Array[Bar]) BarChart
    // Renders the bar chart into `buf`.
    + fn render(area: Rect, buf: Buffer) void
}
```

### BarChart

Vertical bar chart widget for terminal dashboards with auto-scaling, optional value labels,
and per-bar styling.

#### bar_gap

Horizontal gap in columns between adjacent bars.

#### bar_style

Default style for filled bar columns.

#### bar_width

Width of each bar in columns (minimum `1`).

#### bars

Bars to render left-to-right.

#### block

Optional surrounding `Block`.

#### label_style

Style for bottom category labels.

#### max_value

Explicit maximum scale (`0` auto-scales to the highest bar value).

#### show_values

Whether to display the numeric value above/inside each bar.

#### style

Base style for the chart area.

#### value_style

Style for numeric value labels.

#### new

Creates a `BarChart` from `bars`.

#### render

Renders the bar chart into `buf`.

```js
// A container widget that draws an optional border (full or selective sides), top and bottom titles (plain or rich-text `Line`), background fill, and inner padding.
+ class Block is Widget {
    // Which edges of the border are drawn when `borders != BorderType.none`.
    + border_sides: BorderSides
    // Style applied to the border characters.
    + border_style: Style
    // Border drawing style (`none`, `plain`, `rounded`, `double`, `thick`).
    + borders: BorderType
    // Optional plain-text title drawn on the bottom edge.
    + bottom_title: String
    // Horizontal alignment of the bottom title.
    + bottom_title_alignment: Alignment
    // Optional rich-text `Line` title drawn on the bottom edge (takes precedence over `bottom_title`).
    + bottom_title_line: ?Line
    // Inner padding inside the border.
    + padding: Padding
    // Base background/foreground style filled across the entire block area.
    + style: Style
    // Optional plain-text title drawn on the top edge.
    + title: String
    // Horizontal alignment of the top title.
    + title_alignment: Alignment
    // Optional rich-text `Line` title drawn on the top edge (takes precedence over `title` when set).
    + title_line: ?Line
    // Style applied to the title (patched on top of `border_style`).
    + title_style: Style

    // Returns the content `Rect` inside this block's enabled border edges and padding.
    + fn inner(area: Rect) Rect
    // Renders the block background, border, and titles into `buf`, strictly clipped to `buf.area`.
    + fn render(area: Rect, buf: Buffer) void
}
```

### Block

A container widget that draws an optional border (full or selective sides), top and bottom
titles (plain or rich-text `Line`), background fill, and inner padding.

#### border_sides

Which edges of the border are drawn when `borders != BorderType.none`.

#### border_style

Style applied to the border characters.

#### borders

Border drawing style (`none`, `plain`, `rounded`, `double`, `thick`).

#### bottom_title

Optional plain-text title drawn on the bottom edge.

#### bottom_title_alignment

Horizontal alignment of the bottom title.

#### bottom_title_line

Optional rich-text `Line` title drawn on the bottom edge (takes precedence over `bottom_title`).

#### padding

Inner padding inside the border.

#### style

Base background/foreground style filled across the entire block area.

#### title

Optional plain-text title drawn on the top edge.

#### title_alignment

Horizontal alignment of the top title.

#### title_line

Optional rich-text `Line` title drawn on the top edge (takes precedence over `title` when set).

#### title_style

Style applied to the title (patched on top of `border_style`).

#### inner

Returns the content `Rect` inside this block's enabled border edges and padding.

#### render

Renders the block background, border, and titles into `buf`, strictly clipped to `buf.area`.

```js
// Selective border edge mask for `Block` (defaults to all four sides enabled).
+ struct BorderSides {
    // Draw bottom border edge.
    + bottom: bool
    // Draw left border edge.
    + left: bool
    // Draw right border edge.
    + right: bool
    // Draw top border edge.
    + top: bool

    // All four border edges enabled.
    + static fn all() BorderSides
    // Only left and right edges enabled.
    + static fn left_right() BorderSides
    // No border edges enabled.
    + static fn none() BorderSides
    // Only top and bottom edges enabled.
    + static fn top_bottom() BorderSides
}
```

### BorderSides

Selective border edge mask for `Block` (defaults to all four sides enabled).

#### bottom

Draw bottom border edge.

#### left

Draw left border edge.

#### right

Draw right border edge.

#### top

Draw top border edge.

#### all

All four border edges enabled.

#### left_right

Only left and right edges enabled.

#### none

No border edges enabled.

#### top_bottom

Only top and bottom edges enabled.

```js
// Reusable 2x4-per-cell Unicode Braille pixel grid for high-resolution terminal graphics.
+ class BrailleGrid {
    // Height in terminal cells.
    + height: uint
    // Width in terminal cells.
    + width: uint

    // Clears every dot and color in the grid without reallocating.
    + fn clear() void
    // Draws a circle outline centered at `(cx, cy)` with pixel `radius` using the midpoint algorithm.
    + fn draw_circle(cx: int, cy: int, radius: int, color: Color (.{})) void
    // Draws an integer Bresenham line from `(x0, y0)` to `(x1, y1)` in pixel coordinates.
    + fn draw_line(x0: int, y0: int, x1: int, y1: int, color: Color (.{})) void
    // Draws a rectangle outline in pixel coordinates.
    + fn draw_rect(x: int, y: int, w: int, h: int, color: Color (.{})) void
    // Creates a blank `BrailleGrid` covering `width` x `height` terminal cells (`width * 2` x `height * 4` pixels).
    + static fn new(width: uint, height: uint) BrailleGrid
    // Height in Braille sub-pixels (`height * 4`).
    + get pixel_height: uint
    // Width in Braille sub-pixels (`width * 2`).
    + get pixel_width: uint
    // Flushes all non-empty Braille cells into `buf` starting at `(area.x, area.y)`.
    + fn render(area: Rect, buf: Buffer, base_style: Style (.{})) void
    // Resizes the grid to `width` x `height` cells and clears all pixels.
    + fn resize(width: uint, height: uint) void
    // Sets the Braille sub-pixel at `(px, py)` (0-based from top-left) with `color`.
    + fn set(px: uint, py: uint, color: Color (.{})) void
    // Clears the Braille sub-pixel at `(px, py)`.
    + fn unset(px: uint, py: uint) void
}
```

### BrailleGrid

Reusable 2x4-per-cell Unicode Braille pixel grid for high-resolution terminal graphics.

#### height

Height in terminal cells.

#### width

Width in terminal cells.

#### clear

Clears every dot and color in the grid without reallocating.

#### draw_circle

Draws a circle outline centered at `(cx, cy)` with pixel `radius` using the midpoint algorithm.

#### draw_line

Draws an integer Bresenham line from `(x0, y0)` to `(x1, y1)` in pixel coordinates.

#### draw_rect

Draws a rectangle outline in pixel coordinates.

#### new

Creates a blank `BrailleGrid` covering `width` x `height` terminal cells
(`width * 2` x `height * 4` pixels).

#### pixel_height

Height in Braille sub-pixels (`height * 4`).

#### pixel_width

Width in Braille sub-pixels (`width * 2`).

#### render

Flushes all non-empty Braille cells into `buf` starting at `(area.x, area.y)`.

#### resize

Resizes the grid to `width` x `height` cells and clears all pixels.

#### set

Sets the Braille sub-pixel at `(px, py)` (0-based from top-left) with `color`.

#### unset

Clears the Braille sub-pixel at `(px, py)`.

```js
// A 2D grid of styled terminal cells supporting clipping, wide characters, and ANSI diffing.
+ class Buffer {
    // Bounding rectangle of this buffer (origin is always `(0, 0)`).
    + area: Rect
    // Row-major cell storage of length `area.width * area.height`.
    ~ cells: Array[Cell]

    // Resets every cell in the buffer to a default space.
    + fn clear() void
    // Resets cells inside `rect` (clipped to the buffer) to default spaces.
    + fn clear_rect(rect: Rect) void
    // Copies dimensions and cell contents from `other` into `this`.
    + fn copy_from(other: Buffer) void
    // Emits minimal ANSI escape sequences into `out` to update the terminal from `prev` to `this`.
    + fn diff_to_ansi(prev: Buffer, out: ByteBuffer, full_redraw: bool (false)) void
    // Emits minimal ANSI escape sequences into `out`, downgrading cell colors to `profile`.
    + fn diff_to_ansi_for(prev: Buffer, out: ByteBuffer, profile: ColorProfile, full_redraw: bool (false)) void
    // Streams minimal ANSI diff escape sequences downgraded to `profile` into any `io.Writer`.
    + fn diff_to_ansi_for_into(prev: Buffer, out: Writer, profile: ColorProfile, full_redraw: bool (false)) void !io:IoError
    // Streams minimal ANSI diff escape sequences into any `io.Writer`.
    + fn diff_to_ansi_into(prev: Buffer, out: Writer, full_redraw: bool (false)) void !io:IoError
    // Creates a blank buffer matching the dimensions of `area`.
    + static fn empty(area: Rect) Buffer
    // Fills `rect` (clipped to the buffer) with `symbol` and `style`.
    + fn fill(rect: Rect, symbol: String, style: Style) void
    // Returns the cell at `(x, y)`, or `null` if out of bounds.
    + fn get(x: uint, y: uint) ?Cell
    // Buffer height in rows.
    + get height: uint
    // Returns whether `(x, y)` is inside the buffer bounds.
    + fn in_bounds(x: uint, y: uint) bool
    // Creates a blank buffer of `width` columns by `height` rows.
    + static fn new(width: uint, height: uint) Buffer
    // Resizes the buffer to `width` x `height` and clears all cells.
    + fn resize(width: uint, height: uint) void
    // Returns the plain text of row `y` (without ANSI styles), or `""` if out of bounds.
    + fn row_text(y: uint) String
    // Writes UTF-8 `bytes` starting at `(x, y)` with `style`, clipping at the buffer edge.
    + fn set_bytes(x: uint, y: uint, bytes: local &[u8], style: Style) uint
    // Zero-copy / low-allocation write of UTF-8 `bytes` starting at `(x, y)` with `style`, clipped to `max_width` columns and buffer bounds. Returns the number of columns written.
    + fn set_bytes_clipped(x: uint, y: uint, max_width: uint, bytes: local &[u8], style: Style) uint
    // Sets a single cell at `(x, y)` with `symbol` and `style`.
    + fn set_cell(x: uint, y: uint, symbol: String, style: Style) void
    // Writes a rich-text `Line` starting at `(x, y)`, clipping at the buffer edge.
    + fn set_line(x: uint, y: uint, line: Line) uint
    // Writes a rich-text `Line` starting at `(x, y)`, clipped to `max_width` columns.
    + fn set_line_clipped(x: uint, y: uint, max_width: uint, line: Line, base_style: Style (.{})) uint
    // Writes a rich-text `Line` starting at `(x, y)`, skipping `scroll_x` display columns from the left and clipping to `max_width` columns. Returns the number of columns written.
    + fn set_line_scrolled(x: uint, y: uint, max_width: uint, scroll_x: uint, line: Line, base_style: Style (.{})) uint
    // Writes a single styled `Span` starting at `(x, y)`, clipped to `max_width` columns.
    + fn set_span(x: uint, y: uint, max_width: uint, span: Span, base_style: Style (.{})) uint
    // Writes `text` starting at `(x, y)` with `style`, clipping at the buffer edge.
    + fn set_string(x: uint, y: uint, text: String, style: Style) uint
    // Writes `text` starting at `(x, y)` with `style`, clipped to `max_width` columns and the buffer bounds. Returns the number of columns written.
    + fn set_string_clipped(x: uint, y: uint, max_width: uint, text: String, style: Style) uint
    // Patches `style` onto every cell inside `rect` (clipped to the buffer).
    + fn set_style(rect: Rect, style: Style) void
    // Returns all rows joined by `"\n"`, useful for snapshot assertions in tests.
    + fn to_plain_string() String
    // Buffer width in columns.
    + get width: uint
    // Appends the plain text of row `y` (without ANSI styles) directly into `out`.
    + fn write_row_text(y: uint, out: ByteBuffer) void
}
```

### Buffer

A 2D grid of styled terminal cells supporting clipping, wide characters, and ANSI diffing.

#### area

Bounding rectangle of this buffer (origin is always `(0, 0)`).

#### cells

Row-major cell storage of length `area.width * area.height`.

#### clear

Resets every cell in the buffer to a default space.

#### clear_rect

Resets cells inside `rect` (clipped to the buffer) to default spaces.

#### copy_from

Copies dimensions and cell contents from `other` into `this`.

#### diff_to_ansi

Emits minimal ANSI escape sequences into `out` to update the terminal from `prev` to `this`.

When `full_redraw` is `true` or the buffer dimensions changed, clears the screen first
and redraws every non-blank cell.

#### diff_to_ansi_for

Emits minimal ANSI escape sequences into `out`, downgrading cell colors to `profile`.

#### diff_to_ansi_for_into

Streams minimal ANSI diff escape sequences downgraded to `profile` into any `io.Writer`.

#### diff_to_ansi_into

Streams minimal ANSI diff escape sequences into any `io.Writer`.

Fast-paths `ByteBuffer` writers with zero intermediate allocation.

#### empty

Creates a blank buffer matching the dimensions of `area`.

#### fill

Fills `rect` (clipped to the buffer) with `symbol` and `style`.

#### get

Returns the cell at `(x, y)`, or `null` if out of bounds.

#### height

Buffer height in rows.

#### in_bounds

Returns whether `(x, y)` is inside the buffer bounds.

#### new

Creates a blank buffer of `width` columns by `height` rows.

Dimensions are safely bounded so `width * height` cannot overflow or exhaust memory.

#### resize

Resizes the buffer to `width` x `height` and clears all cells.

Dimensions are safely bounded so `width * height` cannot overflow or exhaust memory.

#### row_text

Returns the plain text of row `y` (without ANSI styles), or `""` if out of bounds.

#### set_bytes

Writes UTF-8 `bytes` starting at `(x, y)` with `style`, clipping at the buffer edge.

Returns the number of columns written.

#### set_bytes_clipped

Zero-copy / low-allocation write of UTF-8 `bytes` starting at `(x, y)` with `style`,
clipped to `max_width` columns and buffer bounds. Returns the number of columns written.

Printable ASCII characters avoid heap allocation via a static single-character table.
Control bytes (C0, ESC, DEL, C1) are skipped safely.

#### set_cell

Sets a single cell at `(x, y)` with `symbol` and `style`.

Control characters (C0, ESC `0x1b`, DEL `0x7f`, C1 `U+0080..U+009F`) are stripped so
untrusted text cannot inject terminal escape sequences. Out-of-bounds writes are ignored.
Wide (2-column) characters mark the following cell as a continuation (`skip = true`) and
are replaced with a space if they would overflow the right edge. Overwriting either half
of an existing wide character clears its partner.

#### set_line

Writes a rich-text `Line` starting at `(x, y)`, clipping at the buffer edge.

Returns the number of columns written.

#### set_line_clipped

Writes a rich-text `Line` starting at `(x, y)`, clipped to `max_width` columns.

`base_style` is patched beneath `line.style` and each span's style.
Returns the number of columns written.

#### set_line_scrolled

Writes a rich-text `Line` starting at `(x, y)`, skipping `scroll_x` display columns
from the left and clipping to `max_width` columns. Returns the number of columns written.

#### set_span

Writes a single styled `Span` starting at `(x, y)`, clipped to `max_width` columns.

Returns the number of columns written.

#### set_string

Writes `text` starting at `(x, y)` with `style`, clipping at the buffer edge.

Returns the number of columns written.

#### set_string_clipped

Writes `text` starting at `(x, y)` with `style`, clipped to `max_width` columns
and the buffer bounds. Returns the number of columns written.

#### set_style

Patches `style` onto every cell inside `rect` (clipped to the buffer).

#### to_plain_string

Returns all rows joined by `"\n"`, useful for snapshot assertions in tests.

#### width

Buffer width in columns.

#### write_row_text

Appends the plain text of row `y` (without ANSI styles) directly into `out`.

Does nothing if `y` is out of bounds. Avoids intermediate buffer and string allocations.

```js
// 2D vector drawing canvas widget supporting Braille, half-block, dot, and block markers.
+ class Canvas is Widget {
    // Optional surrounding `Block`.
    + block: ?Block
    // Sub-cell marker rendering style.
    + marker: Marker
    // Base style for the canvas background and default foreground.
    + style: Style
    // World X-axis maximum.
    + x_max: f64
    // World X-axis minimum.
    + x_min: f64
    // World Y-axis maximum.
    + y_max: f64
    // World Y-axis minimum.
    + y_min: f64

    // Appends a retained text label and returns `this`.
    + fn add_label(x: f64, y: f64, text: String, style: Style (.{})) Canvas
    // Appends a retained line segment and returns `this`.
    + fn add_line(x0: f64, y0: f64, x1: f64, y1: f64, color: Color (.{})) Canvas
    // Appends a retained point and returns `this`.
    + fn add_point(x: f64, y: f64, color: Color (.{})) Canvas
    // Clears all retained shapes and labels.
    + fn clear() void
    // Creates a `Canvas` with world bounds `[x_min, x_max]` x `[y_min, y_max]`.
    + static fn new(x_min: f64, x_max: f64, y_min: f64, y_max: f64, marker: Marker (.braille)) Canvas
    // Renders this canvas into `buf` using an allocation-free `local fn` immediate-mode painter.
    + fn paint_with(area: Rect, buf: Buffer, painter: local fn(CanvasContext)()) void
    // Renders all retained shapes and labels into `buf`.
    + fn render(area: Rect, buf: Buffer) void
}
```

### Canvas

2D vector drawing canvas widget supporting Braille, half-block, dot, and block markers.

Use either retained shapes (`add_line`, `add_point`, `add_label` + `render`) or immediate-mode
painting via `paint_with(area, buf, fn(ctx) { ... })`.

#### block

Optional surrounding `Block`.

#### marker

Sub-cell marker rendering style.

#### style

Base style for the canvas background and default foreground.

#### x_max

World X-axis maximum.

#### x_min

World X-axis minimum.

#### y_max

World Y-axis maximum.

#### y_min

World Y-axis minimum.

#### add_label

Appends a retained text label and returns `this`.

#### add_line

Appends a retained line segment and returns `this`.

#### add_point

Appends a retained point and returns `this`.

#### clear

Clears all retained shapes and labels.

#### new

Creates a `Canvas` with world bounds `[x_min, x_max]` x `[y_min, y_max]`.

#### paint_with

Renders this canvas into `buf` using an allocation-free `local fn` immediate-mode painter.

#### render

Renders all retained shapes and labels into `buf`.

```js
// Immediate-mode drawing surface passed to `Canvas.paint_with()` using world coordinates (`x_min..x_max`, `y_min..y_max`, with `y` increasing upward).
+ class CanvasContext {
    // Height in terminal cells.
    + height: uint
    // Active marker rendering mode.
    + marker: Marker
    // Width in terminal cells.
    + width: uint
    // World X-axis maximum.
    + x_max: f64
    // World X-axis minimum.
    + x_min: f64
    // World Y-axis maximum.
    + y_max: f64
    // World Y-axis minimum.
    + y_min: f64

    // Draws a circle outline centered at world `(cx, cy)` with world radius `r`.
    + fn draw_circle(cx: f64, cy: f64, r: f64, color: Color (.{})) void
    // Draws a line segment between world coordinates `(x0, y0)` and `(x1, y1)`.
    + fn draw_line(x0: f64, y0: f64, x1: f64, y1: f64, color: Color (.{})) void
    // Draws a rectangle outline in world coordinates with bottom-left `(x, y)` and size `(w, h)`.
    + fn draw_rect(x: f64, y: f64, w: f64, h: f64, color: Color (.{})) void
    // Queues a text label to be drawn on top of the canvas at world coordinates `(x, y)`.
    + fn print_text(x: f64, y: f64, text: String, style: Style (.{})) void
    // Plots a single point at world coordinates `(x, y)`.
    + fn set_point(x: f64, y: f64, color: Color (.{})) void
}
```

### CanvasContext

Immediate-mode drawing surface passed to `Canvas.paint_with()` using world coordinates
(`x_min..x_max`, `y_min..y_max`, with `y` increasing upward).

#### height

Height in terminal cells.

#### marker

Active marker rendering mode.

#### width

Width in terminal cells.

#### x_max

World X-axis maximum.

#### x_min

World X-axis minimum.

#### y_max

World Y-axis maximum.

#### y_min

World Y-axis minimum.

#### draw_circle

Draws a circle outline centered at world `(cx, cy)` with world radius `r`.

#### draw_line

Draws a line segment between world coordinates `(x0, y0)` and `(x1, y1)`.

#### draw_rect

Draws a rectangle outline in world coordinates with bottom-left `(x, y)` and size `(w, h)`.

#### print_text

Queues a text label to be drawn on top of the canvas at world coordinates `(x, y)`.

#### set_point

Plots a single point at world coordinates `(x, y)`.

```js
// A single styled cell in a terminal `Buffer`.
+ struct Cell {
    // True for the trailing cell occupied by a 2-column wide character.
    + skip: bool
    // Visual style for this cell.
    + style: Style
    // The UTF-8 character or grapheme displayed in this cell.
    + symbol: String

    // Returns a blank default cell (`" "` with `Style.default()`).
    + static fn empty() Cell
    // Returns whether two cells have the same symbol, style, and skip flag.
    + fn equals(other: Cell) bool
    // Returns whether this cell is a default blank space.
    + fn is_empty_default() bool
}
```

### Cell

A single styled cell in a terminal `Buffer`.

#### skip

True for the trailing cell occupied by a 2-column wide character.

#### style

Visual style for this cell.

#### symbol

The UTF-8 character or grapheme displayed in this cell.

#### empty

Returns a blank default cell (`" "` with `Style.default()`).

#### equals

Returns whether two cells have the same symbol, style, and skip flag.

#### is_empty_default

Returns whether this cell is a default blank space.

```js
// 2D line and scatter plot widget with axes, tick labels, auto-scaling, Braille plotting, and legend.
+ class Chart is Widget {
    // Optional surrounding `Block`.
    + block: ?Block
    // Data series to plot.
    + datasets: Array[Dataset]
    // Whether to display a legend box when datasets have names.
    + show_legend: bool
    // Base style for the chart area.
    + style: Style
    // Horizontal X axis configuration.
    + x_axis: Axis
    // Vertical Y axis configuration.
    + y_axis: Axis

    // Creates a `Chart` from `datasets`.
    + static fn new(datasets: Array[Dataset]) Chart
    // Renders the chart axes, datasets, labels, and optional legend into `buf`.
    + fn render(area: Rect, buf: Buffer) void
}
```

### Chart

2D line and scatter plot widget with axes, tick labels, auto-scaling, Braille plotting, and legend.

#### block

Optional surrounding `Block`.

#### datasets

Data series to plot.

#### show_legend

Whether to display a legend box when datasets have names.

#### style

Base style for the chart area.

#### x_axis

Horizontal X axis configuration.

#### y_axis

Vertical Y axis configuration.

#### new

Creates a `Chart` from `datasets`.

#### render

Renders the chart axes, datasets, labels, and optional legend into `buf`.

```js
// Erases every cell inside `area` (resetting to blank spaces with optional `style`).
+ class Clear is Widget {
    // Fill style applied to cleared cells (defaults to `Style.default()`).
    + style: Style

    // Creates a default `Clear` widget.
    + static fn new(style: Style (.{})) Clear
    // Clears `area` in `buf`.
    + fn render(area: Rect, buf: Buffer) void
}
```

### Clear

Erases every cell inside `area` (resetting to blank spaces with optional `style`).

Essential before rendering floating modals, popups, or overlays on top of existing widgets.

#### style

Fill style applied to cleared cells (defaults to `Style.default()`).

#### new

Creates a default `Clear` widget.

#### render

Clears `area` in `buf`.

```js
// A terminal foreground or background color.
+ struct Color {
    // Blue channel for `rgb`.
    + b: u8
    // Green channel for `rgb`.
    + g: u8
    // Palette index for `ansi` (`0..15`) or `indexed` (`0..255`).
    + index: u8
    // Which color representation is active.
    + kind: ColorKind
    // Red channel for `rgb`.
    + r: u8

    // Returns one of the 16 standard ANSI colors (`0..15`).
    + static fn ansi(code: u8) Color
    // Standard ANSI black (color 0).
    + static fn black() Color
    // Standard ANSI blue (color 4).
    + static fn blue() Color
    // Bright ANSI black / dark gray (color 8).
    + static fn bright_black() Color
    // Bright ANSI blue (color 12).
    + static fn bright_blue() Color
    // Bright ANSI cyan (color 14).
    + static fn bright_cyan() Color
    // Bright ANSI green (color 10).
    + static fn bright_green() Color
    // Bright ANSI magenta (color 13).
    + static fn bright_magenta() Color
    // Bright ANSI red (color 9).
    + static fn bright_red() Color
    // Bright ANSI white (color 15).
    + static fn bright_white() Color
    // Bright ANSI yellow (color 11).
    + static fn bright_yellow() Color
    // Returns an independent copy of this color.
    + fn clone() Color
    // Standard ANSI cyan (color 6).
    + static fn cyan() Color
    // Downgrades this color to fit within `profile` (`no_color`, `ansi16`, `ansi256`, or `truecolor`).
    + fn downgrade(profile: ColorProfile) Color
    // Returns whether two colors are equal.
    + fn equals(other: Color) bool
    // Parses a hex color string (`"#RRGGBB"`, `"RRGGBB"`, `"#RGB"`, or `"RGB"`).
    + static fn from_hex(hex: local &[u8]) ?Color
    // Standard ANSI green (color 2).
    + static fn green() Color
    // Returns a 256-color palette color (`0..255`).
    + static fn indexed(index: u8) Color
    // Returns whether this color is the terminal default (`ColorKind.reset`).
    + fn is_reset() bool
    // Standard ANSI magenta (color 5).
    + static fn magenta() Color
    // Standard ANSI red (color 1).
    + static fn red() Color
    // Returns the terminal default color.
    + static fn reset() Color
    // Returns a 24-bit truecolor RGB color.
    + static fn rgb(r: u8, g: u8, b: u8) Color
    // Standard ANSI white / light gray (color 7).
    + static fn white() Color
    // Standard ANSI yellow (color 3).
    + static fn yellow() Color
}
```

### Color

A terminal foreground or background color.

#### b

Blue channel for `rgb`.

#### g

Green channel for `rgb`.

#### index

Palette index for `ansi` (`0..15`) or `indexed` (`0..255`).

#### kind

Which color representation is active.

#### r

Red channel for `rgb`.

#### ansi

Returns one of the 16 standard ANSI colors (`0..15`).

#### black

Standard ANSI black (color 0).

#### blue

Standard ANSI blue (color 4).

#### bright_black

Bright ANSI black / dark gray (color 8).

#### bright_blue

Bright ANSI blue (color 12).

#### bright_cyan

Bright ANSI cyan (color 14).

#### bright_green

Bright ANSI green (color 10).

#### bright_magenta

Bright ANSI magenta (color 13).

#### bright_red

Bright ANSI red (color 9).

#### bright_white

Bright ANSI white (color 15).

#### bright_yellow

Bright ANSI yellow (color 11).

#### clone

Returns an independent copy of this color.

#### cyan

Standard ANSI cyan (color 6).

#### downgrade

Downgrades this color to fit within `profile` (`no_color`, `ansi16`, `ansi256`, or `truecolor`).

#### equals

Returns whether two colors are equal.

#### from_hex

Parses a hex color string (`"#RRGGBB"`, `"RRGGBB"`, `"#RGB"`, or `"RGB"`).

Returns `null` if the string is not a valid 3- or 6-digit hexadecimal RGB color.

#### green

Standard ANSI green (color 2).

#### indexed

Returns a 256-color palette color (`0..255`).

#### is_reset

Returns whether this color is the terminal default (`ColorKind.reset`).

#### magenta

Standard ANSI magenta (color 5).

#### red

Standard ANSI red (color 1).

#### reset

Returns the terminal default color.

#### rgb

Returns a 24-bit truecolor RGB color.

#### white

Standard ANSI white / light gray (color 7).

#### yellow

Standard ANSI yellow (color 3).

```js
// Ready-to-use confirmation modal (`Yes` / `No` or custom confirm/cancel labels) with `y`/`n`/`Enter`/`Esc` keyboard shortcuts.
+ class Confirm is Widget {
    // Underlying `Dialog` widget (customizable for sizing, borders, and styles).
    + dialog: Dialog
    // Confirmation outcome once chosen (`true` = confirmed, `false` = cancelled, `null` = pending).
    + result: ?bool

    // Handles `y`/`Y` (confirm), `n`/`N`/`Esc` (cancel), `Left`/`Right`/`Tab` (switch focus), and `Enter`/`Space` (activate focused button). Returns `?bool` when resolved.
    + fn handle_key(ev: KeyEvent) ?bool
    // Creates a `Confirm` dialog with `title`, `message`, and optional button labels.
    + static fn new(title: String, message: String, confirm_label: String ("Yes"), cancel_label: String ("No")) Confirm
    // Renders the confirmation modal into `buf`.
    + fn render(area: Rect, buf: Buffer) void
}
```

### Confirm

Ready-to-use confirmation modal (`Yes` / `No` or custom confirm/cancel labels) with
`y`/`n`/`Enter`/`Esc` keyboard shortcuts.

#### dialog

Underlying `Dialog` widget (customizable for sizing, borders, and styles).

#### result

Confirmation outcome once chosen (`true` = confirmed, `false` = cancelled, `null` = pending).

#### handle_key

Handles `y`/`Y` (confirm), `n`/`N`/`Esc` (cancel), `Left`/`Right`/`Tab` (switch focus),
and `Enter`/`Space` (activate focused button). Returns `?bool` when resolved.

#### new

Creates a `Confirm` dialog with `title`, `message`, and optional button labels.

#### render

Renders the confirmation modal into `buf`.

```js
// Sizing constraint for a single child slot in a `Layout`.
+ struct Constraint {
    // Denominator for `ConstraintKind.ratio` (defaults to `1`).
    + den: uint
    // Constraint kind.
    + kind: ConstraintKind
    // Numeric parameter (cells, percentage, ratio numerator, or fill weight).
    + value: uint

    // Proportional share of remaining space with the given `weight` (defaults to `1`).
    + static fn fill(weight: uint (1)) Constraint
    // Exact size of `n` cells.
    + static fn fixed(n: uint) Constraint
    // At most `n` cells.
    + static fn max(n: uint) Constraint
    // At least `n` cells.
    + static fn min(n: uint) Constraint
    // `p` percent (`0..100`) of the available space.
    + static fn percent(p: uint) Constraint
    // Fractional `num / den` share of the available space (returns `0` when `den == 0`).
    + static fn ratio(num: uint, den: uint) Constraint
}
```

### Constraint

Sizing constraint for a single child slot in a `Layout`.

#### den

Denominator for `ConstraintKind.ratio` (defaults to `1`).

#### kind

Constraint kind.

#### value

Numeric parameter (cells, percentage, ratio numerator, or fill weight).

#### fill

Proportional share of remaining space with the given `weight` (defaults to `1`).

#### fixed

Exact size of `n` cells.

#### max

At most `n` cells.

#### min

At least `n` cells.

#### percent

`p` percent (`0..100`) of the available space.

#### ratio

Fractional `num / den` share of the available space (returns `0` when `den == 0`).

```js
// Hardware cursor position requested by a widget during rendering.
+ struct CursorPos {
    // 0-based column.
    + x: uint
    // 0-based row.
    + y: uint

    // Returns whether two cursor positions are equal.
    + fn equals(other: CursorPos) bool
}
```

### CursorPos

Hardware cursor position requested by a widget during rendering.

#### x

0-based column.

#### y

0-based row.

#### equals

Returns whether two cursor positions are equal.

```js
// A named data series rendered inside a `Chart`.
+ class Dataset {
    // Whether to draw connected lines or scatter points.
    + graph_type: GraphType
    // Marker resolution for this dataset.
    + marker: Marker
    // Series name displayed in the chart legend.
    + name: String
    // Data points `(x, y)` in world coordinates.
    + points: Array[Point]
    // Visual style (foreground color used for plotting and legend).
    + style: Style

    // Creates a `Dataset` with `name` and `points`.
    + static fn new(name: String, points: Array[Point], style: Style (Style.default().with_fg(Color.cyan()))) Dataset
}
```

### Dataset

A named data series rendered inside a `Chart`.

#### graph_type

Whether to draw connected lines or scatter points.

#### marker

Marker resolution for this dataset.

#### name

Series name displayed in the chart legend.

#### points

Data points `(x, y)` in world coordinates.

#### style

Visual style (foreground color used for plotting and legend).

#### new

Creates a `Dataset` with `name` and `points`.

```js
// Centered modal dialog overlay widget with title, body text/lines, selectable action buttons, background clearing, and built-in keyboard handling.
+ class Dialog is Widget {
    // Style for the dialog border.
    + border_style: Style
    // Border style for the dialog frame.
    + borders: BorderType
    // Style for unfocused buttons.
    + button_style: Style
    // Action button labels rendered along the bottom row (e.g. `["OK"]` or `["Yes", "No"]`).
    + buttons: Array[String]
    // Whether to apply dim styling to the underlying area behind the modal.
    + dim_backdrop: bool
    // Set to `true` when the user presses Escape to dismiss the dialog.
    + dismissed: bool
    // Index of the currently focused button.
    + focused_button: uint
    // Style for the focused button.
    + focused_button_style: Style
    // Explicit dialog height in rows (`0` uses `height_percent` of the parent area).
    + height: uint
    // Height percentage (`0..100`) when `height == 0`.
    + height_percent: uint
    // Optional rich-text `Line`s for the dialog body.
    + lines: Array[Line]
    // Plain-text dialog message body (ignored when `lines` is non-empty).
    + message: String
    // Base style for the dialog interior.
    + style: Style
    // Dialog title displayed on the top border.
    + title: String
    // Style for the dialog title.
    + title_style: Style
    // Explicit dialog width in columns (`0` uses `width_percent` of the parent area).
    + width: uint
    // Width percentage (`0..100`) when `width == 0`.
    + width_percent: uint

    // Computes the centered modal rectangle within `area`.
    + fn dialog_rect(area: Rect) Rect
    // Handles navigation (`Left`, `Right`, `Tab`, `Backtab`), activation (`Enter`, `Space`), and dismissal (`Esc`).
    + fn handle_key(ev: KeyEvent) ?uint
    // Creates a `Dialog` with `title`, `message`, and optional `buttons`.
    + static fn new(title: String, message: String, buttons: Array[String] (Array[String]{ "OK" })) Dialog
    // Renders the centered modal overlay (dimming backdrop if enabled, clearing modal rect, drawing border, body, and button bar) into `buf`.
    + fn render(area: Rect, buf: Buffer) void
    // Moves button focus to the next button (wrapping around).
    + fn select_next_button() void
    // Moves button focus to the previous button (wrapping around).
    + fn select_prev_button() void
}
```

### Dialog

Centered modal dialog overlay widget with title, body text/lines, selectable action buttons,
background clearing, and built-in keyboard handling.

#### border_style

Style for the dialog border.

#### borders

Border style for the dialog frame.

#### button_style

Style for unfocused buttons.

#### buttons

Action button labels rendered along the bottom row (e.g. `["OK"]` or `["Yes", "No"]`).

#### dim_backdrop

Whether to apply dim styling to the underlying area behind the modal.

#### dismissed

Set to `true` when the user presses Escape to dismiss the dialog.

#### focused_button

Index of the currently focused button.

#### focused_button_style

Style for the focused button.

#### height

Explicit dialog height in rows (`0` uses `height_percent` of the parent area).

#### height_percent

Height percentage (`0..100`) when `height == 0`.

#### lines

Optional rich-text `Line`s for the dialog body.

#### message

Plain-text dialog message body (ignored when `lines` is non-empty).

#### style

Base style for the dialog interior.

#### title

Dialog title displayed on the top border.

#### title_style

Style for the dialog title.

#### width

Explicit dialog width in columns (`0` uses `width_percent` of the parent area).

#### width_percent

Width percentage (`0..100`) when `width == 0`.

#### dialog_rect

Computes the centered modal rectangle within `area`.

#### handle_key

Handles navigation (`Left`, `Right`, `Tab`, `Backtab`), activation (`Enter`, `Space`),
and dismissal (`Esc`).

Returns the activated button index when confirmed, or `null` otherwise (check `this.dismissed` for `Esc`).

#### new

Creates a `Dialog` with `title`, `message`, and optional `buttons`.

#### render

Renders the centered modal overlay (dimming backdrop if enabled, clearing modal rect,
drawing border, body, and button bar) into `buf`.

#### select_next_button

Moves button focus to the next button (wrapping around).

#### select_prev_button

Moves button focus to the previous button (wrapping around).

```js
// Horizontal or vertical divider rule with an optional aligned label.
+ class Divider is Widget {
    // Orientation (`Direction.horizontal` or `Direction.vertical`).
    + direction: Direction
    // Optional label drawn over a horizontal divider.
    + label: String
    // Horizontal alignment of `label`.
    + label_alignment: Alignment
    // Style applied to `label` (patched on top of `style`).
    + label_style: Style
    // Style applied to the divider line.
    + style: Style
    // Repeating rule character (defaults to `"─"` for horizontal, `"│"` for vertical when empty).
    + symbol: String

    // Creates a horizontal `Divider` with an optional `label`.
    + static fn horizontal(label: String ("")) Divider
    // Renders the divider rule into `buf`.
    + fn render(area: Rect, buf: Buffer) void
    // Creates a vertical `Divider`.
    + static fn vertical() Divider
}
```

### Divider

Horizontal or vertical divider rule with an optional aligned label.

#### direction

Orientation (`Direction.horizontal` or `Direction.vertical`).

#### label

Optional label drawn over a horizontal divider.

#### label_alignment

Horizontal alignment of `label`.

#### label_style

Style applied to `label` (patched on top of `style`).

#### style

Style applied to the divider line.

#### symbol

Repeating rule character (defaults to `"─"` for horizontal, `"│"` for vertical when empty).

#### horizontal

Creates a horizontal `Divider` with an optional `label`.

#### render

Renders the divider rule into `buf`.

#### vertical

Creates a vertical `Divider`.

```js
// A terminal input or lifecycle event.
+ union Event : FocusEvent | KeyEvent | MouseEvent | PasteEvent | ResizeEvent | TickEvent {
    // Returns the underlying `FocusEvent`, or `null` if this is another event kind.
    + fn as_focus() ?FocusEvent
    // Returns the underlying `KeyEvent`, or `null` if this is another event kind.
    + fn as_key() ?KeyEvent
    // Returns the underlying `MouseEvent`, or `null` if this is another event kind.
    + fn as_mouse() ?MouseEvent
    // Returns the underlying `PasteEvent`, or `null` if this is another event kind.
    + fn as_paste() ?PasteEvent
    // Returns the underlying `ResizeEvent`, or `null` if this is another event kind.
    + fn as_resize() ?ResizeEvent
    // Returns whether this event is a `TickEvent`.
    + get is_tick: bool
}
```

### Event

A terminal input or lifecycle event.

#### as_focus

Returns the underlying `FocusEvent`, or `null` if this is another event kind.

#### as_key

Returns the underlying `KeyEvent`, or `null` if this is another event kind.

#### as_mouse

Returns the underlying `MouseEvent`, or `null` if this is another event kind.

#### as_paste

Returns the underlying `PasteEvent`, or `null` if this is another event kind.

#### as_resize

Returns the underlying `ResizeEvent`, or `null` if this is another event kind.

#### is_tick

Returns whether this event is a `TickEvent`.

```js
// Incremental ANSI/VT100/xterm/kitty terminal input byte stream parser.
+ class EventParser {
    // Maximum unread bytes retained in the internal input buffer (default 256 KiB).
    + max_buffer_bytes: uint
    // Maximum parameter bytes accepted in a single CSI sequence (default 256).
    + max_csi_len: uint
    // Maximum payload bytes accepted in a single skipped OSC/DCS/APC sequence (default 4 KiB).
    + max_osc_len: uint
    // Maximum bytes retained in a single bracketed paste payload (default 1 MiB).
    + max_paste_bytes: uint

    // Appends raw input bytes to the parser buffer, respecting `max_buffer_bytes`.
    + fn feed(bytes: local &[u8]) void
    // Appends a string of raw input bytes to the parser buffer, respecting `max_buffer_bytes`.
    + fn feed_string(s: String) void
    // Flushes a standalone pending Escape byte (`0x1b`) as `Key.esc`.
    + fn flush_escape() ?(Event)
    // Returns whether unread bytes remain in the parser buffer.
    + fn has_pending() bool
    // Creates a new empty `EventParser` with safe default DoS limits.
    + static fn new() EventParser
    // Decodes and returns the next complete `Event`, or `null` if more bytes are needed.
    + fn next() ?(Event)
    // Parses a complete byte slice into all decoded events, flushing any trailing bare ESC.
    + static fn parse_all(bytes: local &[u8]) Array[Event]
    // Feeds `bytes` into this parser in bounded chunks and appends all complete decoded events into `out`. Preserves incomplete trailing sequences for subsequent calls.
    + fn parse_into(bytes: local &[u8], out: Array[Event]) void
    // Parses a complete string of terminal input bytes into all decoded events.
    + static fn parse_string(s: String) Array[Event]
    // Clears all buffered input and resets bracketed paste state.
    + fn reset() void
}
```

### EventParser

Incremental ANSI/VT100/xterm/kitty terminal input byte stream parser.

Feed raw bytes as they arrive from the terminal with `feed()`, then drain complete
events with `next()`, or use `parse_into()` to reuse both parser and output array.
Call `flush_escape()` after a short read timeout to emit a standalone Escape key press.

Includes configurable DoS limits (`max_buffer_bytes`, `max_csi_len`, `max_osc_len`,
`max_paste_bytes`) so malformed or unterminated escape sequences cannot exhaust memory
or cause quadratic rescanning.

#### max_buffer_bytes

Maximum unread bytes retained in the internal input buffer (default 256 KiB).

#### max_csi_len

Maximum parameter bytes accepted in a single CSI sequence (default 256).

#### max_osc_len

Maximum payload bytes accepted in a single skipped OSC/DCS/APC sequence (default 4 KiB).

#### max_paste_bytes

Maximum bytes retained in a single bracketed paste payload (default 1 MiB).

#### feed

Appends raw input bytes to the parser buffer, respecting `max_buffer_bytes`.

#### feed_string

Appends a string of raw input bytes to the parser buffer, respecting `max_buffer_bytes`.

#### flush_escape

Flushes a standalone pending Escape byte (`0x1b`) as `Key.esc`.

Call this when `next()` returns `null` after a short input timeout so a user pressing
Escape is not held indefinitely waiting for a CSI/SS3 continuation.

#### has_pending

Returns whether unread bytes remain in the parser buffer.

#### new

Creates a new empty `EventParser` with safe default DoS limits.

#### next

Decodes and returns the next complete `Event`, or `null` if more bytes are needed.

#### parse_all

Parses a complete byte slice into all decoded events, flushing any trailing bare ESC.

#### parse_into

Feeds `bytes` into this parser in bounded chunks and appends all complete decoded
events into `out`. Preserves incomplete trailing sequences for subsequent calls.

#### parse_string

Parses a complete string of terminal input bytes into all decoded events.

#### reset

Clears all buffered input and resets bracketed paste state.

```js
// Emitted when the terminal window gains (`ESC[I`) or loses (`ESC[O`) focus (DEC mode 1004).
+ class FocusEvent {
    // `true` when focus was gained, `false` when focus was lost.
    + focused: bool
}
```

### FocusEvent

Emitted when the terminal window gains (`ESC[I`) or loses (`ESC[O`) focus (DEC mode 1004).

#### focused

`true` when focus was gained, `false` when focus was lost.

```js
// Drawing surface passed to the callback of `Terminal.draw()`.
+ class Frame {
    // Full drawable area of the terminal (`Rect { x: 0, y: 0, width, height }`).
    + area: Rect
    // Back buffer for the current frame.
    + buffer: Buffer
    // Optional hardware cursor position to show after flushing this frame.
    + cursor: ?CursorPos

    // Clears any cursor position request so the cursor remains hidden.
    + fn hide_cursor() void
    // Renders `widget` into `area` on this frame's buffer.
    + fn render(widget: Widget, area: Rect) void
    // Requests that the terminal cursor be shown at `(x, y)` after this frame is drawn.
    + fn set_cursor(x: uint, y: uint) void
}
```

### Frame

Drawing surface passed to the callback of `Terminal.draw()`.

#### area

Full drawable area of the terminal (`Rect { x: 0, y: 0, width, height }`).

#### buffer

Back buffer for the current frame.

#### cursor

Optional hardware cursor position to show after flushing this frame.

#### hide_cursor

Clears any cursor position request so the cursor remains hidden.

#### render

Renders `widget` into `area` on this frame's buffer.

#### set_cursor

Requests that the terminal cursor be shown at `(x, y)` after this frame is drawn.

```js
// Progress bar / gauge widget with smooth Unicode 1/8th-cell block fill (`▏▎▍▌▋▊▉█`).
+ class Gauge is Widget {
    // Optional surrounding `Block`.
    + block: ?Block
    // Style for the filled bar.
    + gauge_style: Style
    // Custom centered label; when empty and `show_percent` is true, renders `"{pct}%"`.
    + label: String
    // Fill ratio in `[0.0, 1.0]` (`NaN` and out-of-range values are clamped safely).
    + ratio: f64
    // Whether to display the percentage label when `label` is empty.
    + show_percent: bool
    // Style for the unfilled track.
    + style: Style

    // Creates a `Gauge` initialized from a percentage (`0..100`).
    + static fn percent(p: uint) Gauge
    // Renders the progress bar and centered label into `buf`.
    + fn render(area: Rect, buf: Buffer) void
    // Updates `ratio` from a percentage (`0..100`).
    + fn set_percent(p: uint) void
}
```

### Gauge

Progress bar / gauge widget with smooth Unicode 1/8th-cell block fill (`▏▎▍▌▋▊▉█`).

#### block

Optional surrounding `Block`.

#### gauge_style

Style for the filled bar.

#### label

Custom centered label; when empty and `show_percent` is true, renders `"{pct}%"`.

#### ratio

Fill ratio in `[0.0, 1.0]` (`NaN` and out-of-range values are clamped safely).

#### show_percent

Whether to display the percentage label when `label` is empty.

#### style

Style for the unfilled track.

#### percent

Creates a `Gauge` initialized from a percentage (`0..100`).

#### render

Renders the progress bar and centered label into `buf`.

#### set_percent

Updates `ratio` from a percentage (`0..100`).

```js
// 2D grid layout that splits a `Rect` by row and column `Constraint`s with optional gaps and margins.
+ class Grid {
    // Empty columns between adjacent grid columns.
    + col_gap: uint
    // Column sizing constraints (left-to-right).
    + cols: Array[Constraint]
    // Outer margin inset before splitting.
    + margin: Margin
    // Empty rows between adjacent grid rows.
    + row_gap: uint
    // Row sizing constraints (top-to-bottom).
    + rows: Array[Constraint]

    // Creates a `Grid` from row and column constraints.
    + static fn new(rows: Array[Constraint], cols: Array[Constraint]) Grid
    // Splits `area` into a 2D array of cell `Rect`s indexed as `grid[row][col]`.
    + fn split(area: Rect) Array[Array[Rect]]
    // Splits `area` into caller-provided `out` (cleared first) as `out[row][col]`.
    + fn split_into(area: Rect, out: Array[Array[Rect]]) void
    // Sets horizontal gap between columns and returns `this`.
    + fn with_col_gap(gap: uint) Grid
    // Sets uniform row and column gaps and returns `this`.
    + fn with_gap(gap: uint) Grid
    // Sets outer margin and returns `this`.
    + fn with_margin(margin: Margin) Grid
    // Sets vertical gap between rows and returns `this`.
    + fn with_row_gap(gap: uint) Grid
}
```

### Grid

2D grid layout that splits a `Rect` by row and column `Constraint`s with optional gaps and margins.

#### col_gap

Empty columns between adjacent grid columns.

#### cols

Column sizing constraints (left-to-right).

#### margin

Outer margin inset before splitting.

#### row_gap

Empty rows between adjacent grid rows.

#### rows

Row sizing constraints (top-to-bottom).

#### new

Creates a `Grid` from row and column constraints.

#### split

Splits `area` into a 2D array of cell `Rect`s indexed as `grid[row][col]`.

#### split_into

Splits `area` into caller-provided `out` (cleared first) as `out[row][col]`.

#### with_col_gap

Sets horizontal gap between columns and returns `this`.

#### with_gap

Sets uniform row and column gaps and returns `this`.

#### with_margin

Sets outer margin and returns `this`.

#### with_row_gap

Sets vertical gap between rows and returns `this`.

```js
// A decoded keyboard input event.
+ class KeyEvent {
    // Unicode codepoint when `key == Key.char` (0 for non-character keys).
    + codepoint: u32
    // Logical key code.
    + key: Key
    // Active modifier keys.
    + modifiers: Modifiers
    // UTF-8 text when `key == Key.char` (`""` for non-character keys).
    + text: String

    // Creates a character key event from a UTF-8 string.
    + static fn char(text: String, modifiers: Modifiers (.{})) KeyEvent
    // Creates a non-character key event (arrows, enter, function keys, etc.).
    + static fn code(key: Key, modifiers: Modifiers (.{})) KeyEvent
    // Returns whether this is an Alt+character press matching `ch` without Ctrl.
    + fn is_alt(ch: u8) bool
    // Returns whether this is a plain character press matching `s` without Ctrl or Alt.
    + fn is_char(s: String) bool
    // Returns whether this is a Ctrl+character press matching `ch` (e.g. `'c'`).
    + fn is_ctrl(ch: u8) bool
    // Returns whether this event matches logical key `k` with no modifiers.
    + fn is_key(k: Key) bool
}
```

### KeyEvent

A decoded keyboard input event.

#### codepoint

Unicode codepoint when `key == Key.char` (0 for non-character keys).

#### key

Logical key code.

#### modifiers

Active modifier keys.

#### text

UTF-8 text when `key == Key.char` (`""` for non-character keys).

#### char

Creates a character key event from a UTF-8 string.

#### code

Creates a non-character key event (arrows, enter, function keys, etc.).

#### is_alt

Returns whether this is an Alt+character press matching `ch` without Ctrl.

#### is_char

Returns whether this is a plain character press matching `s` without Ctrl or Alt.

#### is_ctrl

Returns whether this is a Ctrl+character press matching `ch` (e.g. `'c'`).

#### is_key

Returns whether this event matches logical key `k` with no modifiers.

```js
// A single keybinding hint (`key` + `description`) for `KeyHints` and `StatusBar`.
+ struct KeyHint {
    // Short action description (e.g. `"Quit"`, `"Move"`, `"Save"`).
    + description: String
    // Key label (e.g. `"q"`, `"↑/↓"`, `"Ctrl+S"`).
    + key: String

    // Creates a `KeyHint` with `key` and `description`.
    + static fn new(key: String, description: String) KeyHint
}
```

### KeyHint

A single keybinding hint (`key` + `description`) for `KeyHints` and `StatusBar`.

#### description

Short action description (e.g. `"Quit"`, `"Move"`, `"Save"`).

#### key

Key label (e.g. `"q"`, `"↑/↓"`, `"Ctrl+S"`).

#### new

Creates a `KeyHint` with `key` and `description`.

```js
// Inline keybinding help bar rendering styled key/description pairs with graceful clipping.
+ class KeyHints is Widget {
    // Style applied to action descriptions.
    + desc_style: Style
    // Key hints to display left-to-right.
    + hints: Array[KeyHint]
    // Style applied to key labels.
    + key_style: Style
    // Separator string between adjacent hints.
    + separator: String
    // Base style for background and separators.
    + style: Style

    // Creates a `KeyHints` widget from `hints`.
    + static fn new(hints: Array[KeyHint] (.{})) KeyHints
    // Appends a key hint and returns `this`.
    + fn push(key: String, description: String) KeyHints
    // Renders the key hints on the first row of `area`.
    + fn render(area: Rect, buf: Buffer) void
}
```

### KeyHints

Inline keybinding help bar rendering styled key/description pairs with graceful clipping.

#### desc_style

Style applied to action descriptions.

#### hints

Key hints to display left-to-right.

#### key_style

Style applied to key labels.

#### separator

Separator string between adjacent hints.

#### style

Base style for background and separators.

#### new

Creates a `KeyHints` widget from `hints`.

#### push

Appends a key hint and returns `this`.

#### render

Renders the key hints on the first row of `area`.

```js
// Splits a `Rect` horizontally or vertically according to `Constraint`s, optional `gap`, and `margin`.
+ class Layout {
    // Sizing constraints for each resulting slot.
    + constraints: Array[Constraint]
    // Split axis (`horizontal` or `vertical`).
    + direction: Direction
    // Distribution of leftover space when constraints do not fill the area.
    + flex: Flex
    // Empty cells inserted between adjacent slots.
    + gap: uint
    // Outer margin inset before splitting.
    + margin: Margin

    // Creates a horizontal (left-to-right) layout with `constraints`.
    + static fn horizontal(constraints: Array[Constraint]) Layout
    // Computes child `Rect`s for every constraint within `area` and returns a newly allocated array.
    + fn split(area: Rect) Array[Rect]
    // Computes child `Rect`s for every constraint within `area` into caller-provided `out`.
    + fn split_into(area: Rect, out: Array[Rect]) void
    // Creates a vertical (top-to-bottom) layout with `constraints`.
    + static fn vertical(constraints: Array[Constraint]) Layout
    // Sets the `Flex` distribution mode for leftover space and returns `this`.
    + fn with_flex(flex: Flex) Layout
    // Sets the gap in cells between adjacent slots and returns `this`.
    + fn with_gap(gap: uint) Layout
    // Sets the outer margin and returns `this`.
    + fn with_margin(margin: Margin) Layout
    // Sets a uniform outer margin on all four sides and returns `this`.
    + fn with_margin_all(n: uint) Layout
}
```

### Layout

Splits a `Rect` horizontally or vertically according to `Constraint`s, optional `gap`,
and `margin`.

#### constraints

Sizing constraints for each resulting slot.

#### direction

Split axis (`horizontal` or `vertical`).

#### flex

Distribution of leftover space when constraints do not fill the area.

#### gap

Empty cells inserted between adjacent slots.

#### margin

Outer margin inset before splitting.

#### horizontal

Creates a horizontal (left-to-right) layout with `constraints`.

#### split

Computes child `Rect`s for every constraint within `area` and returns a newly allocated array.

#### split_into

Computes child `Rect`s for every constraint within `area` into caller-provided `out`.

Clears `out` first and reuses internal scratch storage so steady-state per-frame
layout calls perform zero heap allocations. All arithmetic is overflow-safe.

#### vertical

Creates a vertical (top-to-bottom) layout with `constraints`.

#### with_flex

Sets the `Flex` distribution mode for leftover space and returns `this`.

#### with_gap

Sets the gap in cells between adjacent slots and returns `this`.

#### with_margin

Sets the outer margin and returns `this`.

#### with_margin_all

Sets a uniform outer margin on all four sides and returns `this`.

```js
// A single horizontal line composed of one or more styled `Span`s with optional alignment and base style.
+ class Line {
    // Optional per-line alignment override (used by `Paragraph` when set).
    + alignment: ?Alignment
    // Ordered spans that make up this line.
    + spans: Array[Span]
    // Base style patched beneath every span in this line.
    + style: Style

    // Creates a `Line` from an array of `spans`.
    + static fn new(spans: Array[Span] (.{})) Line
    // Appends a `Span` with `text` and optional `style` and returns `this`.
    + fn push(text: String, style: Style (.{})) Line
    // Appends `span` to this line and returns `this`.
    + fn push_span(span: Span) Line
    // Creates a single-span unstyled `Line` from `text`.
    + static fn raw(text: String) Line
    // Creates a single-span styled `Line` from `text` and `style`.
    + static fn styled(text: String, style: Style) Line
    // Returns the concatenated plain text of all spans in this line.
    + fn to_plain_string() String
    // Returns the total terminal display width in columns of all spans in this line.
    + fn width() uint
    // Sets the line's horizontal alignment override and returns `this`.
    + fn with_alignment(alignment: Alignment) Line
    // Sets the line's base style and returns `this`.
    + fn with_style(style: Style) Line
}
```

### Line

A single horizontal line composed of one or more styled `Span`s with optional alignment
and base style.

#### alignment

Optional per-line alignment override (used by `Paragraph` when set).

#### spans

Ordered spans that make up this line.

#### style

Base style patched beneath every span in this line.

#### new

Creates a `Line` from an array of `spans`.

#### push

Appends a `Span` with `text` and optional `style` and returns `this`.

#### push_span

Appends `span` to this line and returns `this`.

#### raw

Creates a single-span unstyled `Line` from `text`.

#### styled

Creates a single-span styled `Line` from `text` and `style`.

#### to_plain_string

Returns the concatenated plain text of all spans in this line.

#### width

Returns the total terminal display width in columns of all spans in this line.

#### with_alignment

Sets the line's horizontal alignment override and returns `this`.

#### with_style

Sets the line's base style and returns `this`.

```js
// Compact single-line thin progress bar widget (`━━━╸───`) with optional left label.
+ class LineGauge is Widget {
    // Optional surrounding `Block`.
    + block: ?Block
    // Style for the filled portion.
    + filled_style: Style
    // Symbol for the filled portion (`"━"` by default).
    + filled_symbol: String
    // Optional label rendered before the gauge line (when empty and `show_percent` is true, renders `"{pct}%"`).
    + label: String
    // Fill ratio in `[0.0, 1.0]` (`NaN` and out-of-range values are clamped safely).
    + ratio: f64
    // Whether to display percentage label when `label` is empty.
    + show_percent: bool
    // Base style for the widget area and label.
    + style: Style
    // Style for the unfilled track.
    + unfilled_style: Style
    // Symbol for the unfilled track (`"─"` by default).
    + unfilled_symbol: String

    // Creates a `LineGauge` initialized from a percentage (`0..100`).
    + static fn percent(p: uint) LineGauge
    // Renders the single-line gauge into `buf`.
    + fn render(area: Rect, buf: Buffer) void
    // Updates `ratio` from a percentage (`0..100`).
    + fn set_percent(p: uint) void
}
```

### LineGauge

Compact single-line thin progress bar widget (`━━━╸───`) with optional left label.

#### block

Optional surrounding `Block`.

#### filled_style

Style for the filled portion.

#### filled_symbol

Symbol for the filled portion (`"━"` by default).

#### label

Optional label rendered before the gauge line (when empty and `show_percent` is true, renders `"{pct}%"`).

#### ratio

Fill ratio in `[0.0, 1.0]` (`NaN` and out-of-range values are clamped safely).

#### show_percent

Whether to display percentage label when `label` is empty.

#### style

Base style for the widget area and label.

#### unfilled_style

Style for the unfilled track.

#### unfilled_symbol

Symbol for the unfilled track (`"─"` by default).

#### percent

Creates a `LineGauge` initialized from a percentage (`0..100`).

#### render

Renders the single-line gauge into `buf`.

#### set_percent

Updates `ratio` from a percentage (`0..100`).

```js
// Selectable scrollable list widget with plain or rich-text items, highlight styling, and automatic viewport tracking.
+ class List is Widget {
    // Optional surrounding `Block`.
    + block: ?Block
    // Style applied to the selected item.
    + highlight_style: Style
    // Prefix rendered before the selected item (unselected items are indented by its width).
    + highlight_symbol: String
    // Plain-text display items (ignored when `rich_items` is non-empty).
    + items: Array[String]
    // First visible item index (automatically updated during `render()` to keep `selected` visible).
    + offset: uint
    // Optional rich-text `Line` items (takes precedence over `items` when non-empty).
    + rich_items: Array[Line]
    // Currently selected item index, or `null` for no selection.
    + selected: ?uint
    // Style applied to unselected items.
    + style: Style

    // Creates a `List` containing rich-text styled `Line` items.
    + static fn from_lines(items: Array[Line]) List
    // Creates a `List` containing plain-text `items`.
    + static fn new(items: Array[String]) List
    // Renders the visible slice of the list into `buf`.
    + fn render(area: Rect, buf: Buffer) void
    // Sets the selected item index (clamped to valid bounds when non-null).
    + fn select(index: ?uint) void
    // Selects the first item.
    + fn select_first() void
    // Selects the last item.
    + fn select_last() void
    // Moves selection down by one item (clamped to the last item).
    + fn select_next() void
    // Moves selection up by one item (clamped to 0).
    + fn select_prev() void
}
```

### List

Selectable scrollable list widget with plain or rich-text items, highlight styling,
and automatic viewport tracking.

#### block

Optional surrounding `Block`.

#### highlight_style

Style applied to the selected item.

#### highlight_symbol

Prefix rendered before the selected item (unselected items are indented by its width).

#### items

Plain-text display items (ignored when `rich_items` is non-empty).

#### offset

First visible item index (automatically updated during `render()` to keep `selected` visible).

#### rich_items

Optional rich-text `Line` items (takes precedence over `items` when non-empty).

#### selected

Currently selected item index, or `null` for no selection.

#### style

Style applied to unselected items.

#### from_lines

Creates a `List` containing rich-text styled `Line` items.

#### new

Creates a `List` containing plain-text `items`.

#### render

Renders the visible slice of the list into `buf`.

#### select

Sets the selected item index (clamped to valid bounds when non-null).

#### select_first

Selects the first item.

#### select_last

Selects the last item.

#### select_next

Moves selection down by one item (clamped to the last item).

#### select_prev

Moves selection up by one item (clamped to 0).

```js
// Outer inset around a `Layout` or widget area.
+ struct Margin {
    // Bottom margin in rows.
    + bottom: uint
    // Left margin in columns.
    + left: uint
    // Right margin in columns.
    + right: uint
    // Top margin in rows.
    + top: uint

    // Uniform margin on all four sides.
    + static fn all(n: uint) Margin
    // Explicit margin for each side.
    + static fn new(top: uint, right: uint, bottom: uint, left: uint) Margin
    // Symmetric horizontal and vertical margins.
    + static fn xy(horizontal: uint, vertical: uint) Margin
}
```

### Margin

Outer inset around a `Layout` or widget area.

#### bottom

Bottom margin in rows.

#### left

Left margin in columns.

#### right

Right margin in columns.

#### top

Top margin in rows.

#### all

Uniform margin on all four sides.

#### new

Explicit margin for each side.

#### xy

Symmetric horizontal and vertical margins.

```js
// Modifier keys held during a keyboard or mouse event.
+ struct Modifiers {
    // Alt / Meta modifier.
    + alt: bool
    // Control modifier.
    + ctrl: bool
    // Shift modifier.
    + shift: bool
    // Super / Command / Windows modifier.
    + super_key: bool

    // Returns whether two modifier sets are equal.
    + fn equals(other: Modifiers) bool
    // Returns whether no modifier keys are held.
    + fn is_empty() bool
    // Returns empty modifiers (all false).
    + static fn none() Modifiers
}
```

### Modifiers

Modifier keys held during a keyboard or mouse event.

#### alt

Alt / Meta modifier.

#### ctrl

Control modifier.

#### shift

Shift modifier.

#### super_key

Super / Command / Windows modifier.

#### equals

Returns whether two modifier sets are equal.

#### is_empty

Returns whether no modifier keys are held.

#### none

Returns empty modifiers (all false).

```js
// A decoded terminal mouse event (SGR 1006 mode).
+ class MouseEvent {
    // Button involved.
    + button: MouseButton
    // Action kind.
    + kind: MouseKind
    // Modifier keys held during the event.
    + modifiers: Modifiers
    // 0-based terminal column.
    + x: uint
    // 0-based terminal row.
    + y: uint
}
```

### MouseEvent

A decoded terminal mouse event (SGR 1006 mode).

#### button

Button involved.

#### kind

Action kind.

#### modifiers

Modifier keys held during the event.

#### x

0-based terminal column.

#### y

0-based terminal row.

```js
// Inner padding inside a `Block`.
+ struct Padding {
    // Bottom padding in rows.
    + bottom: uint
    // Left padding in columns.
    + left: uint
    // Right padding in columns.
    + right: uint
    // Top padding in rows.
    + top: uint

    // Uniform padding on all four sides.
    + static fn all(n: uint) Padding
    // Symmetric horizontal and vertical padding.
    + static fn xy(horizontal: uint, vertical: uint) Padding
}
```

### Padding

Inner padding inside a `Block`.

#### bottom

Bottom padding in rows.

#### left

Left padding in columns.

#### right

Right padding in columns.

#### top

Top padding in rows.

#### all

Uniform padding on all four sides.

#### xy

Symmetric horizontal and vertical padding.

```js
// Multi-line text widget supporting plain text or rich-text `Line`s, word wrapping (preserving indentation and expanding tabs), alignment, vertical and horizontal scrolling, and an optional `Block`.
+ class Paragraph is Widget {
    // Horizontal alignment of each visual line.
    + alignment: Alignment
    // Optional surrounding `Block`.
    + block: ?Block
    // Optional rich-text styled `Line`s (takes precedence over `text` when non-empty).
    + lines: Array[Line]
    // Number of visual lines to skip from the top.
    + scroll: uint
    // Number of display columns to skip from the left (horizontal scroll).
    + scroll_x: uint
    // Style applied to the text (or base style beneath `lines`).
    + style: Style
    // Number of spaces used to expand tab (`\t`) characters (default `4`).
    + tab_width: uint
    // Plain text content (may contain `\n` line breaks). Ignored when `lines` is non-empty.
    + text: String
    // Whether lines wrap at word boundaries to fit the available width.
    + wrap: bool

    // Creates a `Paragraph` from rich-text styled `Line`s.
    + static fn from_lines(lines: Array[Line]) Paragraph
    // Creates a `Paragraph` with the given plain `text`.
    + static fn new(text: String) Paragraph
    // Renders the paragraph into `buf` within `area`.
    + fn render(area: Rect, buf: Buffer) void
    // Computes all wrapped visual lines for `max_width` columns.
    + fn wrapped_lines(max_width: uint) Array[String]
}
```

### Paragraph

Multi-line text widget supporting plain text or rich-text `Line`s, word wrapping
(preserving indentation and expanding tabs), alignment, vertical and horizontal scrolling,
and an optional `Block`.

#### alignment

Horizontal alignment of each visual line.

#### block

Optional surrounding `Block`.

#### lines

Optional rich-text styled `Line`s (takes precedence over `text` when non-empty).

#### scroll

Number of visual lines to skip from the top.

#### scroll_x

Number of display columns to skip from the left (horizontal scroll).

#### style

Style applied to the text (or base style beneath `lines`).

#### tab_width

Number of spaces used to expand tab (`\t`) characters (default `4`).

#### text

Plain text content (may contain `\n` line breaks). Ignored when `lines` is non-empty.

#### wrap

Whether lines wrap at word boundaries to fit the available width.

#### from_lines

Creates a `Paragraph` from rich-text styled `Line`s.

#### new

Creates a `Paragraph` with the given plain `text`.

#### render

Renders the paragraph into `buf` within `area`.

#### wrapped_lines

Computes all wrapped visual lines for `max_width` columns.

```js
// Emitted when text is pasted inside bracketed paste markers (`ESC[200~ ... ESC[201~`).
+ class PasteEvent {
    // Pasted UTF-8 text.
    + text: String
}
```

### PasteEvent

Emitted when text is pasted inside bracketed paste markers (`ESC[200~ ... ESC[201~`).

#### text

Pasted UTF-8 text.

```js
// 2D floating-point coordinate used by `Canvas`, `Dataset`, and `Chart`.
+ struct Point {
    // Horizontal world coordinate.
    + x: f64
    // Vertical world coordinate.
    + y: f64

    // Creates a `Point` at `(x, y)`.
    + static fn new(x: f64, y: f64) Point
}
```

### Point

2D floating-point coordinate used by `Canvas`, `Dataset`, and `Chart`.

#### x

Horizontal world coordinate.

#### y

Vertical world coordinate.

#### new

Creates a `Point` at `(x, y)`.

```js
// A rectangular region of terminal cells.
+ struct Rect {
    // Height in rows.
    + height: uint
    // Width in columns.
    + width: uint
    // Leftmost column (0-based).
    + x: uint
    // Topmost row (0-based).
    + y: uint

    // Returns the total number of cells (`width * height`, saturating on overflow).
    + fn area() uint
    // Returns the exclusive bottom edge (`y + height`, saturating on overflow).
    + fn bottom() uint
    // Returns a `Rect` of size `width` x `height` centered inside `this`, clamped to `this`.
    + fn centered(width: uint, height: uint) Rect
    // Returns a `Rect` sized to `percent_x`% by `percent_y`% (`0..100`) centered inside `this`.
    + fn centered_percent(percent_x: uint, percent_y: uint) Rect
    // Clamps `this` so it stays completely inside `bounds`.
    + fn clamp(bounds: Rect) Rect
    // Returns whether the cell `(x, y)` lies inside this rectangle.
    + fn contains(x: uint, y: uint) bool
    // Returns whether two rectangles have equal position and dimensions.
    + fn equals(other: Rect) bool
    // Returns a rectangle inset by `horizontal` columns on the left and right and `vertical` rows on the top and bottom, clamped to zero size.
    + fn inner(horizontal: uint, vertical: uint) Rect
    // Returns a rectangle inset by individual `top`, `right`, `bottom`, and `left` margins.
    + fn inner_margins(top: uint, right: uint, bottom: uint, left: uint) Rect
    // Returns the overlapping region between `this` and `other`, or an empty `Rect`.
    + fn intersection(other: Rect) Rect
    // Returns whether the rectangle has zero area.
    + fn is_empty() bool
    // Creates a `Rect` at `(x, y)` with the given `width` and `height`.
    + static fn new(x: uint, y: uint, width: uint, height: uint) Rect
    // Shifts this `Rect` by signed `(dx, dy)` saturating at `0` and `uint.$max`.
    + fn offset(dx: int, dy: int) Rect
    // Returns the exclusive right edge (`x + width`, saturating on overflow).
    + fn right() uint
    // Splits `this` horizontally into `(left, right)` with `left` having `left_width` columns (clamped).
    + fn split_horizontal(left_width: uint) (Rect, Rect)
    // Splits `this` vertically into `(top, bottom)` with `top` having `top_height` rows (clamped).
    + fn split_vertical(top_height: uint) (Rect, Rect)
    // Returns the smallest `Rect` containing both `this` and `other`.
    + fn union(other: Rect) Rect
}
```

### Rect

A rectangular region of terminal cells.

#### height

Height in rows.

#### width

Width in columns.

#### x

Leftmost column (0-based).

#### y

Topmost row (0-based).

#### area

Returns the total number of cells (`width * height`, saturating on overflow).

#### bottom

Returns the exclusive bottom edge (`y + height`, saturating on overflow).

#### centered

Returns a `Rect` of size `width` x `height` centered inside `this`, clamped to `this`.

Useful for positioning floating dialogs, modals, and popups.

#### centered_percent

Returns a `Rect` sized to `percent_x`% by `percent_y`% (`0..100`) centered inside `this`.

#### clamp

Clamps `this` so it stays completely inside `bounds`.

#### contains

Returns whether the cell `(x, y)` lies inside this rectangle.

#### equals

Returns whether two rectangles have equal position and dimensions.

#### inner

Returns a rectangle inset by `horizontal` columns on the left and right and
`vertical` rows on the top and bottom, clamped to zero size.

#### inner_margins

Returns a rectangle inset by individual `top`, `right`, `bottom`, and `left` margins.

#### intersection

Returns the overlapping region between `this` and `other`, or an empty `Rect`.

#### is_empty

Returns whether the rectangle has zero area.

#### new

Creates a `Rect` at `(x, y)` with the given `width` and `height`.

#### offset

Shifts this `Rect` by signed `(dx, dy)` saturating at `0` and `uint.$max`.

#### right

Returns the exclusive right edge (`x + width`, saturating on overflow).

#### split_horizontal

Splits `this` horizontally into `(left, right)` with `left` having `left_width` columns (clamped).

#### split_vertical

Splits `this` vertically into `(top, bottom)` with `top` having `top_height` rows (clamped).

#### union

Returns the smallest `Rect` containing both `this` and `other`.

```js
// Emitted when the terminal dimensions change.
+ class ResizeEvent {
    // New height in rows.
    + height: uint
    // New width in columns.
    + width: uint
}
```

### ResizeEvent

Emitted when the terminal dimensions change.

#### height

New height in rows.

#### width

New width in columns.

```js
// Vertical or horizontal scrollbar track + proportional thumb for scrollable widgets (`Paragraph`, `List`, `Table`).
+ class Scrollbar is Widget {
    // Optional start arrow glyph (e.g. `"▲"` or `"◀"`).
    + begin_symbol: String
    // Total number of logical items/lines in the scrollable content.
    + content_length: uint
    // Optional end arrow glyph (e.g. `"▼"` or `"▶"`).
    + end_symbol: String
    // Orientation (`Direction.vertical` or `Direction.horizontal`).
    + orientation: Direction
    // Current scroll offset (0-based index of the first visible item/line).
    + position: uint
    // Style for the thumb indicator.
    + thumb_style: Style
    // Thumb foreground glyph (defaults to `"█"`).
    + thumb_symbol: String
    // Style for the track and optional arrow caps.
    + track_style: Style
    // Track background glyph (defaults to `"│"` for vertical or `"─"` for horizontal when empty).
    + track_symbol: String
    // Visible viewport size in items/lines (`0` defaults to the rendered track length).
    + viewport_length: uint

    // Creates a horizontal `Scrollbar` for `content_length` columns scrolled to `position`.
    + static fn horizontal(content_length: uint, position: uint (0)) Scrollbar
    // Renders the scrollbar track and proportional thumb into `buf`.
    + fn render(area: Rect, buf: Buffer) void
    // Creates a vertical `Scrollbar` for `content_length` items scrolled to `position`.
    + static fn vertical(content_length: uint, position: uint (0)) Scrollbar
}
```

### Scrollbar

Vertical or horizontal scrollbar track + proportional thumb for scrollable widgets
(`Paragraph`, `List`, `Table`).

#### begin_symbol

Optional start arrow glyph (e.g. `"▲"` or `"◀"`).

#### content_length

Total number of logical items/lines in the scrollable content.

#### end_symbol

Optional end arrow glyph (e.g. `"▼"` or `"▶"`).

#### orientation

Orientation (`Direction.vertical` or `Direction.horizontal`).

#### position

Current scroll offset (0-based index of the first visible item/line).

#### thumb_style

Style for the thumb indicator.

#### thumb_symbol

Thumb foreground glyph (defaults to `"█"`).

#### track_style

Style for the track and optional arrow caps.

#### track_symbol

Track background glyph (defaults to `"│"` for vertical or `"─"` for horizontal when empty).

#### viewport_length

Visible viewport size in items/lines (`0` defaults to the rendered track length).

#### horizontal

Creates a horizontal `Scrollbar` for `content_length` columns scrolled to `position`.

#### render

Renders the scrollbar track and proportional thumb into `buf`.

#### vertical

Creates a vertical `Scrollbar` for `content_length` items scrolled to `position`.

```js
// A styled text segment used to compose multi-style `Line`s.
+ struct Span {
    // Visual style applied to this span.
    + style: Style
    // UTF-8 text content of this span.
    + text: String

    // Returns whether two spans have equal text and style.
    + fn equals(other: Span) bool
    // Creates an unstyled `Span` from `text`.
    + static fn raw(text: String) Span
    // Creates a styled `Span` with `text` and `style`.
    + static fn styled(text: String, style: Style) Span
    // Returns the terminal display width in columns of this span's text.
    + fn width() uint
    // Returns a copy of this span with `style` applied.
    + fn with_style(style: Style) Span
}
```

### Span

A styled text segment used to compose multi-style `Line`s.

#### style

Visual style applied to this span.

#### text

UTF-8 text content of this span.

#### equals

Returns whether two spans have equal text and style.

#### raw

Creates an unstyled `Span` from `text`.

#### styled

Creates a styled `Span` with `text` and `style`.

#### width

Returns the terminal display width in columns of this span's text.

#### with_style

Returns a copy of this span with `style` applied.

```js
// Compact inline bar sparkline using Unicode 1/8th vertical blocks (`▁▂▃▄▅▆▇█`).
+ class Sparkline is Widget {
    // Optional surrounding `Block`.
    + block: ?Block
    // Non-negative data samples rendered left-to-right (one column per sample).
    + data: Array[uint]
    // Explicit maximum scale (`0` auto-scales to the largest value in `data`).
    + max_value: uint
    // Style for the sparkline bars.
    + style: Style

    // Creates a `Sparkline` from `data`.
    + static fn new(data: Array[uint]) Sparkline
    // Renders the sparkline into `buf` (supports both single-row and multi-row heights).
    + fn render(area: Rect, buf: Buffer) void
}
```

### Sparkline

Compact inline bar sparkline using Unicode 1/8th vertical blocks (`▁▂▃▄▅▆▇█`).

#### block

Optional surrounding `Block`.

#### data

Non-negative data samples rendered left-to-right (one column per sample).

#### max_value

Explicit maximum scale (`0` auto-scales to the largest value in `data`).

#### style

Style for the sparkline bars.

#### new

Creates a `Sparkline` from `data`.

#### render

Renders the sparkline into `buf` (supports both single-row and multi-row heights).

```js
// Animated activity spinner widget designed to advance on `TickEvent`.
+ class Spinner is Widget {
    // Current animation frame index.
    + frame_index: uint
    // Animation frames cycled on each `tick()` call.
    + frames: Array[String]
    // Optional status label displayed after the spinner glyph.
    + label: String
    // Style applied to `label`.
    + label_style: Style
    // Style applied to the spinner glyph.
    + style: Style

    // Creates a smooth arc spinner (`◜◠◝◞◡◟`) with an optional `label`.
    + static fn arc(label: String ("")) Spinner
    // Creates a bouncing dot-bar spinner (`[=   ]`, `[ =  ]`, ...) with an optional `label`.
    + static fn bounce(label: String ("")) Spinner
    // Creates a pulsing circle throbber (`◐◓◑◒`) with an optional `label`.
    + static fn circle(label: String ("")) Spinner
    // Returns the currently active frame symbol.
    + fn current_frame() String
    // Creates a Braille-dots spinner (`⠋⠙⠹⠸⠼⠴⠦⠧⠇⠏`) with an optional `label`.
    + static fn dots(label: String ("")) Spinner
    // Creates an ASCII line spinner (`-`, `\`, `|`, `/`) with an optional `label`.
    + static fn line(label: String ("")) Spinner
    // Creates a custom spinner with explicit `frames` and optional `label`.
    + static fn new(frames: Array[String], label: String ("")) Spinner
    // Renders the spinner glyph and optional label into `buf`.
    + fn render(area: Rect, buf: Buffer) void
    // Advances the animation by one frame.
    + fn tick() void
}
```

### Spinner

Animated activity spinner widget designed to advance on `TickEvent`.

#### frame_index

Current animation frame index.

#### frames

Animation frames cycled on each `tick()` call.

#### label

Optional status label displayed after the spinner glyph.

#### label_style

Style applied to `label`.

#### style

Style applied to the spinner glyph.

#### arc

Creates a smooth arc spinner (`◜◠◝◞◡◟`) with an optional `label`.

#### bounce

Creates a bouncing dot-bar spinner (`[=   ]`, `[ =  ]`, ...) with an optional `label`.

#### circle

Creates a pulsing circle throbber (`◐◓◑◒`) with an optional `label`.

#### current_frame

Returns the currently active frame symbol.

#### dots

Creates a Braille-dots spinner (`⠋⠙⠹⠸⠼⠴⠦⠧⠇⠏`) with an optional `label`.

#### line

Creates an ASCII line spinner (`-`, `\`, `|`, `/`) with an optional `label`.

#### new

Creates a custom spinner with explicit `frames` and optional `label`.

#### render

Renders the spinner glyph and optional label into `buf`.

#### tick

Advances the animation by one frame.

```js
// Full-width status bar with left, center, and right slots (plain text, rich `Line`, or `KeyHint`s).
+ class StatusBar is Widget {
    // Center-aligned plain text (ignored when `center_line` is set).
    + center: String
    // Optional rich-text `Line` for the center slot.
    + center_line: ?Line
    // Description style when rendering `hints`.
    + desc_style: Style
    // Optional keybinding hints rendered in the left slot when non-empty.
    + hints: Array[KeyHint]
    // Key style when rendering `hints`.
    + key_style: Style
    // Left-aligned plain text (ignored when `left_line` or `hints` is set).
    + left: String
    // Optional rich-text `Line` for the left slot.
    + left_line: ?Line
    // Right-aligned plain text (ignored when `right_line` is set).
    + right: String
    // Optional rich-text `Line` for the right slot.
    + right_line: ?Line
    // Separator between `hints`.
    + separator: String
    // Base style for the entire status bar row.
    + style: Style

    // Creates a `StatusBar` with `left` and optional `right` text.
    + static fn new(left: String (""), right: String ("")) StatusBar
    // Renders the status bar on the first row of `area`.
    + fn render(area: Rect, buf: Buffer) void
}
```

### StatusBar

Full-width status bar with left, center, and right slots (plain text, rich `Line`, or `KeyHint`s).

#### center

Center-aligned plain text (ignored when `center_line` is set).

#### center_line

Optional rich-text `Line` for the center slot.

#### desc_style

Description style when rendering `hints`.

#### hints

Optional keybinding hints rendered in the left slot when non-empty.

#### key_style

Key style when rendering `hints`.

#### left

Left-aligned plain text (ignored when `left_line` or `hints` is set).

#### left_line

Optional rich-text `Line` for the left slot.

#### right

Right-aligned plain text (ignored when `right_line` is set).

#### right_line

Optional rich-text `Line` for the right slot.

#### separator

Separator between `hints`.

#### style

Base style for the entire status bar row.

#### new

Creates a `StatusBar` with `left` and optional `right` text.

#### render

Renders the status bar on the first row of `area`.

```js
// Visual attributes for a terminal cell: foreground, background, and text modifiers.
+ struct Style {
    // Background color.
    + bg: Color
    // Slow blinking text.
    + blink: bool
    // Bold / increased intensity.
    + bold: bool
    // Dim / decreased intensity.
    + dim: bool
    // Foreground color.
    + fg: Color
    // Hidden / invisible text.
    + hidden: bool
    // Italic text.
    + italic: bool
    // Swapped foreground and background colors.
    + reverse: bool
    // Struck-through text.
    + strikethrough: bool
    // Underlined text.
    + underline: bool

    // Returns an independent copy of this style.
    + fn clone() Style
    // Returns an unstyled default `Style`.
    + static fn default() Style
    // Returns a copy of this style with colors downgraded to `profile`.
    + fn downgrade(profile: ColorProfile) Style
    // Returns whether two styles have identical colors and modifiers.
    + fn equals(other: Style) bool
    // Returns whether every attribute is at its default value.
    + fn is_default() bool
    // Overlays non-default attributes of `other` onto `this` and returns the result.
    + fn patch(other: Style) Style
    // Returns the full ANSI SGR reset-and-apply sequence for this style as a `String`.
    + fn to_sgr() String
    // Returns a copy with `bg` set to `color`.
    + fn with_bg(color: Color) Style
    // Returns a copy with `blink` set.
    + fn with_blink(on: bool (true)) Style
    // Returns a copy with `bold` set.
    + fn with_bold(on: bool (true)) Style
    // Returns a copy with `dim` set.
    + fn with_dim(on: bool (true)) Style
    // Returns a copy with `fg` set to `color`.
    + fn with_fg(color: Color) Style
    // Returns a copy with `hidden` set.
    + fn with_hidden(on: bool (true)) Style
    // Returns a copy with `italic` set.
    + fn with_italic(on: bool (true)) Style
    // Returns a copy with `reverse` set.
    + fn with_reverse(on: bool (true)) Style
    // Returns a copy with `strikethrough` set.
    + fn with_strikethrough(on: bool (true)) Style
    // Returns a copy with `underline` set.
    + fn with_underline(on: bool (true)) Style
    // Writes a full ANSI SGR reset-and-apply sequence for this style into `out`.
    + fn write_sgr(out: ByteBuffer) void
    // Writes the minimal ANSI SGR sequence transitioning from `prev` to `this`.
    + fn write_sgr_diff(prev: Style, out: ByteBuffer) void
    // Writes the minimal ANSI SGR transition from `prev` to `this`, downgrading colors to `profile`.
    + fn write_sgr_diff_for(prev: Style, out: ByteBuffer, profile: ColorProfile) void
    // Formats the minimal ANSI SGR transition downgraded to `profile` into `out` without allocation.
    + fn write_sgr_diff_for_in(prev: Style, out: local mut &[u8], profile: ColorProfile) uint
    // Formats the minimal ANSI SGR sequence transitioning from `prev` to `this` into `out` without heap allocation. Returns `0` when `this == prev`.
    + fn write_sgr_diff_in(prev: Style, out: local mut &[u8]) uint
    // Streams the minimal ANSI SGR transition from `prev` to `this` into an `io.Writer` without heap allocation.
    + fn write_sgr_diff_into(prev: Style, out: Writer) void !io:IoError
    // Writes a full ANSI SGR sequence for this style downgraded to `profile` into `out`.
    + fn write_sgr_for(out: ByteBuffer, profile: ColorProfile) void
    // Formats a full ANSI SGR sequence downgraded to `profile` into `out` without heap allocation.
    + fn write_sgr_for_in(out: local mut &[u8], profile: ColorProfile) uint
    // Formats a full ANSI SGR reset-and-apply sequence into caller-provided `out` slice without heap allocation. Returns the number of bytes written (truncated if `out` is too small).
    + fn write_sgr_in(out: local mut &[u8]) uint
    // Streams a full ANSI SGR reset-and-apply sequence for this style into an `io.Writer` without heap allocation.
    + fn write_sgr_into(out: Writer) void !io:IoError
}
```

### Style

Visual attributes for a terminal cell: foreground, background, and text modifiers.

#### bg

Background color.

#### blink

Slow blinking text.

#### bold

Bold / increased intensity.

#### dim

Dim / decreased intensity.

#### fg

Foreground color.

#### hidden

Hidden / invisible text.

#### italic

Italic text.

#### reverse

Swapped foreground and background colors.

#### strikethrough

Struck-through text.

#### underline

Underlined text.

#### clone

Returns an independent copy of this style.

#### default

Returns an unstyled default `Style`.

#### downgrade

Returns a copy of this style with colors downgraded to `profile`.

#### equals

Returns whether two styles have identical colors and modifiers.

#### is_default

Returns whether every attribute is at its default value.

#### patch

Overlays non-default attributes of `other` onto `this` and returns the result.

#### to_sgr

Returns the full ANSI SGR reset-and-apply sequence for this style as a `String`.

#### with_bg

Returns a copy with `bg` set to `color`.

#### with_blink

Returns a copy with `blink` set.

#### with_bold

Returns a copy with `bold` set.

#### with_dim

Returns a copy with `dim` set.

#### with_fg

Returns a copy with `fg` set to `color`.

#### with_hidden

Returns a copy with `hidden` set.

#### with_italic

Returns a copy with `italic` set.

#### with_reverse

Returns a copy with `reverse` set.

#### with_strikethrough

Returns a copy with `strikethrough` set.

#### with_underline

Returns a copy with `underline` set.

#### write_sgr

Writes a full ANSI SGR reset-and-apply sequence for this style into `out`.

#### write_sgr_diff

Writes the minimal ANSI SGR sequence transitioning from `prev` to `this`.

Writes nothing when `this == prev`.

#### write_sgr_diff_for

Writes the minimal ANSI SGR transition from `prev` to `this`, downgrading colors to `profile`.

#### write_sgr_diff_for_in

Formats the minimal ANSI SGR transition downgraded to `profile` into `out` without allocation.

#### write_sgr_diff_in

Formats the minimal ANSI SGR sequence transitioning from `prev` to `this` into `out`
without heap allocation. Returns `0` when `this == prev`.

#### write_sgr_diff_into

Streams the minimal ANSI SGR transition from `prev` to `this` into an `io.Writer`
without heap allocation.

#### write_sgr_for

Writes a full ANSI SGR sequence for this style downgraded to `profile` into `out`.

#### write_sgr_for_in

Formats a full ANSI SGR sequence downgraded to `profile` into `out` without heap allocation.

#### write_sgr_in

Formats a full ANSI SGR reset-and-apply sequence into caller-provided `out` slice
without heap allocation. Returns the number of bytes written (truncated if `out` is too small).

#### write_sgr_into

Streams a full ANSI SGR reset-and-apply sequence for this style into an `io.Writer`
without heap allocation.

```js
// Tabular data widget with column headers, `Constraint` column widths, per-column alignment, row selection, and automatic vertical scrolling.
+ class Table is Widget {
    // Optional alternating style applied to odd-indexed unselected rows (zebra striping).
    + alt_row_style: ?Style
    // Optional surrounding `Block`.
    + block: ?Block
    // Optional per-column horizontal alignment (defaults to `Alignment.left` for unspecified columns).
    + column_alignments: Array[Alignment]
    // Columns of spacing between adjacent table columns.
    + column_spacing: uint
    // Optional column footer labels rendered sticky at the bottom of the table.
    + footer: Array[String]
    // Style for the optional footer row.
    + footer_style: Style
    // Style for the header row.
    + header_style: Style
    // Optional column header labels.
    + headers: Array[String]
    // Style for the selected body row.
    + highlight_style: Style
    // Optional prefix shown on the selected row.
    + highlight_symbol: String
    // First visible body row index (auto-adjusted during `render()`).
    + offset: uint
    // Table body rows; each row is an array of column cell strings.
    + rows: Array[Array[String]]
    // Currently selected row index, or `null` for no selection.
    + selected: ?uint
    // Style for normal body cells.
    + style: Style
    // Sizing constraints for each column (defaults to equal `Constraint.fill(1)` if empty).
    + widths: Array[Constraint]

    // Renders the table headers and visible rows into `buf`.
    + fn render(area: Rect, buf: Buffer) void
    // Sets the selected row index.
    + fn select(index: ?uint) void
    // Selects the first row.
    + fn select_first() void
    // Selects the last row.
    + fn select_last() void
    // Selects the next row (clamped to the last row).
    + fn select_next() void
    // Selects the previous row (clamped to 0).
    + fn select_prev() void
}
```

### Table

Tabular data widget with column headers, `Constraint` column widths, per-column alignment,
row selection, and automatic vertical scrolling.

#### alt_row_style

Optional alternating style applied to odd-indexed unselected rows (zebra striping).

#### block

Optional surrounding `Block`.

#### column_alignments

Optional per-column horizontal alignment (defaults to `Alignment.left` for unspecified columns).

#### column_spacing

Columns of spacing between adjacent table columns.

#### footer

Optional column footer labels rendered sticky at the bottom of the table.

#### footer_style

Style for the optional footer row.

#### header_style

Style for the header row.

#### headers

Optional column header labels.

#### highlight_style

Style for the selected body row.

#### highlight_symbol

Optional prefix shown on the selected row.

#### offset

First visible body row index (auto-adjusted during `render()`).

#### rows

Table body rows; each row is an array of column cell strings.

#### selected

Currently selected row index, or `null` for no selection.

#### style

Style for normal body cells.

#### widths

Sizing constraints for each column (defaults to equal `Constraint.fill(1)` if empty).

#### render

Renders the table headers and visible rows into `buf`.

#### select

Sets the selected row index.

#### select_first

Selects the first row.

#### select_last

Selects the last row.

#### select_next

Selects the next row (clamped to the last row).

#### select_prev

Selects the previous row (clamped to 0).

```js
// Horizontal tab bar widget with customizable divider, active tab highlight style, and automatic overflow scrolling to keep the selected tab visible.
+ class Tabs is Widget {
    // Optional surrounding `Block`.
    + block: ?Block
    // Separator drawn between tabs.
    + divider: String
    // Style for the active tab.
    + highlight_style: Style
    // First visible tab index (automatically adjusted during `render()` when tabs overflow).
    + offset: uint
    // Index of the active tab.
    + selected: uint
    // Style for inactive tabs and dividers.
    + style: Style
    // Tab labels.
    + titles: Array[String]

    // Creates a `Tabs` bar from `titles`.
    + static fn new(titles: Array[String]) Tabs
    // Renders the tab bar into `buf`, scrolling `offset` automatically if the selected tab would overflow the available width.
    + fn render(area: Rect, buf: Buffer) void
    // Selects tab `index` (clamped to the last tab if out of range).
    + fn select(index: uint) void
    // Selects the next tab (wrapping around).
    + fn select_next() void
    // Selects the previous tab (wrapping around).
    + fn select_prev() void
}
```

### Tabs

Horizontal tab bar widget with customizable divider, active tab highlight style,
and automatic overflow scrolling to keep the selected tab visible.

#### block

Optional surrounding `Block`.

#### divider

Separator drawn between tabs.

#### highlight_style

Style for the active tab.

#### offset

First visible tab index (automatically adjusted during `render()` when tabs overflow).

#### selected

Index of the active tab.

#### style

Style for inactive tabs and dividers.

#### titles

Tab labels.

#### new

Creates a `Tabs` bar from `titles`.

#### render

Renders the tab bar into `buf`, scrolling `offset` automatically if the selected tab
would overflow the available width.

#### select

Selects tab `index` (clamped to the last tab if out of range).

#### select_next

Selects the next tab (wrapping around).

#### select_prev

Selects the previous tab (wrapping around).

```js
// Double-buffered terminal controller that manages raw mode, screen modes, synchronized output, color profiles, and diffed rendering.
+ class Terminal {
    // Whether the alternate screen buffer is currently active.
    ~ alt_screen: bool
    // Underlying terminal backend.
    + backend: Backend
    // Whether `close()` has been called.
    ~ closed: bool
    // Active color profile used to downgrade RGB/256 colors during diff rendering.
    + color_profile: ColorProfile
    // Whether the hardware cursor is currently hidden.
    ~ cursor_hidden: bool
    // Whether focus reporting (`?1004h`) is currently enabled.
    ~ focus_enabled: bool
    // Viewport height in rows when `viewport_mode == ViewportMode.inline`.
    + inline_height: uint
    // Whether Kitty keyboard protocol enhancement is currently active.
    ~ kitty_kb_enabled: bool
    // Whether SGR 1006 mouse tracking is currently enabled.
    ~ mouse_enabled: bool
    // Whether all-motion (`?1003h`) mouse tracking is active.
    ~ mouse_motion: bool
    // Whether bracketed paste mode is currently enabled.
    ~ paste_enabled: bool
    // Whether raw mode is currently enabled.
    ~ raw_mode: bool
    // Whether to wrap each non-empty `draw()` flush in DEC Mode 2026 synchronized output (`ESC[?2026h` ... `ESC[?2026l`) to prevent screen tearing/flicker.
    + synchronized_output: bool
    // Presentation mode (`ViewportMode.fullscreen` or `ViewportMode.inline`).
    + viewport_mode: ViewportMode

    // Emits an audible/visual terminal bell (`BEL`, `0x07`).
    + fn bell() void !TuiError
    // Returns the last rendered `Buffer` (useful for inspecting output in tests).
    + get buffer: Buffer
    // Marks the terminal dirty so the next `draw()` clears the screen and performs a full redraw.
    + fn clear() void
    // Restores every terminal mode enabled on this instance (mouse, focus, kitty keyboard, paste, cursor shape, cursor, alternate screen, style reset, and raw mode). Safe to call multiple times or in `defer`.
    + fn close() void
    // Disables bracketed paste mode (`ESC[?2004l`).
    + fn disable_bracketed_paste() void !TuiError
    // Disables terminal focus reporting (`ESC[?1004l`).
    + fn disable_focus_events() void !TuiError
    // Disables Kitty keyboard protocol enhancement (`CSI < u`).
    + fn disable_kitty_keyboard() void !TuiError
    // Disables SGR 1006 mouse tracking.
    + fn disable_mouse() void !TuiError
    // Disables DEC Mode 2026 synchronized output framing during `draw()`.
    + fn disable_synchronized_output() void
    // Renders one frame through `render_fn`, diffs against the previous frame, and flushes only the changed cells and minimal ANSI style transitions in a single write.
    + fn draw(render_fn: local fn(Frame)()) void !TuiError
    // Enables bracketed paste mode (`ESC[?2004h`).
    + fn enable_bracketed_paste() void !TuiError
    // Enables terminal focus gain/loss events (`ESC[?1004h`).
    + fn enable_focus_events() void !TuiError
    // Enables Kitty keyboard protocol enhancement (`CSI > <flags> u`, default flag `1`: disambiguate).
    + fn enable_kitty_keyboard(flags: uint (1)) void !TuiError
    // Enables SGR 1006 mouse tracking.
    + fn enable_mouse(any_motion: bool (false)) void !TuiError
    // Enables DEC Mode 2026 synchronized output framing during `draw()`.
    + fn enable_synchronized_output() void
    // Switches to the alternate screen buffer (`ESC[?1049h`).
    + fn enter_alt_screen() void !TuiError
    // Enables raw mode on the backend.
    + fn enter_raw_mode() void !TuiError
    // Hides the hardware cursor (`ESC[?25l`).
    + fn hide_cursor() void !TuiError
    // Creates an inline-viewport `Terminal` of `height` rows backed by `backend`, rendering inside the primary scrollback without entering the alternate screen.
    + static fn inline(backend: Backend, height: uint) Terminal
    // Returns to the primary screen buffer (`ESC[?1049l`).
    + fn leave_alt_screen() void !TuiError
    // Restores cooked mode on the backend.
    + fn leave_raw_mode() void !TuiError
    // Creates a `Terminal` backed by `backend`.
    + static fn new(backend: Backend) Terminal
    // Waits up to `timeout_ms` milliseconds for the next event from the backend.
    + fn read_event(timeout_ms: uint (0)) ?(Event) !TuiError
    // Re-enters all terminal modes that were active prior to `suspend()` and forces a full redraw.
    + fn resume() void !TuiError
    // Copies `text` to the system clipboard via OSC 52 (`ESC]52;c;<base64>BEL`).
    + fn set_clipboard(text: local &[u8]) void !TuiError
    // Sets the hardware terminal cursor shape via DECSCUSR (`CSI Ps SP q`).
    + fn set_cursor_shape(shape: CursorShape) void !TuiError
    // Sets the terminal window title via OSC 2 (`ESC]2;<title>BEL`).
    + fn set_title(title: String) void !TuiError
    // Convenience setup: enters raw mode, alternate screen, hides cursor, enables bracketed paste, and enables DEC 2026 synchronized output. Pair with `defer term.close()`.
    + fn setup(mouse: bool (false)) void !TuiError
    // Shows the hardware cursor (`ESC[?25h`).
    + fn show_cursor() void !TuiError
    // Returns the current terminal dimensions `(width, height)`.
    + fn size() (uint, uint)
    // Creates a `Terminal` backed by a real `AnsiBackend` on stdio with automatic `ColorProfile` detection.
    + static fn stdio() Terminal
    // Temporarily restores the terminal to cooked/primary mode (e.g. before shelling out to an external editor or handling Ctrl+Z). Call `resume()` to restore all TUI modes and trigger a full redraw.
    + fn suspend() void !TuiError
}
```

### Terminal

Double-buffered terminal controller that manages raw mode, screen modes, synchronized output,
color profiles, and diffed rendering.

Always pair terminal setup with `defer term.close()` so the user's shell is restored cleanly.

#### alt_screen

Whether the alternate screen buffer is currently active.

#### backend

Underlying terminal backend.

#### closed

Whether `close()` has been called.

#### color_profile

Active color profile used to downgrade RGB/256 colors during diff rendering.

#### cursor_hidden

Whether the hardware cursor is currently hidden.

#### focus_enabled

Whether focus reporting (`?1004h`) is currently enabled.

#### inline_height

Viewport height in rows when `viewport_mode == ViewportMode.inline`.

#### kitty_kb_enabled

Whether Kitty keyboard protocol enhancement is currently active.

#### mouse_enabled

Whether SGR 1006 mouse tracking is currently enabled.

#### mouse_motion

Whether all-motion (`?1003h`) mouse tracking is active.

#### paste_enabled

Whether bracketed paste mode is currently enabled.

#### raw_mode

Whether raw mode is currently enabled.

#### synchronized_output

Whether to wrap each non-empty `draw()` flush in DEC Mode 2026 synchronized output
(`ESC[?2026h` ... `ESC[?2026l`) to prevent screen tearing/flicker.

#### viewport_mode

Presentation mode (`ViewportMode.fullscreen` or `ViewportMode.inline`).

#### bell

Emits an audible/visual terminal bell (`BEL`, `0x07`).

#### buffer

Returns the last rendered `Buffer` (useful for inspecting output in tests).

#### clear

Marks the terminal dirty so the next `draw()` clears the screen and performs a full redraw.

#### close

Restores every terminal mode enabled on this instance (mouse, focus, kitty keyboard, paste,
cursor shape, cursor, alternate screen, style reset, and raw mode). Safe to call multiple
times or in `defer`.

#### disable_bracketed_paste

Disables bracketed paste mode (`ESC[?2004l`).

#### disable_focus_events

Disables terminal focus reporting (`ESC[?1004l`).

#### disable_kitty_keyboard

Disables Kitty keyboard protocol enhancement (`CSI < u`).

#### disable_mouse

Disables SGR 1006 mouse tracking.

#### disable_synchronized_output

Disables DEC Mode 2026 synchronized output framing during `draw()`.

#### draw

Renders one frame through `render_fn`, diffs against the previous frame, and flushes
only the changed cells and minimal ANSI style transitions in a single write.

Uses O(1) double-buffer swapping with zero per-frame buffer copies, and accepts a `local fn`
callback to avoid heap closure allocations.

#### enable_bracketed_paste

Enables bracketed paste mode (`ESC[?2004h`).

#### enable_focus_events

Enables terminal focus gain/loss events (`ESC[?1004h`).

#### enable_kitty_keyboard

Enables Kitty keyboard protocol enhancement (`CSI > <flags> u`, default flag `1`: disambiguate).

#### enable_mouse

Enables SGR 1006 mouse tracking.

When `any_motion` is `false` (default), enables button press/release, drag (`?1002h`),
and scroll events. When `any_motion` is `true`, also reports pointer hover moves (`?1003h`).

#### enable_synchronized_output

Enables DEC Mode 2026 synchronized output framing during `draw()`.

#### enter_alt_screen

Switches to the alternate screen buffer (`ESC[?1049h`).

#### enter_raw_mode

Enables raw mode on the backend.

#### hide_cursor

Hides the hardware cursor (`ESC[?25l`).

#### inline

Creates an inline-viewport `Terminal` of `height` rows backed by `backend`,
rendering inside the primary scrollback without entering the alternate screen.

#### leave_alt_screen

Returns to the primary screen buffer (`ESC[?1049l`).

#### leave_raw_mode

Restores cooked mode on the backend.

#### new

Creates a `Terminal` backed by `backend`.

#### read_event

Waits up to `timeout_ms` milliseconds for the next event from the backend.

Automatically marks the buffers for a full redraw when a `ResizeEvent` arrives.

#### resume

Re-enters all terminal modes that were active prior to `suspend()` and forces a full redraw.

#### set_clipboard

Copies `text` to the system clipboard via OSC 52 (`ESC]52;c;<base64>BEL`).

#### set_cursor_shape

Sets the hardware terminal cursor shape via DECSCUSR (`CSI Ps SP q`).

Automatically reset to `.default_shape` on `close()`.

#### set_title

Sets the terminal window title via OSC 2 (`ESC]2;<title>BEL`).

Strips all C0/DEL/C1 control characters (including ESC and BEL) from `title`.

#### setup

Convenience setup: enters raw mode, alternate screen, hides cursor, enables bracketed paste,
and enables DEC 2026 synchronized output. Pair with `defer term.close()`.

#### show_cursor

Shows the hardware cursor (`ESC[?25h`).

#### size

Returns the current terminal dimensions `(width, height)`.

#### stdio

Creates a `Terminal` backed by a real `AnsiBackend` on stdio with automatic
`ColorProfile` detection.

#### suspend

Temporarily restores the terminal to cooked/primary mode (e.g. before shelling out to
an external editor or handling Ctrl+Z). Call `resume()` to restore all TUI modes and
trigger a full redraw.

```js
// In-memory headless terminal backend for deterministic testing of rendering, diffs, events, resizing, and widgets without a real TTY.
+ class TestBackend is Backend {
    // Current simulated terminal height in rows.
    + height: uint
    // Whether `enter_raw_mode()` is currently active.
    + raw_mode: bool
    // Current simulated terminal width in columns.
    + width: uint

    // Clears the captured output buffer.
    + fn clear_output() void
    // Marks simulated raw mode as active.
    + fn enter_raw_mode() void !TuiError
    // Flushes a standalone pending Escape byte (`0x1b`) into the event queue if present.
    + fn flush_escape() void
    // Marks simulated raw mode as inactive.
    + fn leave_raw_mode() void !TuiError
    // Creates a `TestBackend` of `width` columns by `height` rows.
    + static fn new(width: uint, height: uint) TestBackend
    // Feeds raw ANSI input bytes through the persistent `EventParser` and queues all complete decoded events. Supports chunked escape sequences and UTF-8 across multiple calls.
    + fn push_bytes(bytes: local &[u8]) void
    // Queues a typed `Event` to be returned by `read_event()`.
    + fn push_event(ev: Event) void
    // Queues a `FocusEvent`.
    + fn push_focus(focused: bool) void
    // Feeds a string of raw ANSI input bytes through the persistent `EventParser` and queues all complete decoded events. Supports chunked input across multiple calls.
    + fn push_input(raw: String) void
    // Queues a `KeyEvent`.
    + fn push_key(ev: KeyEvent) void
    // Queues a `MouseEvent`.
    + fn push_mouse(ev: MouseEvent) void
    // Queues a `PasteEvent` containing `text`.
    + fn push_paste(text: String) void
    // Pops the next queued event, or flushes any pending standalone ESC, or returns `null`.
    + fn read_event(_timeout_ms: uint) ?(Event) !TuiError
    // Changes the simulated terminal size and queues a `ResizeEvent`.
    + fn resize(width: uint, height: uint) void
    // Returns the simulated `(width, height)`.
    + fn size() (uint, uint)
    // Returns all captured output written since the last call and clears the capture buffer.
    + fn take_output() String
    // Captures written ANSI output bytes into the in-memory output buffer.
    + fn write(bytes: local &[u8]) void !TuiError
    // Returns all captured output written so far as a string without clearing it.
    + fn written_string() String
}
```

### TestBackend

In-memory headless terminal backend for deterministic testing of rendering, diffs,
events, resizing, and widgets without a real TTY.

#### height

Current simulated terminal height in rows.

#### raw_mode

Whether `enter_raw_mode()` is currently active.

#### width

Current simulated terminal width in columns.

#### clear_output

Clears the captured output buffer.

#### enter_raw_mode

Marks simulated raw mode as active.

#### flush_escape

Flushes a standalone pending Escape byte (`0x1b`) into the event queue if present.

#### leave_raw_mode

Marks simulated raw mode as inactive.

#### new

Creates a `TestBackend` of `width` columns by `height` rows.

#### push_bytes

Feeds raw ANSI input bytes through the persistent `EventParser` and queues all complete
decoded events. Supports chunked escape sequences and UTF-8 across multiple calls.

#### push_event

Queues a typed `Event` to be returned by `read_event()`.

#### push_focus

Queues a `FocusEvent`.

#### push_input

Feeds a string of raw ANSI input bytes through the persistent `EventParser` and queues
all complete decoded events. Supports chunked input across multiple calls.

#### push_key

Queues a `KeyEvent`.

#### push_mouse

Queues a `MouseEvent`.

#### push_paste

Queues a `PasteEvent` containing `text`.

#### read_event

Pops the next queued event, or flushes any pending standalone ESC, or returns `null`.

#### resize

Changes the simulated terminal size and queues a `ResizeEvent`.

#### size

Returns the simulated `(width, height)`.

#### take_output

Returns all captured output written since the last call and clears the capture buffer.

#### write

Captures written ANSI output bytes into the in-memory output buffer.

#### written_string

Returns all captured output written so far as a string without clearing it.

```js
// Ergonomic headless test harness combining `TestBackend` and `Terminal` for deterministic snapshot and interaction tests without a TTY.
+ class TestTerminal {
    // Underlying mock backend capturing ANSI output and delivering simulated events.
    + backend: TestBackend
    // Double-buffered terminal attached to `backend`.
    + terminal: Terminal

    // Returns the styled cell at `(x, y)` from the last drawn frame, or `null` if out of bounds.
    + fn cell(x: uint, y: uint) ?Cell
    // Draws a frame through `render_fn`.
    + fn draw(render_fn: local fn(Frame)()) void !TuiError
    // Creates an inline-viewport `TestTerminal` of `width` x `height` with an inline viewport of `inline_height` rows.
    + static fn inline(width: uint, height: uint, inline_height: uint) TestTerminal
    // Creates a fullscreen `TestTerminal` of `width` x `height`.
    + static fn new(width: uint, height: uint) TestTerminal
    // Queues a typed `Event`.
    + fn push_event(ev: Event) void
    // Feeds raw terminal input bytes into the event queue.
    + fn push_input(raw: String) void
    // Convenience helper that renders a single `widget` across the entire frame area.
    + fn render(widget: Widget) void !TuiError
    // Resizes the simulated terminal and queues a `ResizeEvent`.
    + fn resize(width: uint, height: uint) void
    // Returns the plain text of row `y` from the last drawn frame.
    + fn row(y: uint) String
    // Returns the full plain-text snapshot of the last drawn frame (`"\n"`-joined rows).
    + fn snapshot() String
    // Returns and clears captured ANSI output written since the last call.
    + fn take_output() String
}
```

### TestTerminal

Ergonomic headless test harness combining `TestBackend` and `Terminal` for deterministic
snapshot and interaction tests without a TTY.

#### backend

Underlying mock backend capturing ANSI output and delivering simulated events.

#### terminal

Double-buffered terminal attached to `backend`.

#### cell

Returns the styled cell at `(x, y)` from the last drawn frame, or `null` if out of bounds.

#### draw

Draws a frame through `render_fn`.

#### inline

Creates an inline-viewport `TestTerminal` of `width` x `height` with an inline viewport of `inline_height` rows.

#### new

Creates a fullscreen `TestTerminal` of `width` x `height`.

#### push_event

Queues a typed `Event`.

#### push_input

Feeds raw terminal input bytes into the event queue.

#### render

Convenience helper that renders a single `widget` across the entire frame area.

#### resize

Resizes the simulated terminal and queues a `ResizeEvent`.

#### row

Returns the plain text of row `y` from the last drawn frame.

#### snapshot

Returns the full plain-text snapshot of the last drawn frame (`"\n"`-joined rows).

#### take_output

Returns and clears captured ANSI output written since the last call.

```js
// Editable multi-line UTF-8 text editor widget with cursor navigation, word navigation, selection, kill/yank (`Ctrl+U/K/W/Y`), line numbers, vertical/horizontal scrolling, placeholder text, and built-in key/paste handlers.
+ class TextArea is Widget {
    // Optional surrounding `Block`.
    + block: ?Block
    // 0-based cursor column in Unicode codepoints within `lines[cursor_row]`.
    + cursor_col: uint
    // 0-based cursor row index (`0 .. lines.length - 1`).
    + cursor_row: uint
    // Style applied to the cursor cell when `focused` is true.
    + cursor_style: Style
    // Whether the editor is focused and should highlight the cursor cell.
    + focused: bool
    // Last killed text saved by `Ctrl+U`, `Ctrl+K`, or `Ctrl+W`, inserted on `Ctrl+Y`.
    + kill_buffer: String
    // Style for the line number gutter.
    + line_number_style: Style
    // Logical text lines (always contains at least one line).
    + lines: Array[String]
    // Placeholder text rendered when the editor is completely empty.
    + placeholder: String
    // Style for `placeholder` text.
    + placeholder_style: Style
    // Whether edits are disabled while navigation/selection remain active.
    + read_only: bool
    // Horizontal viewport scroll offset in display columns.
    + scroll_x: uint
    // Vertical viewport scroll offset in lines.
    + scroll_y: uint
    // Optional selection anchor (`x` = codepoint col, `y` = row).
    + selection_anchor: ?CursorPos
    // Style applied to selected text ranges.
    + selection_style: Style
    // Whether to display a 1-based line number gutter on the left.
    + show_line_numbers: bool
    // Base editor style.
    + style: Style
    // Number of spaces inserted when pressing Tab (default `4`).
    + tab_width: uint

    // Clears all lines and resets cursor, selection, and scroll offsets.
    + fn clear() void
    // Clears any active selection without moving the cursor.
    + fn clear_selection() void
    // Returns screen coordinates `(x, y)` of the cursor within `area`, suitable for `frame.set_cursor()`.
    + fn cursor_screen_pos(area: Rect) CursorPos
    // Deletes the active selection and places the cursor at its start. Returns `true` if deleted.
    + fn delete_selection() bool
    // Handles a `KeyEvent` for navigation, selection, and multiline editing. Returns `true` if the event was handled.
    + fn handle_key(ev: KeyEvent) bool
    // Inserts pasted multiline text at the cursor (replacing any active selection) while stripping unsafe control characters.
    + fn handle_paste(ev: PasteEvent) void
    // Returns whether a non-empty selection is active.
    + fn has_selection() bool
    // Returns whether the editor has no text content.
    + fn is_empty() bool
    // Returns the number of logical lines in the editor.
    + fn line_count() uint
    // Creates a `TextArea` optionally pre-filled with `text` (splitting on `\n`).
    + static fn new(text: String ("")) TextArea
    // Renders the multiline editor, optional line numbers, selection, and cursor into `buf`.
    + fn render(area: Rect, buf: Buffer) void
    // Selects all text from `(0, 0)` to the end of the last line.
    + fn select_all() void
    // Returns the currently selected text, or `""` if no selection is active.
    + fn selected_text() String
    // Returns ordered `(start, end)` selection coordinates (`x` = col, `y` = row), or `null`.
    + fn selection_bounds() ?(CursorPos, CursorPos)
    // Replaces the editor contents with `text`, normalizing CRLF to LF and moving the cursor to the end.
    + fn set_value(text: String) void
    // Returns the entire editor text with lines joined by `"\n"`.
    + fn value() String
}
```

### TextArea

Editable multi-line UTF-8 text editor widget with cursor navigation, word navigation,
selection, kill/yank (`Ctrl+U/K/W/Y`), line numbers, vertical/horizontal scrolling,
placeholder text, and built-in key/paste handlers.

#### block

Optional surrounding `Block`.

#### cursor_col

0-based cursor column in Unicode codepoints within `lines[cursor_row]`.

#### cursor_row

0-based cursor row index (`0 .. lines.length - 1`).

#### cursor_style

Style applied to the cursor cell when `focused` is true.

#### focused

Whether the editor is focused and should highlight the cursor cell.

#### kill_buffer

Last killed text saved by `Ctrl+U`, `Ctrl+K`, or `Ctrl+W`, inserted on `Ctrl+Y`.

#### line_number_style

Style for the line number gutter.

#### lines

Logical text lines (always contains at least one line).

#### placeholder

Placeholder text rendered when the editor is completely empty.

#### placeholder_style

Style for `placeholder` text.

#### read_only

Whether edits are disabled while navigation/selection remain active.

#### scroll_x

Horizontal viewport scroll offset in display columns.

#### scroll_y

Vertical viewport scroll offset in lines.

#### selection_anchor

Optional selection anchor (`x` = codepoint col, `y` = row).

#### selection_style

Style applied to selected text ranges.

#### show_line_numbers

Whether to display a 1-based line number gutter on the left.

#### style

Base editor style.

#### tab_width

Number of spaces inserted when pressing Tab (default `4`).

#### clear

Clears all lines and resets cursor, selection, and scroll offsets.

#### clear_selection

Clears any active selection without moving the cursor.

#### cursor_screen_pos

Returns screen coordinates `(x, y)` of the cursor within `area`, suitable for `frame.set_cursor()`.

#### delete_selection

Deletes the active selection and places the cursor at its start. Returns `true` if deleted.

#### handle_key

Handles a `KeyEvent` for navigation, selection, and multiline editing.
Returns `true` if the event was handled.

#### handle_paste

Inserts pasted multiline text at the cursor (replacing any active selection) while
stripping unsafe control characters.

#### has_selection

Returns whether a non-empty selection is active.

#### is_empty

Returns whether the editor has no text content.

#### line_count

Returns the number of logical lines in the editor.

#### new

Creates a `TextArea` optionally pre-filled with `text` (splitting on `\n`).

#### render

Renders the multiline editor, optional line numbers, selection, and cursor into `buf`.

#### select_all

Selects all text from `(0, 0)` to the end of the last line.

#### selected_text

Returns the currently selected text, or `""` if no selection is active.

#### selection_bounds

Returns ordered `(start, end)` selection coordinates (`x` = col, `y` = row), or `null`.

#### set_value

Replaces the editor contents with `text`, normalizing CRLF to LF and moving the cursor to the end.

#### value

Returns the entire editor text with lines joined by `"\n"`.

```js
// Editable single-line UTF-8 text input widget with cursor navigation, word navigation, selection, kill/yank (`Ctrl+U/K/W/Y`), horizontal scrolling, optional password masking, max length limit, placeholder text, validation error state, and built-in key/paste handlers.
+ class TextInput is Widget {
    // Optional surrounding `Block`.
    + block: ?Block
    // Cursor position in Unicode codepoints (`0 .. char_count`).
    + cursor: uint
    // Style applied to the cursor cell when `focused` is true.
    + cursor_style: Style
    // Optional validation error message (displayed on row 2 when height >= 2).
    + error: ?String
    // Style applied to validation error text.
    + error_style: Style
    // Whether the input is focused and should display its cursor.
    + focused: bool
    // Last killed text saved by `Ctrl+U`, `Ctrl+K`, or `Ctrl+W`, inserted on `Ctrl+Y`.
    + kill_buffer: String
    // Optional password masking symbol (e.g. `"*"` or `"•"`); `null` renders actual characters.
    + mask: ?String
    // Optional maximum length in Unicode codepoints (`0` means unlimited).
    + max_length: uint
    // Placeholder text displayed when `value` is empty.
    + placeholder: String
    // Style for `placeholder` text.
    + placeholder_style: Style
    // Horizontal viewport scroll offset in display columns.
    + scroll: uint
    // Optional selection anchor in Unicode codepoints; selection spans between `selection_anchor` and `cursor`.
    + selection_anchor: ?uint
    // Style applied to selected text range.
    + selection_style: Style
    // Base text style.
    + style: Style
    // Current UTF-8 text content.
    + value: String

    // Clears the text content and resets cursor, selection, and scroll to 0.
    + fn clear() void
    // Clears any active text selection without moving the cursor.
    + fn clear_selection() void
    // Returns the screen coordinates `(x, y)` of the input cursor within `area`, suitable for `frame.set_cursor(pos.x, pos.y)`.
    + fn cursor_screen_pos(area: Rect) CursorPos
    // Deletes the active selection and positions the cursor at its start. Returns `true` if deleted.
    + fn delete_selection() bool
    // Handles a `KeyEvent` (typing, selection with Shift+navigation, Backspace, Delete, Left/Right, Ctrl+Left/Ctrl+Right, Alt+B/Alt+F, Home/End, Ctrl+A/E/U/K/W/Y).
    + fn handle_key(ev: KeyEvent) bool
    // Inserts pasted text at the cursor (replacing any active selection), collapsing CRLF/CR/LF/TAB into single spaces, stripping control characters, and respecting `max_length`.
    + fn handle_paste(ev: PasteEvent) void
    // Returns whether a non-empty text selection is active.
    + fn has_selection() bool
    // Returns whether no validation error is currently set.
    + fn is_valid() bool
    // Creates an empty `TextInput` with an optional `placeholder`.
    + static fn new(placeholder: String ("")) TextInput
    // Renders the input value (or masked characters / placeholder) and cursor highlight into `buf`.
    + fn render(area: Rect, buf: Buffer) void
    // Selects the entire current input value.
    + fn select_all() void
    // Returns the currently selected substring, or `""` if no selection is active.
    + fn selected_text() String
    // Returns the ordered `(start, end)` codepoint range of the active selection, or `null`.
    + fn selection_range() ?(uint, uint)
    // Replaces the text content (clamped to `max_length` if set) and moves the cursor to the end.
    + fn set_value(text: String) void
    // Runs `validator` against the current value, stores any returned error in `this.error`, and returns `true` when valid.
    + fn validate(validator: local fn(local &[u8])(?String)) bool
}
```

### TextInput

Editable single-line UTF-8 text input widget with cursor navigation, word navigation,
selection, kill/yank (`Ctrl+U/K/W/Y`), horizontal scrolling, optional password masking,
max length limit, placeholder text, validation error state, and built-in key/paste handlers.

#### block

Optional surrounding `Block`.

#### cursor

Cursor position in Unicode codepoints (`0 .. char_count`).

#### cursor_style

Style applied to the cursor cell when `focused` is true.

#### error

Optional validation error message (displayed on row 2 when height >= 2).

#### error_style

Style applied to validation error text.

#### focused

Whether the input is focused and should display its cursor.

#### kill_buffer

Last killed text saved by `Ctrl+U`, `Ctrl+K`, or `Ctrl+W`, inserted on `Ctrl+Y`.

#### mask

Optional password masking symbol (e.g. `"*"` or `"•"`); `null` renders actual characters.

#### max_length

Optional maximum length in Unicode codepoints (`0` means unlimited).

#### placeholder

Placeholder text displayed when `value` is empty.

#### placeholder_style

Style for `placeholder` text.

#### scroll

Horizontal viewport scroll offset in display columns.

#### selection_anchor

Optional selection anchor in Unicode codepoints; selection spans between `selection_anchor` and `cursor`.

#### selection_style

Style applied to selected text range.

#### style

Base text style.

#### value

Current UTF-8 text content.

#### clear

Clears the text content and resets cursor, selection, and scroll to 0.

#### clear_selection

Clears any active text selection without moving the cursor.

#### cursor_screen_pos

Returns the screen coordinates `(x, y)` of the input cursor within `area`, suitable for
`frame.set_cursor(pos.x, pos.y)`.

#### delete_selection

Deletes the active selection and positions the cursor at its start. Returns `true` if deleted.

#### handle_key

Handles a `KeyEvent` (typing, selection with Shift+navigation, Backspace, Delete, Left/Right,
Ctrl+Left/Ctrl+Right, Alt+B/Alt+F, Home/End, Ctrl+A/E/U/K/W/Y).

Returns `true` if the event was handled.

#### handle_paste

Inserts pasted text at the cursor (replacing any active selection), collapsing
CRLF/CR/LF/TAB into single spaces, stripping control characters, and respecting `max_length`.

#### has_selection

Returns whether a non-empty text selection is active.

#### is_valid

Returns whether no validation error is currently set.

#### new

Creates an empty `TextInput` with an optional `placeholder`.

#### render

Renders the input value (or masked characters / placeholder) and cursor highlight into `buf`.

#### select_all

Selects the entire current input value.

#### selected_text

Returns the currently selected substring, or `""` if no selection is active.

#### selection_range

Returns the ordered `(start, end)` codepoint range of the active selection, or `null`.

#### set_value

Replaces the text content (clamped to `max_length` if set) and moves the cursor to the end.

#### validate

Runs `validator` against the current value, stores any returned error in `this.error`,
and returns `true` when valid.

```js
// Semantic color palette and style helper for consistent TUI theming.
+ class Theme {
    // Highlight/accent color.
    + accent: Color
    // Base canvas background color (`Color.reset()` uses terminal default).
    + background: Color
    // Default unfocused border color.
    + border: Color
    // Focused border color.
    + border_focused: Color
    // Error semantic color.
    + error: Color
    // Informational semantic color.
    + info: Color
    // Muted / secondary text color.
    + muted: Color
    // Human-readable theme name.
    + name: String
    // Primary brand/action color.
    + primary: Color
    // Secondary accent color.
    + secondary: Color
    // Selected row background color.
    + selection_bg: Color
    // Selected row foreground color.
    + selection_fg: Color
    // Success semantic color.
    + success: Color
    // Elevated surface/card background color.
    + surface: Color
    // Primary body text color.
    + text: Color
    // Warning semantic color.
    + warning: Color

    // Standard 16-color ANSI theme respecting the user's terminal palette.
    + static fn ansi_default() Theme
    // Base text + background style.
    + fn base_style() Style
    // Creates a themed `Block` with `title` and focused/unfocused border styling.
    + fn block(title: String (""), focused: bool (false)) Block
    // Catppuccin Mocha palette preset.
    + static fn catppuccin_mocha() Theme
    // Balanced modern dark truecolor theme.
    + static fn dark() Theme
    // Dracula palette preset.
    + static fn dracula() Theme
    // Error text style.
    + fn error_style() Style
    // High-contrast accessibility theme.
    + static fn high_contrast() Theme
    // Selection highlight style for `List`, `Table`, `Tabs`, and `TreeView`.
    + fn highlight_style() Style
    // Info text style.
    + fn info_style() Style
    // Clean light truecolor theme.
    + static fn light() Theme
    // Muted / secondary text style.
    + fn muted_style() Style
    // Arctic Nord palette preset.
    + static fn nord() Theme
    // Primary emphasized text style.
    + fn primary_style() Style
    // Status bar style.
    + fn status_style() Style
    // Success text style.
    + fn success_style() Style
    // Elevated surface style.
    + fn surface_style() Style
    // Tokyo Night palette preset.
    + static fn tokyo_night() Theme
    // Warning text style.
    + fn warning_style() Style
}
```

### Theme

Semantic color palette and style helper for consistent TUI theming.

#### accent

Highlight/accent color.

#### background

Base canvas background color (`Color.reset()` uses terminal default).

#### border

Default unfocused border color.

#### border_focused

Focused border color.

#### error

Error semantic color.

#### info

Informational semantic color.

#### muted

Muted / secondary text color.

#### name

Human-readable theme name.

#### primary

Primary brand/action color.

#### secondary

Secondary accent color.

#### selection_bg

Selected row background color.

#### selection_fg

Selected row foreground color.

#### success

Success semantic color.

#### surface

Elevated surface/card background color.

#### text

Primary body text color.

#### warning

Warning semantic color.

#### ansi_default

Standard 16-color ANSI theme respecting the user's terminal palette.

#### base_style

Base text + background style.

#### block

Creates a themed `Block` with `title` and focused/unfocused border styling.

#### catppuccin_mocha

Catppuccin Mocha palette preset.

#### dark

Balanced modern dark truecolor theme.

#### dracula

Dracula palette preset.

#### error_style

Error text style.

#### high_contrast

High-contrast accessibility theme.

#### highlight_style

Selection highlight style for `List`, `Table`, `Tabs`, and `TreeView`.

#### info_style

Info text style.

#### light

Clean light truecolor theme.

#### muted_style

Muted / secondary text style.

#### nord

Arctic Nord palette preset.

#### primary_style

Primary emphasized text style.

#### status_style

Status bar style.

#### success_style

Success text style.

#### surface_style

Elevated surface style.

#### tokyo_night

Tokyo Night palette preset.

#### warning_style

Warning text style.

```js
// Emitted periodically by `run_app` when a tick interval elapses.
+ class TickEvent {
    // Milliseconds elapsed since the previous tick.
    + elapsed_ms: uint
}
```

### TickEvent

Emitted periodically by `run_app` when a tick interval elapses.

#### elapsed_ms

Milliseconds elapsed since the previous tick.

```js
// A single styled toast notification card.
+ class Toast is Widget {
    // Optional style override for the toast border and icon (`null` uses level default).
    + accent_style: ?Style
    // Border style for the notification box.
    + borders: BorderType
    // Severity level determining default accent color and icon.
    + level: ToastLevel
    // Notification message body.
    + message: String
    // Remaining lifetime in milliseconds (`0` means sticky until dismissed).
    + remaining_ms: uint
    // Base style for the toast interior.
    + style: Style
    // Optional title (defaults to level label such as `" Info "` when empty).
    + title: String

    // Creates an error `Toast`.
    + static fn error(message: String, duration_ms: uint (5000)) Toast
    // Creates an informational `Toast`.
    + static fn info(message: String, duration_ms: uint (3000)) Toast
    // Renders this toast overlay card (erasing background cells first) into `buf`.
    + fn render(area: Rect, buf: Buffer) void
    // Creates a success `Toast`.
    + static fn success(message: String, duration_ms: uint (3000)) Toast
    // Creates a warning `Toast`.
    + static fn warning(message: String, duration_ms: uint (4000)) Toast
}
```

### Toast

A single styled toast notification card.

#### accent_style

Optional style override for the toast border and icon (`null` uses level default).

#### borders

Border style for the notification box.

#### level

Severity level determining default accent color and icon.

#### message

Notification message body.

#### remaining_ms

Remaining lifetime in milliseconds (`0` means sticky until dismissed).

#### style

Base style for the toast interior.

#### title

Optional title (defaults to level label such as `" Info "` when empty).

#### error

Creates an error `Toast`.

#### info

Creates an informational `Toast`.

#### render

Renders this toast overlay card (erasing background cells first) into `buf`.

#### success

Creates a success `Toast`.

#### warning

Creates a warning `Toast`.

```js
// Manages a stack of timed toast notifications and renders them as corner overlays.
+ class ToastManager is Widget {
    // Margin in cells from the screen edges.
    + margin: uint
    // Maximum number of simultaneous visible toasts.
    + max_visible: uint
    // Maximum width in columns of each toast card.
    + max_width: uint
    // Corner/edge anchor for rendering toasts.
    + position: ToastPosition
    // Active notifications in display order.
    + toasts: Array[Toast]

    // Removes all active toasts.
    + fn clear() void
    // Returns the number of active toasts.
    + fn count() uint
    // Pushes an error notification.
    + fn error(message: String, duration_ms: uint (5000)) void
    // Pushes an info notification.
    + fn info(message: String, duration_ms: uint (3000)) void
    // Creates an empty `ToastManager`.
    + static fn new(position: ToastPosition (.top_right)) ToastManager
    // Pushes a `Toast` onto the notification stack.
    + fn push(toast: Toast) void
    // Renders active toast cards stacked at `this.position` inside `area`.
    + fn render(area: Rect, buf: Buffer) void
    // Pushes a success notification.
    + fn success(message: String, duration_ms: uint (3000)) void
    // Advances toast lifetimes by `elapsed_ms` and removes expired non-sticky toasts. Returns `true` if any toast expired.
    + fn tick(elapsed_ms: uint) bool
    // Pushes a warning notification.
    + fn warning(message: String, duration_ms: uint (4000)) void
}
```

### ToastManager

Manages a stack of timed toast notifications and renders them as corner overlays.

#### margin

Margin in cells from the screen edges.

#### max_visible

Maximum number of simultaneous visible toasts.

#### max_width

Maximum width in columns of each toast card.

#### position

Corner/edge anchor for rendering toasts.

#### toasts

Active notifications in display order.

#### clear

Removes all active toasts.

#### count

Returns the number of active toasts.

#### error

Pushes an error notification.

#### info

Pushes an info notification.

#### new

Creates an empty `ToastManager`.

#### push

Pushes a `Toast` onto the notification stack.

#### render

Renders active toast cards stacked at `this.position` inside `area`.

#### success

Pushes a success notification.

#### tick

Advances toast lifetimes by `elapsed_ms` and removes expired non-sticky toasts.
Returns `true` if any toast expired.

#### warning

Pushes a warning notification.

```js
// A single node in a hierarchical `TreeView`.
+ class TreeNode {
    // Child nodes nested under this node.
    + children: Array[TreeNode]
    // Whether child nodes are currently visible.
    + expanded: bool
    // Display label for this node.
    + label: String
    // Optional per-node style override.
    + style: ?Style

    // Appends `child` to this node's children and returns `this`.
    + fn add_child(child: TreeNode) TreeNode
    // Creates a branch `TreeNode` with child nodes and optional initial `expanded` state.
    + static fn branch(label: String, children: Array[TreeNode] (.{}), expanded: bool (false)) TreeNode
    // Returns whether this node has no children.
    + fn is_leaf() bool
    // Creates a leaf `TreeNode` with no children.
    + static fn leaf(label: String, style: ?Style (null)) TreeNode
}
```

### TreeNode

A single node in a hierarchical `TreeView`.

#### children

Child nodes nested under this node.

#### expanded

Whether child nodes are currently visible.

#### label

Display label for this node.

#### style

Optional per-node style override.

#### add_child

Appends `child` to this node's children and returns `this`.

#### branch

Creates a branch `TreeNode` with child nodes and optional initial `expanded` state.

#### is_leaf

Returns whether this node has no children.

#### leaf

Creates a leaf `TreeNode` with no children.

```js
// Collapsible hierarchical tree view widget with keyboard navigation, expand/collapse toggles, selection highlighting, and automatic viewport scrolling.
+ class TreeView is Widget {
    // Optional surrounding `Block`.
    + block: ?Block
    // Prefix glyph shown before collapsed branch nodes.
    + collapsed_symbol: String
    // Prefix glyph shown before expanded branch nodes.
    + expanded_symbol: String
    // Style for the selected row.
    + highlight_style: Style
    // Prefix rendered before the selected row.
    + highlight_symbol: String
    // Spaces per nesting level (default `2`).
    + indent: uint
    // Prefix glyph shown before leaf nodes.
    + leaf_symbol: String
    // First visible row index (auto-adjusted during `render()`).
    + offset: uint
    // Top-level root nodes.
    + roots: Array[TreeNode]
    // Index of the currently selected visible row.
    + selected: uint
    // Base style for unselected nodes.
    + style: Style

    // Recursively collapses every branch node in the tree.
    + fn collapse_all() void
    // Collapses the selected branch node.
    + fn collapse_selected() void
    // Recursively expands every branch node in the tree.
    + fn expand_all() void
    // Expands the selected branch node.
    + fn expand_selected() void
    // Handles `Up`/`Down`/`Home`/`End` navigation, `Right` (expand), `Left` (collapse), and `Enter`/`Space` (toggle). Returns `true` if handled.
    + fn handle_key(ev: KeyEvent) bool
    // Creates a `TreeView` from top-level `roots`.
    + static fn new(roots: Array[TreeNode]) TreeView
    // Renders visible tree rows into `buf`.
    + fn render(area: Rect, buf: Buffer) void
    // Sets the selected visible row index (clamped to bounds).
    + fn select(index: uint) void
    // Selects the first visible row.
    + fn select_first() void
    // Selects the last visible row.
    + fn select_last() void
    // Moves selection down by one visible row.
    + fn select_next() void
    // Moves selection up by one visible row.
    + fn select_prev() void
    // Returns the currently selected `TreeNode`, or `null` if the tree is empty.
    + fn selected_node() ?TreeNode
    // Toggles the expanded state of the selected branch node.
    + fn toggle_selected() void
    // Returns the total number of currently visible rows (respecting expanded/collapsed branches).
    + fn visible_count() uint
}
```

### TreeView

Collapsible hierarchical tree view widget with keyboard navigation, expand/collapse toggles,
selection highlighting, and automatic viewport scrolling.

#### block

Optional surrounding `Block`.

#### collapsed_symbol

Prefix glyph shown before collapsed branch nodes.

#### expanded_symbol

Prefix glyph shown before expanded branch nodes.

#### highlight_style

Style for the selected row.

#### highlight_symbol

Prefix rendered before the selected row.

#### indent

Spaces per nesting level (default `2`).

#### leaf_symbol

Prefix glyph shown before leaf nodes.

#### offset

First visible row index (auto-adjusted during `render()`).

#### roots

Top-level root nodes.

#### selected

Index of the currently selected visible row.

#### style

Base style for unselected nodes.

#### collapse_all

Recursively collapses every branch node in the tree.

#### collapse_selected

Collapses the selected branch node.

#### expand_all

Recursively expands every branch node in the tree.

#### expand_selected

Expands the selected branch node.

#### handle_key

Handles `Up`/`Down`/`Home`/`End` navigation, `Right` (expand), `Left` (collapse),
and `Enter`/`Space` (toggle). Returns `true` if handled.

#### new

Creates a `TreeView` from top-level `roots`.

#### render

Renders visible tree rows into `buf`.

#### select

Sets the selected visible row index (clamped to bounds).

#### select_first

Selects the first visible row.

#### select_last

Selects the last visible row.

#### select_next

Moves selection down by one visible row.

#### select_prev

Moves selection up by one visible row.

#### selected_node

Returns the currently selected `TreeNode`, or `null` if the tree is empty.

#### toggle_selected

Toggles the expanded state of the selected branch node.

#### visible_count

Returns the total number of currently visible rows (respecting expanded/collapsed branches).

```js
// Thrown by terminal operations when raw mode, terminal queries, or I/O fail.
+ union TuiError {
    not_a_tty(String)
    terminal_init(String)
    io_error(String)
    unsupported(String)

    + get message: String
    + fn to_string() String
}
```

### TuiError

Thrown by terminal operations when raw mode, terminal queries, or I/O fail.

- `not_a_tty(message)`: the file descriptor is not connected to a terminal.
- `terminal_init(message)`: setting up or restoring raw mode failed.
- `io_error(message)`: reading from or writing to the terminal failed.
- `unsupported(message)`: the operation is not supported on this platform.

```js
// Interface implemented by all renderable UI components.
+ interface Widget {
    // Draws this widget into `buf` within the bounding rectangle `area`.
    + fn render(area: Rect, buf: Buffer) void
}
```

### Widget

Interface implemented by all renderable UI components.

#### render

Draws this widget into `buf` within the bounding rectangle `area`.
