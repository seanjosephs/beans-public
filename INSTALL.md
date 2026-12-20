# Installing `beans` on macOS

## System Requirements

- macOS 13.0 (Ventura) or newer
- Apple Silicon Mac (`arm64`: M1, M2, M3, M4 or later)

## Install Steps

1. Download [`Beans_0.1.0_aarch64.dmg`](https://github.com/seanjosephs/beans-public/releases/latest/download/Beans_0.1.0_aarch64.dmg).
2. Double-click the DMG to mount it, then drag **Beans.app** into your **Applications** folder.
3. Eject the mounted DMG and launch **Beans.app** from Applications (or Spotlight).

## First-Open Gatekeeper Note (`v0.1.0`)

`v0.1.0` is signed with a **Developer ID Application** certificate (`SEAN DUGGAN JOSEPHS`, Team ID `6YJMPSZG4W`), and is **not yet Apple-notarized**. Because of that, macOS may show a Gatekeeper confirmation dialog the first time you open it:

- Right-click (or Control-click) **Beans.app** in **Applications** and choose **Open**, then click **Open** in the dialog.
- If macOS blocks launch directly, open **System Settings -> Privacy & Security**, scroll down to the `Beans.app` notice, and click **Open Anyway**.

## First-Launch Permissions

On first launch, `beans` shows a small, draggable setup card (the rest of your desktop stays clickable). Both switches are 100% local and never send data off your Mac:

1. **Accessibility** (window nudging & titlebar perching): lets `beans` spring-slide visible windows aside, perch on titlebars, and part windows gently during box-breathing resets.
2. **Screen Recording** (liquid desktop refraction): lets `beans` ripple and refract the live desktop pixels directly beneath his body.

If you replace `Beans.app` with a newer build and macOS still treats a permission as stale, toggle it off and back on inside System Settings so macOS refreshes the signature.

## Verify Your Download (Optional)

From the folder where you saved `Beans_0.1.0_aarch64.dmg` and `SHA256SUMS.txt`:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

## Updating

1. Quit `beans` from the menu bar icon (`abandon beans?`).
2. Download the latest DMG and drag the new **Beans.app** into **Applications**, replacing the previous copy.
3. Launch **Beans.app**. Your local history in `~/Library/Application Support/Beans/state.json` is preserved automatically.

## Uninstalling

1. Quit `beans` from the menu bar icon.
2. Delete the app:
   ```bash
   rm -rf /Applications/Beans.app
   ```
3. Optional: remove your local saved state and preferences:
   ```bash
   rm -rf ~/Library/Application\ Support/Beans
   ```
