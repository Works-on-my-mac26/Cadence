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
1. Open `chrome://extensions` (or `edge://extensions` / `brave://extensions`).
2. Turn on **Developer mode** (top right) → click **Load unpacked**.
3. Select the bundled folder inside your install directory:
   ```text
   %LOCALAPPDATA%\Programs\Cadence\resources\extensions\cadence-shield
   ```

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
