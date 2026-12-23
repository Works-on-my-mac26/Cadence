# Cadence

> **Focus with intention — not just a countdown.**  
> Cadence is a distraction-free desktop focus timer for **Windows & macOS** that pairs intentional deep-work blocks with real OS/browser blocking, reflection tracking, and 100% private local analytics—with zero subscriptions or accounts required.

<p>
  <a href="https://github.com/Works-on-my-mac26/Cadence/releases/latest/download/Cadence-Setup-Latest.exe"><strong>Download for Windows (.exe)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Works-on-my-mac26/Cadence/releases/latest/download/Cadence-Latest.dmg"><strong>Download for macOS (.dmg)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Works-on-my-mac26/Cadence/releases">Browse All Versions</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Works-on-my-mac26/Cadence/issues/new/choose">Report an Issue</a>
</p>

---

## How to Install (New Users Guide)

> **Where are the installer files?** Installers are hosted under **Releases** (right sidebar → **Releases**, or the download links above), not inside the top file list.

### Windows 10 / 11
1. Click [**Download for Windows (.exe)**](https://github.com/Works-on-my-mac26/Cadence/releases/latest/download/Cadence-Setup-Latest.exe) *(or open **Releases** and download `Cadence-Setup-<version>.exe` for a specific version)*.
2. Double-click `Cadence-Setup-Latest.exe` to run the installer.
3. If **Windows Defender SmartScreen** says *"Windows protected your PC"*, click **More info** → **Run anyway** *(Cadence is an unsigned indie build; future updates install automatically in the background)*.
4. Finish the setup wizard and launch **Cadence**.

### macOS (Apple Silicon / Intel)
1. Download [**Cadence-Latest.dmg**](https://github.com/Works-on-my-mac26/Cadence/releases/latest/download/Cadence-Latest.dmg) from **Releases**.
2. Open the `.dmg` and drag **Cadence** into **Applications**.
3. On first launch, right-click **Cadence** → **Open** (or allow in **System Settings → Privacy & Security → Open Anyway**).

### Optional: Focus Shield Browser Extension (Blur Unallowed Tabs)

Cadence ships companion extensions for **all major browsers** so open tabs stay intact during Focus Mode while unallowed pages are cleanly blurred.

> **Where are the extension folders?**
> - **Windows:** `%LOCALAPPDATA%\Programs\Cadence\resources\extensions\`
> - **macOS:** `/Applications/Cadence.app/Contents/Resources/extensions/`

#### Chrome, Microsoft Edge, Brave, Opera, Vivaldi & Arc (Chromium MV3 — `cadence-shield`)
All Chromium-based browsers share the same `cadence-shield` extension folder:
1. Open the extensions page for your browser:
   - **Chrome:** `chrome://extensions`
   - **Microsoft Edge:** `edge://extensions`
   - **Brave:** `brave://extensions`
   - **Opera:** `opera://extensions`
   - **Vivaldi:** `vivaldi://extensions`
   - **Arc:** `arc://extensions`
2. Turn on **Developer mode** (top right) → click **Load unpacked**.
3. Select the **`cadence-shield`** folder inside `extensions/`:
   ```text
   %LOCALAPPDATA%\Programs\Cadence\resources\extensions\cadence-shield
   ```
   *(macOS: `/Applications/Cadence.app/Contents/Resources/extensions/cadence-shield`)*

#### Mozilla Firefox (`cadence-shield-firefox`)
1. Open `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on…**.
3. Select `manifest.json` inside the **`cadence-shield-firefox`** folder:
   ```text
   %LOCALAPPDATA%\Programs\Cadence\resources\extensions\cadence-shield-firefox\manifest.json
   ```
   *(Note: temporary add-ons reset when Firefox restarts unless installed via Firefox Developer Edition/Nightly with `xpinstall.signatures.required = false` or signed via Mozilla AMO.)*

#### Safari on macOS (`cadence-shield-safari`)
Safari requires an Xcode Web Extension wrapper instead of loading unpacked folders directly:
1. On macOS with **Xcode** installed, run:
   ```bash
   xcrun safari-web-extension-converter /Applications/Cadence.app/Contents/Resources/extensions/cadence-shield-safari --app-name "Cadence Focus Shield"
   ```
2. Build & run the generated Xcode target.
3. Enable **Cadence Focus Shield** in **Safari → Settings → Extensions**.

> *Note on legacy Internet Explorer:* IE is retired by Microsoft and does not support WebExtensions; use Microsoft Edge on Windows with `cadence-shield/`.

---

## Why Cadence Over Ordinary Pomodoro Apps?

Most timers just count down 25 minutes and ring a bell. **Cadence** handles the full deep-work loop:

- **Guided Breathing & Focus Sanctuary:** Ease into sessions with a coordinated **Breathe in / Breathe out** pulse (`0–4` breaths), fullscreen Sanctuary mode, session notes, and a floating Miniplayer.
- **Strict Focus Shield (Apps + Websites):** Two-level blocking keeps disallowed apps minimized and blurs distracted browser tabs without closing them—supporting domains (`youtube.com`), subpaths (`youtube.com/feed/downloads`), and exclusions (`!youtube.com/shorts`).
- **Today Schedule & Focus Log:** Clean full-width horizontal timeline blocks on your Focus workspace, plus an optional 3-pane Focus Log (`Settings → General → Show Focus Log tab`).
- **Reorderable Insights & Category Distribution:** Move analytics widgets up or down freely and compare period-over-period Category Distribution with visual ratio bars.
- **Project & Category Week Calendar:** Color-coded `Day | Week | Month | Year` schedule paired with a compact mini month navigator.
- **Private & Automatic:** All history stays on your machine (monthly Apache Parquet files) while silent background updates keep the app current.

---

## Tech Stack

- **Desktop & UI:** Electron · React 19 · TypeScript · Vite
- **Local Analytics Storage:** Apache Parquet (`hyparquet` / `hyparquet-writer`) + OS-native window guards (Windows & macOS)
- **Browser Companion Extensions:** Manifest V3 (Chrome / Edge / Brave) & Manifest V2 (Firefox / Safari)

---

## Support & Issues

- **Download Any Version:** [**All Releases**](https://github.com/Works-on-my-mac26/Cadence/releases)
- **Found a Bug or Request?** [**Open an Issue**](https://github.com/Works-on-my-mac26/Cadence/issues/new/choose)
- **Privacy Policy:** [**PRIVACY.md**](https://github.com/Works-on-my-mac26/Cadence/blob/main/PRIVACY.md)
- **Terms of Service:** [**TERMS.md**](https://github.com/Works-on-my-mac26/Cadence/blob/main/TERMS.md)
