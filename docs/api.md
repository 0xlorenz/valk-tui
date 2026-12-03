
# Documentation

Namespaces: [main](#main)

---

# main

## Aliases for 'main'

```js
alias ProgressBar for Gauge
```

## Enums for 'main'

```js
// Horizontal text alignment used by `Block` titles, `Paragraph` lines, `Table` columns, and `Divider`.
+ enum Alignment { left, center, right }
// Box-drawing border style for a `Block`.
+ enum BorderType { none, plain, rounded, double, thick }
// The representation of a terminal color.
+ enum ColorKind { reset, ansi, indexed, rgb }
// Terminal color capability level used for automatic color downgrading.
+ enum ColorProfile { no_color, ansi16, ansi256, truecolor }
// Kind of sizing rule for a `Constraint`.
+ enum ConstraintKind { fixed, percent, min, max, fill }
// Hardware terminal cursor shape (DECSCUSR `CSI Ps SP q`).
+ enum CursorShape { default_shape, blinking_block, steady_block, blinking_underline, steady_underline, blinking_bar, steady_bar }
// Axis along which a `Layout` splits an area.
+ enum Direction { horizontal, vertical }
// Logical key codes produced by the terminal input parser.
+ enum Key { char, enter, tab, backtab, backspace, delete, esc, up, down, left, right, home, end, page_up, page_down, insert, f1, f2, f3, f4, f5, f6, f7, f8, f9, f10, f11, f12, unknown }
// Mouse button associated with a `MouseEvent`.
+ enum MouseButton { left, middle, right, none }
// Kind of mouse action in a `MouseEvent`.
+ enum MouseKind { down, up, drag, move, scroll_up, scroll_down }
```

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

```js
// Elm/MVC-style application interface driven by `run_app()`.
+ interface App {
    // Processes an incoming `Event` (key, mouse, resize, paste, or tick).
    + fn update(event: Event) bool
    // Draws the current application state into `frame`.
    + fn view(frame: Frame) void
}
```

```js
// Configuration options for `run_app()`.
+ class AppOptions {
    // Whether `run_app()` should enter raw mode, alternate screen, hide cursor, and restore everything automatically on exit. Set to `false` for custom or headless setups.
    + manage_terminal: bool
    // Maximum number of immediately queued events drained in a single batch before redrawing (coalesces rapid key repeat, mouse drag, and resize bursts; `1` disables batching).
    + max_batch_events: uint
    // Maximum number of loop iterations (`0` means unlimited; useful for bounded headless tests).
    + max_iterations: uint
    // Whether to enable SGR 1006 mouse tracking when `manage_terminal` is true.
    + mouse: bool
    // Tick interval in milliseconds (`0` disables periodic `TickEvent`s).
    + tick_ms: uint
}
```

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
    + static fn from_hex(hex: String) ?Color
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

```js
// Sizing constraint for a single child slot in a `Layout`.
+ struct Constraint {
    // Constraint kind.
    + kind: ConstraintKind
    // Numeric parameter (cells, percentage, or fill weight).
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
}
```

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

```js
// A terminal input or lifecycle event.
+ union Event : KeyEvent | MouseEvent | PasteEvent | ResizeEvent | TickEvent {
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
    // Returns whether this is a plain character press matching `s` without Ctrl or Alt.
    + fn is_char(s: String) bool
    // Returns whether this is a Ctrl+character press matching `ch` (e.g. `'c'`).
    + fn is_ctrl(ch: u8) bool
}
```

```js
// Splits a `Rect` horizontally or vertically according to `Constraint`s, optional `gap`, and `margin`.
+ class Layout {
    // Sizing constraints for each resulting slot.
    + constraints: Array[Constraint]
    // Split axis (`horizontal` or `vertical`).
    + direction: Direction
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
    // Sets the gap in cells between adjacent slots and returns `this`.
    + fn with_gap(gap: uint) Layout
    // Sets the outer margin and returns `this`.
    + fn with_margin(margin: Margin) Layout
    // Sets a uniform outer margin on all four sides and returns `this`.
    + fn with_margin_all(n: uint) Layout
}
```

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

```js
// Modifier keys held during a keyboard or mouse event.
+ struct Modifiers {
    // Alt / Meta modifier.
    + alt: bool
    // Control modifier.
    + ctrl: bool
    // Shift modifier.
    + shift: bool

    // Returns whether two modifier sets are equal.
    + fn equals(other: Modifiers) bool
    // Returns whether no modifier keys are held.
    + fn is_empty() bool
    // Returns empty modifiers (all false).
    + static fn none() Modifiers
}
```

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

```js
// Emitted when text is pasted inside bracketed paste markers (`ESC[200~ ... ESC[201~`).
+ class PasteEvent {
    // Pasted UTF-8 text.
    + text: String
}
```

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
    // Returns the exclusive right edge (`x + width`, saturating on overflow).
    + fn right() uint
}
```

```js
// Emitted when the terminal dimensions change.
+ class ResizeEvent {
    // New height in rows.
    + height: uint
    // New width in columns.
    + width: uint
}
```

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

```js
// Visual attributes for a terminal cell: foreground, background, and text modifiers.
+ struct Style {
    // Background color.
    + bg: Color
    // Bold / increased intensity.
    + bold: bool
    // Dim / decreased intensity.
    + dim: bool
    // Foreground color.
    + fg: Color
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
    // Returns a copy with `bold` set.
    + fn with_bold(on: bool (true)) Style
    // Returns a copy with `dim` set.
    + fn with_dim(on: bool (true)) Style
    // Returns a copy with `fg` set to `color`.
    + fn with_fg(color: Color) Style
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
    // Streams the minimal ANSI SGR transition from `prev` to `this` into an `io.Writer`.
    + fn write_sgr_diff_into(prev: Style, out: Writer) void !io:IoError
    // Writes a full ANSI SGR sequence for this style downgraded to `profile` into `out`.
    + fn write_sgr_for(out: ByteBuffer, profile: ColorProfile) void
    // Streams a full ANSI SGR reset-and-apply sequence for this style into an `io.Writer`.
    + fn write_sgr_into(out: Writer) void !io:IoError
}
```

```js
// Tabular data widget with column headers, `Constraint` column widths, per-column alignment, row selection, and automatic vertical scrolling.
+ class Table is Widget {
    // Optional surrounding `Block`.
    + block: ?Block
    // Optional per-column horizontal alignment (defaults to `Alignment.left` for unspecified columns).
    + column_alignments: Array[Alignment]
    // Columns of spacing between adjacent table columns.
    + column_spacing: uint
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
    // Whether SGR 1006 mouse tracking is currently enabled.
    ~ mouse_enabled: bool
    // Whether bracketed paste mode is currently enabled.
    ~ paste_enabled: bool
    // Whether raw mode is currently enabled.
    ~ raw_mode: bool
    // Whether to wrap each non-empty `draw()` flush in DEC Mode 2026 synchronized output (`ESC[?2026h` ... `ESC[?2026l`) to prevent screen tearing/flicker.
    + synchronized_output: bool

    // Returns the last rendered `Buffer` (useful for inspecting output in tests).
    + get buffer: Buffer
    // Marks the terminal dirty so the next `draw()` clears the screen and performs a full redraw.
    + fn clear() void
    // Restores every terminal mode enabled on this instance (mouse, paste, cursor shape, cursor, alternate screen, style reset, and raw mode). Safe to call multiple times or in `defer`.
    + fn close() void
    // Disables bracketed paste mode (`ESC[?2004l`).
    + fn disable_bracketed_paste() void !TuiError
    // Disables SGR 1006 mouse tracking.
    + fn disable_mouse() void !TuiError
    // Disables DEC Mode 2026 synchronized output framing during `draw()`.
    + fn disable_synchronized_output() void
    // Renders one frame through `render_fn`, diffs against the previous frame, and flushes only the changed cells and minimal ANSI style transitions in a single write.
    + fn draw(render_fn: fn(Frame)()) void !TuiError
    // Enables bracketed paste mode (`ESC[?2004h`).
    + fn enable_bracketed_paste() void !TuiError
    // Enables SGR 1006 mouse press/release/drag/scroll reporting.
    + fn enable_mouse() void !TuiError
    // Enables DEC Mode 2026 synchronized output framing during `draw()`.
    + fn enable_synchronized_output() void
    // Switches to the alternate screen buffer (`ESC[?1049h`).
    + fn enter_alt_screen() void !TuiError
    // Enables raw mode on the backend.
    + fn enter_raw_mode() void !TuiError
    // Hides the hardware cursor (`ESC[?25l`).
    + fn hide_cursor() void !TuiError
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
    // Feeds a string of raw ANSI input bytes through the persistent `EventParser` and queues all complete decoded events. Supports chunked input across multiple calls.
    + fn push_input(raw: String) void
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

```js
// Editable single-line UTF-8 text input widget with cursor navigation, word navigation, horizontal scrolling, optional password masking, max length limit, placeholder text, and built-in key and paste handlers.
+ class TextInput is Widget {
    // Optional surrounding `Block`.
    + block: ?Block
    // Cursor position in Unicode codepoints (`0 .. char_count`).
    + cursor: uint
    // Style applied to the cursor cell when `focused` is true.
    + cursor_style: Style
    // Whether the input is focused and should display its cursor.
    + focused: bool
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
    // Base text style.
    + style: Style
    // Current UTF-8 text content.
    + value: String

    // Clears the text content and resets cursor and scroll to 0.
    + fn clear() void
    // Returns the screen coordinates `(x, y)` of the input cursor within `area`, suitable for `frame.set_cursor(pos.x, pos.y)`.
    + fn cursor_screen_pos(area: Rect) CursorPos
    // Handles a `KeyEvent` (typing, Backspace, Delete, Left/Right, Ctrl+Left/Ctrl+Right, Alt+B/Alt+F, Home/End, Ctrl+A/E/U/K/W).
    + fn handle_key(ev: KeyEvent) bool
    // Inserts pasted text at the cursor, collapsing CRLF/CR/LF/TAB into single spaces, stripping other control characters (including ESC), and respecting `max_length`.
    + fn handle_paste(ev: PasteEvent) void
    // Creates an empty `TextInput` with an optional `placeholder`.
    + static fn new(placeholder: String ("")) TextInput
    // Renders the input value (or masked characters / placeholder) and cursor highlight into `buf`.
    + fn render(area: Rect, buf: Buffer) void
    // Replaces the text content (clamped to `max_length` if set) and moves the cursor to the end.
    + fn set_value(text: String) void
}
```

```js
// Emitted periodically by `run_app` when a tick interval elapses.
+ class TickEvent {
    // Milliseconds elapsed since the previous tick.
    + elapsed_ms: uint
}
```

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

```js
// Interface implemented by all renderable UI components.
+ interface Widget {
    // Draws this widget into `buf` within the bounding rectangle `area`.
    + fn render(area: Rect, buf: Buffer) void
}
```
