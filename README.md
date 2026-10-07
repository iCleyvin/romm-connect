# RoMM Connect

A mobile client for [RoMM](https://github.com/rommapp/romm) (ROM Manager) that lets you browse, play, and manage a retro game collection from your phone.

---

## Screenshots

<p align="center">
  <img src="docs/screenshots/home.png" width="200" alt="Home dashboard with a demo library" />
  <img src="docs/screenshots/platforms.png" width="200" alt="Browse platforms" />
  <img src="docs/screenshots/collections.png" width="200" alt="Browse regular and smart collections" />
  <img src="docs/screenshots/rom_detail.png" width="200" alt="ROM details and play progress" />
  <img src="docs/screenshots/emulator.png" width="200" alt="Emulator" />
</p>

The home and library screenshots use sample data.

---

## Features

- **Connect** — enter a server address (HTTPS is tried before HTTP when no scheme is provided) or scan a RoMM pairing QR to set up the server and sign in at once
- **Sign in** — username/password (OAuth2 with automatic token refresh) or a RoMM API token; the session is kept in the device keystore and the password is never stored
- **Dashboard** — library stats, continue playing, recently added, global search
- **Browse** — platforms, collections and smart collections; search platforms and ROM galleries, with infinite scrolling in ROM galleries
- **ROM details** — cover, metadata, screenshots, rating, play status and backlog
- **Play** — EmulatorJS in-app, using the copy bundled with your RoMM server (CDN fallback), with BIOS files from the platform's firmware
- **Cloud saves** — battery saves are restored when a game starts and uploaded while you play and when you leave; save states go to the server from the emulator menu
- **Download** — save any ROM to a folder on the device, streamed so large files do not exhaust memory
- **Upload & scan** — chunked ROM uploads and library scans for accounts with permission
- **Dark / light theme**

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | React Native 0.83 + Expo SDK 55 (TypeScript) |
| Navigation | React Navigation (native stack + bottom tabs) |
| Data | Axios + TanStack Query |
| State | React Context |
| Emulation | EmulatorJS in a WebView |
| OTA updates | hot-updater |

---

## Installation

### APK Download
Download the latest APK from [Releases](https://github.com/iCleyvin/romm-connect/releases).

### Development Setup

```bash
# Clone
git clone https://github.com/iCleyvin/romm-connect.git
cd romm-connect

# Install dependencies
npm install

# Run with Expo
npx expo start
```

### Build APK

```bash
# Prebuild Android
npx expo prebuild --platform android --no-install

# Build a locally installable release APK
cd android && ./gradlew assembleRelease
```

The APK will be at `android/app/build/outputs/apk/release/app-release.apk`. For a distributable release, configure Android release signing with your own keystore; do not commit the keystore or its passwords.

---

## Connecting to RoMM

1. Open the app and enter your RoMM server address, or scan a pairing QR from RoMM
2. Sign in with your RoMM account or an API token
3. Browse and play!

### Requirements
- A RoMM 4.x server
- Network access to your server (LAN or VPN)
- Android 7.0+ device

---

## Supported Platforms

The app includes EmulatorJS core mappings for systems such as NES, SNES, N64, Game Boy / Color / Advance, Nintendo DS, PlayStation, Genesis / Mega Drive, Master System, Game Gear, Sega CD, 32X, Saturn, Arcade, Neo Geo, Atari, Commodore, and TurboGrafx. The full table lives in `src/config/emulation.ts`.

PSP and DOS cores need multi-threading that an in-app web view cannot provide; those games open in your browser instead.

---

## Architecture

```
src/
├── api/          → HTTP client, session storage, and one module per RoMM resource
├── config/       → Platform → EmulatorJS core table
├── emulator/     → The HTML page the Play screen runs
├── store/        → AppContext (server, session, theme)
├── navigation/   → Stack that follows the auth state, bottom tabs
├── hooks/        → Debounce, responsive grid, refetch on focus
├── components/   → Cards and shared UI
├── screens/      → ServerConfig, Login, Home, Platforms, Collections,
│                   RomGallery, RomDetail, Play, Upload, Settings
└── theme/, constants/, types/, utils/
```

---

## API Integration

RoMM Connect communicates with RoMM via its REST API:

- **Auth**: `POST /api/token` (OAuth2 password grant with scopes)
- **Platforms**: `GET /api/platforms`
- **Library scan**: `POST /api/tasks/scan` (with a fallback to `/api/tasks/run/scan_library`)
- **ROMs**: `GET /api/roms` (paginated), `GET /api/roms/{id}`
- **Upload**: chunked upload through `/api/roms/upload/*` when supported; older servers fall back to `POST /api/roms` (multipart/form-data)
- **Stats**: `GET /api/stats`
- **Heartbeat**: `GET /api/heartbeat`
- **User**: `GET /api/users/me`, `PUT /api/roms/{id}/props`
- **Collections**: `GET /api/collections`
- **Assets**: `GET /api/raw/assets/{path}` (covers, logos)

---

## License

MIT

---

Built with React Native, Expo, and EmulatorJS. Powered by RoMM.
