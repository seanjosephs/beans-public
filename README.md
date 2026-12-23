<p align="center">
  <img src="assets/beans-icon.png" width="112" height="112" alt="beans app icon" />
</p>

<h1 align="center">beans</h1>

<p align="center">
  <strong>beans. focus, interrupted playfully.</strong><br />
  to-do lists can get fucked. beans is about that to-done type shit.
</p>

---

`beans` is a tiny, liquid macOS desktop companion that lives right on top of your real windows. He peeks out from behind apps, perches on titlebars, ripples the desktop pixels beneath him, plays tag across your monitors, celebrates the small real things you actually got done, and expands for endless box-breathing resets whenever you need one.

100% local and offline. No accounts, no cloud sync, no telemetry.

## Download (macOS Apple Silicon)

- **Website & Quick-Start Bundle (recommended):** [beans.andheresmysecret.com](https://beans.andheresmysecret.com) or [Download `Beans-for-Mac.zip`](https://github.com/seanjosephs/beans-public/releases/download/v0.1.0/Beans-for-Mac.zip) (includes the `.dmg` installer + `Read Me First.pdf`)
- **Standalone DMG:** [Download `Beans_0.1.0_aarch64.dmg`](https://github.com/seanjosephs/beans-public/releases/latest/download/Beans_0.1.0_aarch64.dmg)
- **Direct file in this repo:** [`Beans_0.1.0_aarch64.dmg`](./Beans_0.1.0_aarch64.dmg)
- **Checksums:** [`SHA256SUMS.txt`](./SHA256SUMS.txt)

Requires **macOS 13.0+** on **Apple Silicon (`arm64`)**.

Verify your download:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

## Quick Install

1. Open `Beans_0.1.0_aarch64.dmg` and drag **Beans.app** into **Applications**.
2. Because `beans` is downloaded directly outside the Mac App Store, macOS shows a one-time confirmation the first time you open it. If macOS says **"Beans Not Opened"**, click **Done**, then go to **System Settings -> Privacy & Security -> Open Anyway** (or on older macOS, Control-click **Beans** in **Applications** and choose **Open**).
3. Follow the guided first-launch card to enable **Accessibility** and **Screen Recording** so `beans` can physically interact with your windows and refract your desktop beneath him.

Full walkthrough, troubleshooting, and uninstall steps live in [INSTALL.md](./INSTALL.md).

## What `beans` Does

- **Lives on your real desktop**: peeks from screen edges and behind open windows, perches on titlebars, and pushes windows aside with spring physics.
- **Liquid refraction**: bends and ripples the live pixels directly under his body using GPU-accelerated refraction.
- **Split-flap `game board`**: 12h/24h clock, bare stopwatch countdown timer, `50m` tomato Pomodoro button, `done` and `tag` counters, 6 casing finishes (`obsidian`, `braun cream`, `walnut brass`, `sage`, `cobalt steel`, `frosted glass`), wordless 3-icon pull-down drawer, and an autonomous digit-heist mechanic.
- **`future me's checklist`**: click `beans` on an edge to spill the small real things you actually did (or tug a bubble into the pool). Review, scroll, copy your day, or export from the `done` counter.
- **Expanding box-breathing meditation**: starts with a really small `beans` above the prompt card, then runs an endless `4s in / 4s hold / 4s out / 4s hold` cycle. `beans` grows only during each 4-second inhale with soft inhale/exhale sounds, gently parting your open windows until you click anywhere or press `Esc`.
- **Global hush hotkey**: `⇧⌘B` hushes or wakes `beans` from anywhere.

## Supporting Docs

- [INSTALL.md](./INSTALL.md): first-open Gatekeeper steps, permissions, updates, uninstall
- [PRIVACY.md](./PRIVACY.md): local-only guarantee and why each macOS permission is requested
- [CHANGELOG.md](./CHANGELOG.md): `v0.1.0` release notes
- [SECURITY.md](./SECURITY.md): how to report issues or security concerns
- [LICENSE](./LICENSE): free personal binary use license (source remains private)
