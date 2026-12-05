<div align="center">

<img src="docs/assets/eon-launcher-hero.png" alt="Eon Launcher — Skylanders Unified PC Suite" width="100%" />

<br />
<br />

<img src="https://img.shields.io/badge/Release-v1.0.0-38bdf8?style=for-the-badge&logo=github" alt="Release v1.0.0" />
<img src="https://img.shields.io/badge/Platform-Windows%20x64-0ea5e9?style=for-the-badge&logo=windows" alt="Windows x64" />
<img src="https://img.shields.io/badge/Games-All%206%20Skylanders-a855f7?style=for-the-badge" alt="All 6 Skylanders Games" />
<img src="https://img.shields.io/badge/Offline%20Figures-1%2C134%20(100%25)-22c55e?style=for-the-badge" alt="1,134 Offline Figures" />
<img src="https://img.shields.io/badge/Achievements-240%20%2F%206%2C000G-f59e0b?style=for-the-badge" alt="240 Achievements" />
<img src="https://img.shields.io/badge/Security-ECDSA%20%2B%20E2EE%20%2B%20CSP-10b981?style=for-the-badge" alt="Security Hardened" />

<h3>The Complete Skylanders Unified PC Suite — Launcher, Shared Virtual Portal of Power, 1-Click Online Co-op, 240 Achievements &amp; Serverless Community Hub</h3>

