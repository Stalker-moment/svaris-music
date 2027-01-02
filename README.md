# Svaris Music

**Cross-platform independent music streaming ecosystem across Web, Native Windows, and Native Android.**

> **Distribution Notice:** This public repository provides **official Releases** (native Android `.apk` & verified checksums) and **hardened, chunked production runtime artifacts** (`runtime/`). Core source code is maintained privately in `svaris-prod`. See [`LICENSE`](./LICENSE) and [`SECURITY.md`](./SECURITY.md).

---

## Key Capabilities
- **Hybrid Desktop & Mobile UI:** Switch freely between **Spotify Desktop** (draggable resizable 3-panel layout, manual drag-reorder queue & playlists), **Lyra Resonance** (dynamic album artwork glow), and **YouTube Music OLED** shells.
- **6-Source Word-by-Word Lyrics:** Better-Lyrics-grade 60fps syllable sync with Romanization (Japanese/Korean), millisecond sync offset persistence, and community submissions.
- **Audiophile DSP Engine:** Built-in 6-band Parametric Equalizer with studio presets, loudness normalization, smooth crossfade, and **Offline Audio Cache**.
- **Real-Time Social & Multi-Device:**
  - **Svaris Connect:** Transfer and remote-control playback live between Web, Windows, and Android.
  - **Live Jam Sessions:** Sub-second NTP-synced group listening rooms with room chat.
  - **Collaborative Playlists & Svaris Blend:** Invite links, contributor attribution, and 2-user taste-match playlists.
  - **Playlist Migration & Sync:** Selectively migrate from Spotify, YouTube Music, M3U, Exportify CSV, or JSON.
  - **Monthly Recap & Developer Portal:** Exportable 1080×1350 PNG recap cards + OAuth 2.0 PKCE & scoped API keys.

---

## Official Downloads
Download the latest obfuscated native release builds and `SHA256SUMS.txt` from the **[GitHub Releases](../../releases)** tab.

## Running the Protected Chunked Runtime
Requires [Bun](https://bun.sh) `>= 1.2` and Node.js `>= 20`.

```bash
# 1. Configure environment
cp .env.example .env

# 2. Install runtime dependencies & start protected API chunks
cd runtime/api && bun install --production && bun run start

# 3. Install & start chunked Web standalone runtime (in a second terminal)
cd runtime/web && bun install --production && PORT=3000 bun run start
```

## Integrity Verification
Every chunk inside `runtime/` is hashed in `runtime/manifest.sha256`.

## Open Source Credits
Svaris builds on open-source software, fonts, native media engines, and community catalogs including **Bun**, **Hono**, **YouTube.js**, **postgres**, **jose**, **Zod**, **Next.js**, **React**, **Zustand**, **TanStack Virtual**, **Lucide**, **Tailwind CSS**, **Flutter**, **media_kit** (`libmpv` / `FFmpeg`), **Plus Jakarta Sans**, **Instrument Serif**, **JetBrains Mono**, **LRCLIB**, **Better Lyrics**, **SimpMusic**, **MusicBrainz**, **Wikipedia**, **Internet Archive**, and **Radio Paradise**.

Full versions, SPDX licenses, authors, LGPL notices, and upstream links:
- Repository notice: [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)
- Public web page: [https://svaris.my.id/licenses](https://svaris.my.id/licenses)

---

*Copyright © 2027 Svaris. All Rights Reserved — Proprietary License.*
