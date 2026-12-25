# valk-tui

Build fast, interactive terminal UIs in pure Valk — layouts, widgets, charts, themes, and headless testing with zero external dependencies.

**[Documentation](https://0xlorenz.github.io/valk-tui/) · [Step-by-Step Guide](https://0xlorenz.github.io/valk-tui/tutorial.html) · [Widget Gallery](https://0xlorenz.github.io/valk-tui/gallery.html) · [API Reference](docs/api.md)**

![valk-tui dashboard preview](site/images/tutorial-06-complete.svg)

## Install

Requires Valk 0.12.0 or newer.

```sh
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

Want to build a full dashboard from scratch? Follow the **[Step-by-Step Guide](https://0xlorenz.github.io/valk-tui/tutorial.html)**.

## Highlights

- **Flicker-free rendering** — Double-buffered diffed output, DEC 2026 synchronized frames, full Unicode/emoji grapheme widths, and automatic truecolor / 256 / 16-color downgrading.
- **Flexible layouts** — Constraint-based horizontal/vertical `Layout` (`fixed`, `percent`, `ratio`, `min`, `max`, weighted `fill`, `Flex`) and 2D `Grid`.
- **Batteries-included widgets** — `Block`, `Paragraph`, `List`, `Table`, `Tabs`, `TextInput`, `TextArea`, `TreeView`, `Gauge`, `LineGauge`, `Sparkline`, `BarChart`, Braille `Chart` & `Canvas`, `Dialog`/`Confirm`, `Toast`, `Spinner`, `Scrollbar`, `Divider`, and `StatusBar`. See the **[Widget Gallery](https://0xlorenz.github.io/valk-tui/gallery.html)**.
- **8 built-in themes** — `catppuccin_mocha`, `tokyo_night`, `dracula`, `nord`, `dark`, `light`, `ansi_default`, and `high_contrast`.
- **Modern terminal I/O** — Cross-platform raw mode (Linux, macOS, Windows), fullscreen & inline viewports, Kitty keyboard protocol, SGR 1006 mouse, focus events, bracketed paste, and OSC 52 clipboard.
- **Headless testing** — Test layouts, input handling, and full `App` loops deterministically in CI without a TTY via `TestBackend`.

## Headless testing

```rust
let backend = tui.TestBackend.new(40, 10)
backend.push_input("\x1b[B") // Down arrow
let term = tui.Terminal.new(backend)

term.draw(fn(f: tui.Frame) {
    f.render(tui.Paragraph.new("Hello, Valk!"), f.area)
}) ! panic(E.message)

assert(term.buffer.row_text(0).starts_with("Hello, Valk!"))
```

<details>
<summary><strong>Ergonomic vs. zero-copy APIs</strong></summary>

`valk-tui` offers both ergonomic helpers and allocation-free, buffer-reusing APIs:

| Task | Ergonomic API | Zero-Copy API |
| :--- | :--- | :--- |
| UTF-8 & width | `utf8_decode_at(s, off)`, `string_width(s)`, `utf8_encode(cp)` | `utf8_decode_bytes(slice, off)`, `bytes_width(slice)`, `utf8_encode_in(cp, out)` |
| Buffer writes | `buf.set_string(x, y, s, style)` | `buf.set_bytes(x, y, slice, style)`, `buf.set_bytes_clipped(...)` |
| Row text | `buf.row_text(y)`, `buf.to_plain_string()` | `buf.write_row_text(y, out_buf)` |
| ANSI SGR / diff | `style.to_sgr()`, `buf.diff_to_ansi(prev, out)` | `style.write_sgr_in(slice)`, `style.write_sgr_into(writer)`, `buf.diff_to_ansi_for_into(...)` |
| Layout splitting | `layout.split(area)` | `layout.split_into(area, reusable_rects)` |
| Event parsing | `EventParser.parse_string(s)` | `parser.parse_into(bytes, reusable_events)` |

</details>

## Run the included demo

```sh
make example
```

Or render a headless snapshot without a TTY:

```sh
valk build ./example -o ./debug/example && ./debug/example --demo
```

## Development

```sh
make test         # Run the test suite
make lint         # Lint with --deny-warnings
make docs         # Regenerate docs/api.md and docs/api-full.md
make site-images  # Regenerate tutorial & gallery SVG screenshots
make site-serve   # Preview docs locally at http://localhost:8000
```

## License

[MIT](LICENSE).