[**Download v1.0.0 Installer**](../../releases/latest) · [**Full Feature Guide**](#-everything-eon-launcher-does) · [**Online Co-op &amp; Controls**](#-1-click-online-co-op--controls) · [**Community Hub**](#-serverless-community-hub) · [**Security**](SECURITY.md) · [**Support**](#-support-development)

</div>

---

<div align="center">
  <img src="docs/assets/eon-features-showcase.png" alt="Eon Launcher Feature Showcase" width="100%" />
</div>

---

## Everything Eon Launcher Does

**Eon Launcher** is a 100% self-contained Windows desktop suite (built with **Rust + Tauri v2 + React + TypeScript**) designed to unify all 6 Skylanders PC ports into one fast, offline-first launcher with zero subscriptions, zero ads, and zero external accounts required.

### 1. Game Library (All 6 Skylanders Titles)
Manage, configure, and launch every mainline Skylanders PC port from one unified dashboard:
- **Skylanders: Spyro's Adventure** (2011)
- **Skylanders: Giants** (2012)
- **Skylanders: SWAP Force** (2013)
- **Skylanders: Trap Team** (2014)
- **Skylanders: SuperChargers** (2015)
- **Skylanders: Imaginators** (2016)

**Built-in Library Features:**
- **1-Click Build from ISO:** Point at your game ISO or existing `.exe` and launch directly with per-game save isolation, resolution/FPS/aspect/FSR/VSync/AA/AF overrides, and active mods.
- **100% Offline Music Jukebox:** Plays the official main menu theme from all 6 Skylanders games on rotation (bundled locally — zero YouTube dependency) with track skipping and a dedicated music volume slider.
- **100% Offline Trailers:** Watch all 6 official Skylanders trailers right inside the launcher (bundled locally as MP4s) with a dedicated trailer volume slider.
- **6 Dynamic Realm Themes:** Switch between *Core of Light*, *Shattered Islands*, *Arkeyan Vault*, *Mount Cloudbreak*, *Skylanders Academy*, and *Lair of Kaos* — or auto-sync the theme to whichever game you select.
- **Master Eon Spirit Companion:** Master Eon's floating spirit head hovers cleanly over the app via real-time canvas chroma-keying. Click him to hear his classic greeting (*"Greetings, young Portal Master!"*) or minimize him to a glowing orb anytime.

---

### 2. Shared Virtual Portal of Power & 1,134-Figure Vault
- **Real Traptanium Portal of Power UI:** Place, swap, or remove Skylanders across 8 live Portal seats with glowing elemental LEDs and custom seat locking.
- **100% Offline Figure Art (1,134 / 1,134):** Bundled with **692 official single-figure PNGs** from all 6 series plus Magic Items, Traps, Creation Crystals, Vehicles, Chase Variants, and Eon's Elite.
- **Live `toybox.link` Sync:** Automatically detects when a Skylanders game is running and sends virtual NFC figure dumps straight to the live game — or runs in Portal Simulator mode when browsing offline.
- **Team Loadouts & Pop-Out Mini Portal:** Save your favorite 8-seat Portal teams, summon a random owned Skylander with 1 click, or pop out a compact Always-on-Top Mini Portal window while playing.
- **Collection & Portal Lab:** Track your owned figures by game/element/category, give figures custom nicknames, and inspect portal analytics and playtime stats.

---

### 3. 1-Click Online Co-op & Controls
Play 2-player Skylanders co-op with a friend over the internet — **no port forwarding, no Hamachi, no Radmin, no server hosting**:
- **6-Char Room Codes (`SKY-XXXXXX`):** Host clicks **Host Online Room** to get a cryptographically random room code (~1 billion combinations). Guest enters the code and connects via WebRTC P2P (Google + Cloudflare STUN).
- **Host Game Window + Audio Share:** Stream the Host's Skylanders window directly to Player 2 at 720p / 1080p / 1440p / 4K with audio.
- **Shared Portal Over the Internet:** Both Host and Guest can place their own Skylanders onto the live Portal of Power, and updated figure progress (XP, gold, hats) syncs back cleanly.
- **Native Virtual Xbox 360 Controllers (ViGEmBus):** Built-in 60Hz native Windows feeder drives real Virtual Xbox 360 Controllers for both Player 1 (Keyboard/Mouse) and Player 2 (Online Guest) — includes a **1-click ViGEmBus driver installer** in Settings.
- **Local "My Controls" (Unified Click-to-Bind):** Every player configures their own controls locally (never overridden by the Host!). Click any action once and press any **Keyboard key, Mouse button, or Controller button** to bind it.

---

### 4. 240 Save-Tracked Achievements (6,000G) & Skylander Shop
- **Authentic Xbox 360 Achievement Lists:** 40 save-tracked achievements per game (**240 total / 6,000G**), complete with Xbox-style unlock toast notifications and chime SFX.
- **Balanced Progression Loop:** Completing a game's achievements awards enough **SkyPoints (SP)** to buy every Skylander from that game in the **Skylander Emporium**.
- **Skylander Shop & 3D Gacha Crates:** Browse individual figures or crack open 9 custom 3D Skylanders Gacha Crates (*Ultimate*, *Chase Variants*, *Titans*, *Traps*, *Creation Crystals*, *LightCore*, *SuperChargers Garage*, *Holiday*, and *Mystery*) with animated openings.
- **Honest Unlocking:** Manual test achievement popups are disabled by default (strictly opt-in via a checkbox in Settings).

---

### 5. Serverless Community Hub
A complete Discord-inspired social system built right into Eon Launcher with **zero central account servers** and **zero IP leaks in public chat**:
- **Cryptographic Accounts & Friend Codes (`Lux#A233A0`):** Generated locally on first launch using **ECDSA P-256** + **ECDH P-256**. Your `#XXXXXX` tag is derived from `SHA-256(publicKey)` — impossible to spoof, with a permanent **Join Date** and 1-click **Export/Import Recovery Key** so you can move your account to any PC.
- **Customizable Portal Master Profiles:** Set your display name, bio, Skylander or Master Eon avatar, Realm banner, accent color, and favorite game. Click any `Name#TAG` anywhere in chat or leaderboards to inspect their profile card.
- **Friends & 1-Click Co-op Invites:** Add friends by typing their Friend Code (`Lux#A233A0`), accept/decline requests, see live activity (*In Launcher*, *Playing Trap Team*, *In Co-op*), and send 1-click Co-op Room Invites.
- **Discord-Like Public Chat Rooms (IP-Safe):** Hang out in `#general`, `#looking-for-coop`, `#showcase`, and `#mods-and-tips`. Every message is cryptographically signed and verified client-side, routed via stateless relays so strangers never see your IP address.
- **End-to-End Encrypted (E2EE) Friend DMs:** Private messages with accepted friends are encrypted with **ECDH P-256 + AES-GCM-256** — not even the relay can read them.
- **5-Category Leaderboards (Global & Friends):** Compete across *Completionist (6,000G)*, *SkyPoints Wealth*, *Skylander Collection*, *Total Playtime*, and *Co-op Sessions* with automatic sanity caps.

---

### 6. Mod Manager, Command Palette & Auto-Updater
- **Per-Game Mod Manager:** Import `.zip`, folders, or loose mod files per game, toggle load order, and open the active mods directory in 1 click.
- **Power-User Shortcuts:** Press `Ctrl+K` anytime to open the Command Palette (jump tabs, launch games, summon Skylanders, switch realms), or `?` to view all shortcuts (`Alt+1`–`Alt+9`, `1`–`8` Portal seats).
- **Built-In Updater:** Checks GitHub Releases for both **Eon Launcher** and the **Skylanders Ports Kit** updates.

---

## Security Architecture

Eon Launcher has been audited and hardened across the Rust backend, WebView2 shell, Co-op WebRTC engine, and Social relay:
- **Strict Content-Security-Policy (CSP):** Blocks external scripts, iframes, and remote IP-grabber images at the WebView2 engine level.
- **WebSocket Origin Lock (CSWSH Protection):** Local bridge (`127.0.0.1:18788`) strictly rejects any foreign or missing `Origin` header with `403`.
- **Sandboxed File I/O:** Figure dumps are canonicalized and confined to `vault/` and `remote_stage/` (64 KB max, dump extensions only); mod zips use `enclosed_name()` with zip-bomb caps; updater URLs allow trusted GitHub `https://` hosts only.
- **Cryptographic Verification & E2EE:** Every community message is ECDSA P-256 verified; remote avatars are restricted strictly to bundled local app paths; private DMs use ECDH + AES-GCM-256.

See [SECURITY.md](SECURITY.md) for full details.

---

## Quick Start (Windows x64)

1. Download **`Eon-Launcher_1.0.0_x64-setup.exe`** from the [Releases](../../releases/latest) page (or grab the portable **`eon-launcher-v1.0.0-x64.exe`**).
2. Run the installer (installs per-user — no admin rights needed).
3. Open **Eon Launcher**, select any of the 6 Skylanders games, point it at your build or ISO, and hit **Play**.
4. *(Optional for Keyboard/Mouse & Online Co-op P2)* Open **Settings & Controls** and click **Install ViGEmBus Driver**.

> **Windows SmartScreen Note:** Because this community release is not signed with a paid EV certificate, Windows may show *"Windows protected your PC"* on first launch. Click **More info → Run anyway**, and verify the file hash against `SHA256SUMS.txt`.

---

## Building From Source

```powershell
# Prerequisites: Node.js 20+, Rust & Cargo, Windows 10/11 WebView2 Runtime
cd launcher
npm install
npx @tauri-apps/cli build --bundles nsis
```

---

## Support Development

Eon Launcher is 100% free and ad-free. If you enjoy the launcher and want to support development:

| Coin | Network | Wallet Address |
| :--- | :--- | :--- |
| **SOL** | Solana Mainnet | `2dVmNbqFbEHsKeoxXVEKif8K7DXqqbRRdJtG7dQW9QKv` |
| **ETH** | Ethereum (ERC-20) | `0x8e39a9e170d8e5e35b9b4427626e5ffdfbdad9b7` |
| **BTC** | Taproot (`bc1p`) | `bc1pl8ktmcnzcsw0evcjuasn0gxy68dje7nn6lfwkh8cq5xtf06kaptsuhl9mg` |
| **BTC** | Native SegWit (`bc1q`) | `bc1qr05mf9wf5nm2jxkwf9z232he0wusq9cff4x9tj` |
| **BNB** | BNB Smart Chain (BEP-20) | `0x8e39a9e170d8e5e35b9b4427626e5ffdfbdad9b7` |

---

<div align="center">
  <sub>Skylanders is a trademark of Activision Publishing, Inc. Eon Launcher is an independent community-built frontend and includes no copyrighted game ROMs or ISOs.</sub>
</div>
