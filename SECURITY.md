# Security Policy

## Security Architecture

Eon Launcher is designed to protect players even when using public chat rooms, friend requests, and 2-PC Online Co-op:

1. **Strict Content-Security-Policy (CSP):**
   - WebView2 enforces `img-src 'self' data: blob:`, `script-src 'self'`, `object-src 'none'`, and restricts `connect-src` exclusively to the local bridge (`ws://127.0.0.1:18788`) and `ntfy.sh`. Remote IP-grabber images and external script execution are blocked at the browser engine level.
2. **Local Bridge Origin Enforcement (CSWSH Protection):**
   - The local WebSocket bridge (`127.0.0.1:18788`) validates the HTTP `Origin` header on every handshake and rejects foreign or missing origins with `403 Forbidden`.
3. **Cryptographic Accounts & Zero-IP Public Chat:**
   - Friend codes (`Name#XXXXXX`) are mathematically derived from `SHA-256(ECDSA-P256 Public Key)`. Every public message, friend request, and leaderboard entry is ECDSA-verified client-side; forged messages are dropped.
   - Public chat rooms route through a stateless HTTPS/WSS relay so strangers never see your IP address.
   - Private Friend DMs are **End-to-End Encrypted (ECDH P-256 + AES-GCM-256)**.
4. **Filesystem & Updater Isolation:**
   - Figure reads/writes are canonicalized and confined to `vault/` and `remote_stage/` with a 64 KB cap and dump extension allowlist.
   - Mod archive extraction uses `enclosed_name()` with zip-bomb caps (5,000 files / 512 MB).
   - Auto-updater URLs are restricted to trusted GitHub `https://` hosts with metacharacter filtering.

## Reporting a Vulnerability

If you discover a security issue, please open a **GitHub Security Advisory** (private vulnerability report) on this repository rather than posting exploit details publicly. Include reproduction steps and affected version.
