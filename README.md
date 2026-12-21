# Startpage

A single-file, zero-dependency, fully customizable mobile startpage designed for Vivaldi on Android (also works on desktop). OLED pitch-black (`#000000`) background, crisp white text, and a completely free-form draggable/resizable widget canvas.

## Preview

<p align="center">
  <img width="250" alt="Startpage Home" src="https://github.com/user-attachments/assets/83e22e5e-9192-4159-9298-80c67f44a3dd" />
  <img width="250" alt="Startpage Customize Menu" src="https://github.com/user-attachments/assets/b1826c80-e067-4629-b22d-83ce3b34e079" />
</p>

## Features

### Canvas & Layout
- **Drag & Resize Anything**: Long-press (500 ms) any widget to enter edit mode. Drag it anywhere or resize from the bottom-right corner.
- **Alignment Buttons**: While in edit mode, use the top bar to snap the widget horizontally (`⇔`), vertically (`⇕`), or center both (`⊙`).
- **Snap-to-Grid**: Optional 5px / 10px / 20px grid snapping while dragging.
- **Visibility Toggles**: Enable or disable every widget individually from Settings.
- **Reset Layout**: One-tap reset of all widget positions and sizes without losing your data.

### Widgets (14 Included)
1. **Clock** — Live time with custom timezone, 12h/24h toggle, show/hide seconds, adjustable font size.
2. **Date** — 4 formats (long, short, DD/MM/YYYY, MM/DD/YYYY), respects clock timezone.
3. **Search Bar** — Google, DuckDuckGo, Brave, Perplexity, or custom URL (`%s` query placeholder). Supports bang shortcuts: `!yt `, `!r `, `!g `, `!ddg `.
4. **Quick Links** — Auto-fetches site favicons, fallback to letter avatars. Adjustable icon size, gap, and column count (auto or 1–6).
5. **Bookmarks** — Clean list of title + domain with adjustable font size.
6. **Quote Rotator** — 24 built-in Stoic/philosophical quotes. Auto-rotates with shuffle, manual tap to advance, custom interval. Optional **auto-fetch online** from Quotable, ZenQuotes, Stoic Quotes, or a custom JSON URL (with automatic fallback to local quotes if offline/CORS blocked).
7. **Notes** — Persistent scratchpad saved automatically to `localStorage`.
8. **To-Do List** — Add, check off, and delete tasks. Saved automatically.
9. **Custom HTML** — Inject your own HTML inside a widget (scripts stripped for safety).
10. **Greeting** — Time-aware greeting ("Good morning, Alex") with optional name.
11. **World Clock** — Track multiple timezones simultaneously.
12. **Battery** — Live percentage + charging indicator (via Battery API).
13. **Countdown** — Live timer to a target date/time with custom completion label.
14. **Photo** — Upload a local image (Base64) or use a URL, with Cover/Contain fit.

### Visual Customization
- **Wallpaper**: Upload local image (saved as Base64 in `localStorage`) + Dim, Blur, and Brightness sliders.
- **Global Appearance**: Text color picker, 4 font families (System, Rounded, Serif, Mono), widget background opacity, corner radius, and backdrop blur.
- **Custom CSS**: Live CSS injection box for advanced styling.
- **Haptics**: Optional vibration feedback on long-press and alignment.

### Data & Backup
- Everything saves automatically to `localStorage` (settings, links, bookmarks, quotes, todos, notes, wallpaper).
- **Export JSON** / **Import JSON** / **Copy Backup to Clipboard** for full configuration backup into Vivaldi Notes or anywhere else.

## How It Works

- **100% Single File**: All HTML, CSS, and vanilla JavaScript are embedded in `index.html`. Zero external frameworks, zero dependencies.
- **100dvh Layout**: Uses dynamic viewport height (`100dvh`) so Vivaldi's bottom address bar never cuts off content or causes scrolling.
- **Pointer Events**: Unified touch + mouse dragging and resizing via `pointerdown` / `pointermove` / `pointerup`.
- **Long-Press Edit Mode**: Prevents accidental drags/resizes while scrolling or tapping. Handles are hidden until you hold a widget for 500 ms.
- **Offline First**: All widgets and local quotes work with zero internet. Online quote fetching is strictly optional and fails gracefully back to local quotes.
- **Storage**: Uses a single `localStorage` key (`startpage_v4`) storing the entire config JSON.

## Usage

1. Open `index.html` in Vivaldi on Android, or host it via GitHub Pages.
2. Set it as your homepage/startpage in Vivaldi settings.
3. Tap the gear icon (`⚙️`) in the top-right to customize everything.
4. Long-press any widget to drag, resize, or align it.
5. Use Settings → Backup to export your config before switching devices.

## License & AI Disclosure

This project was substantially created with the assistance of AI tools and reviewed/refined by the author.

**Personal, non-commercial use only.** You may view, use, and modify this for yourself, but you must credit the original author, may not claim it as your own work, and must preserve the AI disclosure. See [LICENSE](./LICENSE) for full terms.

**Contributions welcome** — bug fixes and improvements credited by name. Contact: `toxichre@hotmail.com`
