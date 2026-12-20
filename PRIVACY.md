# Privacy

`beans` is **100% local and offline**.

- Zero accounts or sign-ins
- Zero analytics, crash reporting, or telemetry
- Zero cloud sync or external network requests

## Where Your Data Lives

Your `future me's checklist` items, `tag` counts, and preferences live locally on your Mac at:

```text
~/Library/Application Support/Beans/state.json
```

Deleting that folder removes everything `beans` has stored.

## Why macOS Permissions Are Requested

1. **Accessibility**: used strictly locally to read open window positions/sizes so `beans` can perch on titlebars, nudge windows out of the way, and gently part them during box-breathing meditation (then restore them when you stop).
2. **Screen Recording**: used strictly locally in GPU memory via `ScreenCaptureKit` to sample pixels directly beneath `beans` for the live underwater liquid refraction effect. Nothing is ever recorded to disk, saved as screenshots, or transmitted anywhere.

You can turn either permission off anytime in **System Settings -> Privacy & Security**; `beans` will continue working with those visual/physics effects disabled.
