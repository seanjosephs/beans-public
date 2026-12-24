# Installing `beans` on macOS

## System Requirements

- macOS 13.0 (Ventura) or newer
- Apple Silicon Mac (`arm64`: M1, M2, M3, M4 or later)

## Install Steps

1. Download [`Beans-for-Mac.zip`](https://github.com/seanjosephs/beans-public/releases/download/v0.1.0/Beans-for-Mac.zip) (includes the installer and `Read Me First.pdf`) or [`Beans_0.1.0_aarch64.dmg`](https://github.com/seanjosephs/beans-public/releases/latest/download/Beans_0.1.0_aarch64.dmg).
2. Double-click the DMG to mount it, then drag **Beans.app** into your **Applications** folder.
3. Eject the mounted DMG and launch **Beans.app** from Applications (or Spotlight).

## First-Open Confirmation on macOS

Because `beans` is distributed directly outside the Mac App Store, macOS asks once to confirm opening it:

- Open **Beans** from **Applications**. If macOS says **"Beans Not Opened"**, click **Done** (not Move to Trash), then open **System Settings -> Privacy & Security**, scroll down, and click **Open Anyway** next to Beans.
- On macOS 13 or 14: Control-click (or right-click) **Beans** in **Applications**, choose **Open**, and click **Open** in the dialog.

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
