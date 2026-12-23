# Privacy Policy — Cadence

**Effective Date:** December 23, 2026

Cadence is a privacy-first desktop focus timer for Windows and macOS. This Privacy Policy explains how Cadence handles your data when you use the app offline or optionally connect a cloud account for backup.

## 1. Local-First by Default
By default, **all** of your Cadence data (focus and break logs, categories, project tags, tasks, calendar events, presets, rules, focus shield profiles, and preferences) is stored **locally on your device**. You do not need an account to use Cadence.

## 2. Optional Google Sign-In & Google Drive Backup
If you choose to sign in with Google to enable cloud backup and cross-device sync, Cadence requests only these minimal OAuth 2.0 scopes:
- `openid`, `email`, and `profile` — to display your account name and email inside Cadence and associate your backup with your account.
- `https://www.googleapis.com/auth/drive.appdata` — to store and restore differential Apache Parquet backup files inside **your own private, hidden Google Drive `appDataFolder`**.

**Cadence cannot see, read, edit, or delete any other files in your Google Drive.**

### Token & Credential Security
- OAuth sign-in uses **Authorization Code Flow with PKCE**.
- Your OAuth tokens are encrypted locally on your device using your operating system's secure keychain (Windows DPAPI / macOS Keychain via Electron `safeStorage`).
- Tokens are **never** written into backup files, JSON exports, or plaintext config files.
- Token exchange uses a stateless HTTPS relay solely to complete Google's OAuth handshake; the relay does **not** log, store, or retain your tokens or personal data.

## 3. Optional Apple Sign-In & iCloud Drive Backup
If you choose to use Apple / iCloud Drive backup on supported systems, differential Apache Parquet backups are written to your own **iCloud Drive → Cadence Backup** folder and synced directly by Apple's iCloud service under Apple's privacy terms.

## 4. What We Do Not Do
- **No selling or sharing** of user data with third parties.
- **No advertising, profiling, or analytics tracking.**
- **No server-side database** storing your focus logs, notes, tasks, or calendar events.

## 5. Google API Limited Use Disclosure
Cadence's use and transfer to any other app of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## 6. Your Control & Data Deletion
- **Disconnect anytime:** Click **Sign out** in **Settings → Account & Sync** to remove stored OAuth tokens from your device.
- **Revoke Google access:** Visit [Google Account Permissions](https://myaccount.google.com/permissions) to revoke Cadence's access at any time.
- **Delete cloud backups:** In Google Drive → **Settings → Manage apps**, find **Cadence** and select **Delete hidden app data**.
- **Delete local data:** Use **Settings → Data & Storage → Remove everything** to erase all local records from your device.

## 7. Contact
For privacy questions or support, please open an issue at:  
https://github.com/Works-on-my-mac26/Cadence/issues
