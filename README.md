# valk-tui

Pure-Valk terminal UI library built on top of stdlib `valk.ansi` — with cross-platform raw mode, ANSI/xterm/kitty input & focus parsing, inline and fullscreen viewports, DEC 2026 flicker-free double-buffered diffed rendering, color profile downgrading, rich-text `Span`/`Line` styling, a zero-alloc flex & 2D grid layout engine, a full widget & charting suite, built-in themes, and deterministic headless `TestTerminal` / `TestBackend` snapshot testing.

**[Step-by-Step Guide & Visual Widget Gallery (GitHub Pages)](https://0xlorenz.github.io/valk-tui/)**

![valk-tui dashboard preview](site/images/tutorial-06-complete.svg)

Requires Valk 0.12.0 or newer.

## Install

```
vman install github.com/0xlorenz/valk-tui
```

## Quick start

```rust
use tui

class MyApp is tui.App {
    items: tui.List
    progress: tui.Gauge

    static fn new() MyApp {
        return MyApp {
            items: tui.List {
                items: Array[String]{ "Overview", "Metrics", "Logs" }
                selected: 0
                block: tui.Block { title: " Menu ", borders: .rounded }
            }
            progress: tui.Gauge.percent(65)
        }
    }

    + fn update(event: tui.Event) bool {
        let key = event.as_key()
        if isset(key) {
            if key.is_char("q") || key.is_ctrl('c') : return false
            if key.key == .down : this.items.select_next()
            if key.key == .up : this.items.select_prev()
        }
        return true
    }

    + fn view(frame: tui.Frame) {
        let chunks = tui.Layout.vertical(Array[tui.Constraint]{
            tui.Constraint.fill(1),
            tui.Constraint.fixed(3)
        }).split(frame.area)

        frame.render(this.items, chunks[0])
        this.progress.block = tui.Block { title: " Progress ", borders: .plain }
        frame.render(this.progress, chunks[1])
    }
}

fn main() {
    let term = tui.Terminal.stdio()
    let app = MyApp.new()
    tui.run_app(term, app) ! panic(E.message)
}
```

## Features

- **Terminal Control (`terminal.valk`)**:
  - Cross-platform raw mode setup and restoration (`termios` + `ioctl(TIOCGWINSZ)` + `SIGWINCH` save/restore on Linux/macOS; Win32 virtual terminal console APIs with resize polling and rollback on Windows).
  - `EINTR`-safe I/O and clean EOF/hangup termination (`TuiError.io_error`).
  - Fullscreen alternate screen (`?1049h/l`) and scrollback-preserving **inline viewport** mode (`Terminal.inline()`), DEC Mode 2026 synchronized output (`?2026h/l`), focus events (`?1004h/l`), Kitty keyboard protocol (`>flags u` / `<u`), SGR 1006 mouse tracking (click/drag/scroll + optional `?1003h` hover motion), bracketed paste (`?2004h/l`), OSC 2 window titles (`set_title()`), OSC 52 clipboard copy (`set_clipboard()`), DECSCUSR cursor shapes (`set_cursor_shape()`), `bell()`, `suspend()` / `resume()`, and idempotent `close()` cleanup compatible with `defer`.
  - Pluggable `Backend` interface with `AnsiBackend` (real TTY), `TestBackend` (`MockBackend` alias), and `TestTerminal` snapshot test harness.
- **Input Event Parser (`event.valk`)**:
  - Incremental `EventParser` decoding UTF-8 text, control combinations, Alt/Super modifiers, arrows, Home/End/PageUp/PageDown/Insert/Delete, F1–F12, CSI modifier parameters, Kitty keyboard protocol (Shift+Tab, keypad/PUA functional keys, `:3` key-release filtering), strict SGR 1006 mouse events (down/up/drag/move/scroll), focus gained/lost (`ESC[I`/`ESC[O`), and bracketed paste.
  - Safely skips OSC (`ESC]`), DCS (`ESC P`), APC (`ESC _`), PM, and SOS terminal responses without leaking payload bytes as keystrokes.
  - Built-in DoS limits (`max_buffer_bytes`, `max_csi_len`, `max_osc_len`, `max_paste_bytes`) and overflow-safe parameter parsing.
  - Typed `Event` union (`KeyEvent | MouseEvent | ResizeEvent | PasteEvent | TickEvent | FocusEvent`).
- **Colors, Styles & Rich Text (`style.valk`, `text.valk`)**:
  - `Color` (default, 16 ANSI, 256-color palette, 24-bit RGB, `Color.from_hex()`) and `Style` (fg, bg, bold, dim, italic, underline, blink, reverse, hidden, strikethrough) with stack-buffered zero-alloc SGR emission (`write_sgr_in`, `write_sgr_diff_in`, `write_sgr_into`).
  - `ColorProfile` (`no_color`, `ansi16`, `ansi256`, `truecolor`) with environment detection (`NO_COLOR`, `COLORTERM`, `TERM`) and automatic color downgrading.
  - Multi-style rich text via `Span` and `Line` with `Buffer.set_span()`, `Buffer.set_line()`, `Buffer.set_line_clipped()`, and `Buffer.set_line_scrolled()`.
- **Cell Buffer & Diffed Renderer (`buffer.valk`)**:
  - `Buffer` with bounds clipping, `@shared` Unicode width tables, full grapheme clustering (combining marks, CJK wide chars, VS16 emoji promotion, skin-tone modifiers, ZWJ sequences, regional indicator flags), saturating geometry arithmetic, and automatic C0/ESC/DEL/C1 control-byte sanitization.
  - O(1) double-buffered `Terminal.draw()` (accepting zero-alloc `local fn` render hooks) that flushes only changed cells in a single write, fast-paths `ByteBuffer` writers, and performs a full clear on resize.
- **Layout Engine (`layout.valk`)**:
  - Overflow-safe horizontal and vertical `Layout` solver supporting `fixed`, `percent`, `ratio`, `min`, `max`, and weighted `fill` constraints with `Flex` (`start`, `center`, `end`, `space_between`, `space_around`), `gap`, `Margin`, 2D `Grid` layouts, and `Rect` helpers (`centered`, `centered_percent`, `union`, `clamp`, `offset`, `split_horizontal`, `split_vertical`).
- **Widgets, Charts, Themes & Event Loops (`widgets.valk`, `widgets_extra.valk`, `textarea.valk`, `canvas.valk`, `widgets_ui.valk`, `app.valk`)**:
  - `Block` (`none`, `plain`, `rounded`, `double`, `thick`, `dashed`, `ascii` borders, selective `BorderSides`, plain or rich `Line` top/bottom titles, padding).
  - `Paragraph` (plain text or styled `Line`s, indentation-preserving word wrapping, tab expansion, alignment, vertical & horizontal scrolling).
  - `List` (plain or rich `Line` items, selection, highlight style & symbol, auto-scrolling viewport).
  - `Table` (headers, sticky `footer`, `Constraint` column widths, per-column `Alignment`, zebra `alt_row_style`, row selection, scrolling).
  - `Gauge` / `ProgressBar` (smooth 1/8th Unicode block fill `▏▎▍▌▋▊▉█`, NaN-safe clamping, centered label) and `LineGauge` (compact 1-row progress rule).
  - `Tabs` (titles, divider, `select()`, active tab highlight, automatic overflow scrolling).
  - `TextInput` (UTF-8 single-line editor with selection, `Ctrl+U/K/W/Y` kill/yank, word navigation, password `mask`, `max_length`, placeholder, `validate()`, and sanitized key/paste handlers).
  - `TextArea` (full multiline UTF-8 editor with line numbers, vertical/horizontal scrolling, multiline selection, kill/yank, word navigation, read-only mode, and sanitized multiline paste).
  - `Canvas` & `BrailleGrid` (2×4 Braille, 1×2 half-block, dot, and block sub-cell drawing with lines, rects, circles, labels, and zero-alloc `paint_with` `local fn`) and `Chart` (multi-series line & scatter plots with auto-scaled axes, tick labels, and legend).
  - `Dialog` / `Modal` & `Confirm` (centered overlays with backdrop dimming, buttons, and keyboard shortcuts), `TreeView` (`TreeNode` collapsible hierarchical tree), `StatusBar` & `KeyHints`, `Toast` & `ToastManager` (timed/sticky corner notification overlays).
  - `Clear`, `Scrollbar` (vertical/horizontal proportional thumb), `Spinner` / `Throbber` (`dots`, `line`, `arc`, `bounce`, `circle`), `Divider`, `Sparkline` (`▁▂▃▄▅▆▇█`), and `BarChart`.
  - `Theme` presets (`ansi_default`, `dark`, `light`, `nord`, `dracula`, `tokyo_night`, `catppuccin_mocha`, `high_contrast`).
  - `App` interface (`run_app()`) and zero-alloc closure-based `run_loop()` (`local fn` hooks) with tick intervals, inline viewport option, event batching, and consecutive `ResizeEvent` coalescing.

## Ergonomic vs. High-Performance Zero-Copy APIs

`valk-tui` provides both ergonomic high-level helpers and allocation-free / buffer-reusing APIs (both equally bounds-checked and safe):

| Task | Simple / Ergonomic API | High-Performance / Zero-Copy API |
| :--- | :--- | :--- |
| UTF-8 decoding & width | `utf8_decode_at(s, off)`, `string_width(s)`, `utf8_encode(cp)` | `utf8_decode_bytes(slice, off)`, `bytes_width(slice)`, `utf8_encode_in(cp, out)` |
| Writing to `Buffer` | `buf.set_string(x, y, s, style)` | `buf.set_bytes(x, y, slice, style)`, `buf.set_bytes_clipped(...)` |
| Extracting row text | `buf.row_text(y)`, `buf.to_plain_string()` | `buf.write_row_text(y, out_buf)` |
| ANSI SGR / diff output | `style.to_sgr()`, `buf.diff_to_ansi(prev, out)` | `style.write_sgr_in(slice)`, `style.write_sgr_into(writer)`, `buf.diff_to_ansi_for_into(prev, writer, profile)` |
| Layout splitting | `layout.split(area)` | `layout.split_into(area, reusable_rects)` |
| Event parsing | `EventParser.parse_string(s)` | `parser.parse_into(bytes, reusable_events)` |

## Headless testing

Use `TestBackend` to test layouts, widgets, diff output, chunked input streams, and full `App` loops deterministically without a TTY:

```rust
let backend = tui.TestBackend.new(40, 10)
backend.push_input("\x1b[B") // Down arrow
let term = tui.Terminal.new(backend)
term.draw(fn(f: tui.Frame) {
    f.render(tui.Paragraph.new("Hello, Valk!"), f.area)
}) ! panic(E.message)
assert(term.buffer.row_text(0).starts_with("Hello, Valk!"))
```

## Example

Run the included dashboard demo (pass `--demo` for a headless snapshot):

```
valk build ./example -o ./debug/example && ./debug/example --demo
```

Or run interactively in a terminal with `make example`.

## API documentation

Generated API reference is available in [docs/api.md](docs/api.md) and [docs/api-full.md](docs/api-full.md).

## Development

`make test` runs the test suite, `make lint` runs the linter with `--deny-warnings`, `make example` builds and runs the example, `make docs` regenerates the API documentation, `make site-images` regenerates all tutorial & gallery SVG screenshots headlessly from `tools/site_gen`, and `make site-serve` previews the GitHub Pages site locally at `http://localhost:8000`.

## License

[MIT](LICENSE).
