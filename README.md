# LockiePal

A floating dot-matrix, CRT, and LCD desk clock + Windows screensaver with a curious desktop companion, Pomodoro timer, media controls, synced lyrics, and render-folder watcher.

**[Try all skins live & download at mooda.studio/lockiepal](https://mooda.studio/lockiepal)**

---

## Download (Windows 10 / 11)

Grab the latest portable package from **[GitHub Releases (v1.4.0)](https://github.com/muhammaddwd21/lockiepal/releases/tag/v1.4.0)**:

- Portable `.zip` (~500 KB) — no installer, no background bloat.
- Includes **`LockiePal.exe`** (floating desk clock + launcher), **`LockiePal.scr`** (native Windows screensaver), and **7 free skins**:
  - 6 built-in skins: **Capsule Amber**, **Capsule Teal**, **Capsule Red**, **VFD Night**, **Pocket Olive**, **Nixie Dusk**
  - 1 bundled image skin: **Retro Wood**

---

## Quick Install & Windows SmartScreen Note

1. **Extract** `LockiePal-v1.4.0-Windows.zip` to any folder (for example `C:\Tools\LockiePal`).
2. **Double-click `LockiePal.exe`** to open the launcher, pick a skin, and press **Start**.
   - **Windows SmartScreen:** Because LockiePal is an independent free utility compiled without a paid code-signing certificate, Windows Defender SmartScreen may show *"Windows protected your PC"*. Click **More info → Run anyway**. You can verify the `.zip` against the SHA-256 checksum posted on the Releases page.
3. **Optional Screensaver:** Right-click **`LockiePal.scr`** → **Install** to use LockiePal as your Windows screensaver.
4. **Autostart:** Run `LockiePal.exe /run` to launch the clock directly without showing the launcher window.

---

## Hardware Controls

Every button and knob on the capsule works directly on your desktop:

| Control | Action |
| --- | --- |
| **Left button** | Toggle synced lyrics on/off (or return to clock from Pomodoro) |
| **Middle button** | Start / show Pomodoro focus session |
| **Right button** | Pause / resume Pomodoro |
| **Left knob** | Play / pause media |
| **Right knob** | Next track (`Shift + Click` for previous track) |
| **Screen click** | Wake Pal (or trigger custom click image on supported skins) |
| **Bottom bar** | Stacked progress for song playback, Pomodoro, and render-folder watcher |

---

## Custom Skins

LockiePal supports three display engines (`dots`, `crt`, and `lcd`) driven by a simple folder containing `skin.ini` and optional `348×156` PNGs.

- **Install a skin:** Open **Settings → Import skin** and select any `.zip` skin archive.
- **Make your own skin:** Read **[SKIN_GUIDE.md](./SKIN_GUIDE.md)** — you are free to share or sell your own original skins.
- **Add-on Skin Packs:** Explore *CRT Pack*, *Neutral CRT Pack*, *Retro Console Pack*, and *Field Pager* live at **[mooda.studio/lockiepal](https://mooda.studio/lockiepal)**.

---

## Credits & Contact

- Synced lyrics powered by **[LRCLIB](https://lrclib.net)** (free, no API key required; lyrics in LockiePal remain free).
- Built by **Muhammad Daud Abdulaziz** — [mooda.studio](https://mooda.studio) · `daud@mooda.studio`
