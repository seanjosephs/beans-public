# Changelog

All notable public releases of `beans` for macOS are documented here.

## v0.1.0 (2026-12-20)

First public release of `beans` for macOS 13.0+ (Apple Silicon, `arm64`).

### Included
- **Liquid desktop companion**: lives across your real macOS windows (edge peeking, titlebar perching, diagonal/edge liquid surges, tag dashes, fling physics with `"wheee!"`, and GPU-accelerated live underwater refraction).
- **Split-flap `game board`**: 12h/24h clock with lowercase `am`/`pm`, bare stopwatch countdown timer, bare `50m` tomato Pomodoro button, `done` and `tag` counters, 6 finishes (`obsidian`, `braun cream`, `walnut brass`, `sage`, `cobalt steel`, `frosted glass`), regular/large scale, wordless 3-icon pull-down drawer, and digit-heist mechanic.
- **`future me's checklist`**: narrow floating card with scroll-fade footer, copy day, and export options.
- **Expanding box-breathing meditation**: starts with a really small `beans` above the prompt card and runs an endless `4s in / 4s hold / 4s out / 4s hold` cycle. `beans` grows only during each 4-second inhale across 6 cycles with soft jellybean inhale/exhale sounds, gently parting visible windows and restoring them on click anywhere or `Esc`.
- **Oversized glyph-first menu bar tray**: quick access to poke `beans`, box breathing, `future me's checklist`, `game board`, hush (`⇧⌘B`), preferences, and quit.
- **Interactive walkthrough & onboarding**: draggable click-through setup card for macOS permissions plus a hands-on intro tour.
- **Mixed-DPI multi-monitor stability**: `ScreenGeometryManager` keeps overlay geometry locked across mixed-DPI displays.
- **Single-instance lock**: relaunching `Beans.app` replaces any older instance cleanly.
- **Packaging**: Developer ID Application signed (`6YJMPSZG4W`), not yet Apple-notarized (see [INSTALL.md](./INSTALL.md)).
