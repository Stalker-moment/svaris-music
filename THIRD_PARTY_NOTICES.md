# Third-Party Open Source Notices & Credits

Svaris is proprietary software, but it would not exist without the open-source libraries, runtimes, fonts, native media engines, and public community catalogs credited below.

All third-party components remain the intellectual property of their respective authors and are governed solely by their respective upstream licenses—never by the Svaris proprietary distribution license.

For the web-hosted version of this page, visit [https://svaris.my.id/licenses](https://svaris.my.id/licenses).

---

## 1. Backend, API & Data Runtime

| Component | Version | License | Maintainer / Author | Repository / Reference | Purpose |
| --- | --- | --- | --- | --- | --- |
| **Bun** | `>= 1.2.0` | MIT | Oven / Jarred Sumner | https://github.com/oven-sh/bun | JavaScript/TypeScript runtime, bundler, test runner & HTTP/WebSocket server |
| **Hono** | `4.13.28` | MIT | Yusuke Wada | https://github.com/honojs/hono | Fast web framework and routing layer for the Svaris API |
| **jose** | `6.3.1` | MIT | Filip Skokan | https://github.com/panva/jose | JWT/JWS signing, verification & cryptographic helpers |
| **postgres** | `3.4.12` | Unlicense | Rasmus Porsager | https://github.com/porsager/postgres | Zero-dependency PostgreSQL client for Bun & Node.js |
| **YouTube.js (`youtubei.js`)** | `18.3.0` | MIT | LuanRT | https://github.com/LuanRT/YouTube.js | Catalog search, artist/album metadata & stream resolution client |
| **Zod** | `3.25.76` | MIT | Colin McDonnell | https://github.com/colinhacks/zod | Shared runtime schema validation across API, Web & shared contracts |
| **PostgreSQL** | 17 / 18 | PostgreSQL License | PostgreSQL Global Development Group | https://www.postgresql.org | Production relational database engine |
| **SQLite** | Bundled | Public Domain | SQLite Consortium | https://www.sqlite.org | Embedded database engine for local development & automated tests |

---

## 2. Web Client & Build Tooling

| Component | Version | License | Maintainer / Author | Repository / Reference | Purpose |
| --- | --- | --- | --- | --- | --- |
| **Next.js** | `16.5.3` | MIT | Vercel | https://github.com/vercel/next.js | Full-stack React framework powering SSR, standalone builds & App Router |
| **React** | `19.3.1` | MIT | Meta Platforms, Inc. | https://github.com/react/react | Declarative UI library for the Web Player & public pages |
| **React DOM** | `19.3.1` | MIT | Meta Platforms, Inc. | https://github.com/react/react | DOM renderer for React 19 |
| **Zustand** | `5.1.1` | MIT | Paul Henschel & Poimandres | https://github.com/pmndrs/zustand | Lightweight state management for playback, queue & hybrid themes |
| **TanStack Virtual (`@tanstack/react-virtual`)** | `3.15.5` | MIT | Tanner Linsley | https://github.com/TanStack/virtual | Windowed virtualization for large playlists, libraries & queues |
| **Lucide (`lucide-react`)** | `0.511.0` | ISC | Eric Fennis & Lucide Contributors | https://github.com/lucide-icons/lucide | Crisp 1.5px stroke iconography across Web surfaces |
| **Tailwind CSS & `@tailwindcss/postcss`** | `4.3.5` | MIT | Tailwind Labs | https://github.com/tailwindlabs/tailwindcss | Utility-first CSS engine & design token pipeline |
| **TypeScript** | `5.9.3` | Apache-2.0 | Microsoft Corporation | https://github.com/microsoft/TypeScript | Static typing across monorepo packages |
| **javascript-obfuscator** | `5.12.3` | BSD-2-Clause | Timofei Kachalov | https://github.com/javascript-obfuscator/javascript-obfuscator | Production build obfuscation for public API runtime chunks |

*Additional TypeScript type definitions (`@types/bun`, `@types/node`, `@types/react`, `@types/react-dom`) are licensed under the **MIT License** via [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped).*

---

## 3. Native Windows & Android Clients (Flutter)

| Component | Version | License | Maintainer / Author | Repository / Reference | Purpose |
| --- | --- | --- | --- | --- | --- |
| **Flutter SDK** | 3.x | BSD-3-Clause | The Flutter Authors (Google) | https://github.com/flutter/flutter | Cross-platform native UI toolkit for Windows (`.exe`) & Android (`.apk`) |
| **material_ui** | `1.14.0` | BSD-3-Clause | The Flutter Authors | https://github.com/flutter/packages | Flutter Material UI primitives |
| **cupertino_icons** | `1.0.9` | MIT | Vladimir Kharlampidi | https://github.com/flutter/packages | Supplementary system glyph icon assets |
| **http** | `1.7.0` | BSD-3-Clause | The Dart Project Authors | https://github.com/dart-lang/http | Composable HTTP client for encrypted Shield gateway requests |
| **web_socket_channel** | `3.0.3` | BSD-3-Clause | The Dart Project Authors | https://github.com/dart-lang/http | Real-time WebSocket client for Jam, presence & remote Connect sync |
| **shared_preferences** | `2.5.6` | BSD-3-Clause | The Flutter Authors | https://github.com/flutter/packages | Local key-value persistence for preferences, sessions & cache |
| **google_fonts** | `6.3.3` | BSD-3-Clause | The Flutter Authors | https://github.com/flutter/packages | Runtime font loading for Plus Jakarta Sans, Instrument Serif & JetBrains Mono |
| **media_kit** | `1.2.6` | MIT | Hitesh Kumar Saini | https://github.com/media-kit/media-kit | Native audio & video playback controller for Flutter |
| **media_kit_video** | `2.0.1` | MIT | Hitesh Kumar Saini | https://github.com/media-kit/media-kit | Hardware-accelerated video rendering surface for music videos |
| **media_kit_libs_video** | `1.0.7` | MIT | Hitesh Kumar Saini | https://github.com/media-kit/media-kit | Meta-package bundling platform native playback libraries |
| **media_kit_libs_windows_video** *(transitive)* | `1.0.11` | MIT | Hitesh Kumar Saini | https://github.com/media-kit/media-kit | Windows native `libmpv` / `FFmpeg` library wrapper |
| **media_kit_libs_android_video** *(transitive)* | `1.3.8` | MIT | Hitesh Kumar Saini | https://github.com/media-kit/media-kit | Android native `libmpv` / `FFmpeg` library wrapper |
| **url_launcher** | `6.3.3` | BSD-3-Clause | The Flutter Authors | https://github.com/flutter/packages | External browser launch for OAuth handoffs & documentation links |
| **lucide_icons_flutter** | `4.0.5` | MIT | vqhapp / Lucide Contributors | https://lucide.dev | Consistent Lucide iconography matching the Web Player |
| **flutter_lints** *(dev)* | `5.0.0` | BSD-3-Clause | The Flutter Authors | https://github.com/flutter/packages | Static lint rules for Dart code quality |

### Dynamic LGPL Native Media Libraries Notice (`libmpv` & `FFmpeg`)

Official Windows (`.exe`) and Android (`.apk`) builds of Svaris bundle dynamically linked native binaries provided through `media_kit_libs_windows_video` and `media_kit_libs_android_video`:

- **libmpv** — **LGPL-2.1-or-later** (built without GPL modules)
- **FFmpeg** — **LGPL-3.0-or-later** (built with non-GPL / non-free flags disabled)

Exact upstream build scripts, patches, and corresponding source references for these dynamically linked binaries are published by the `media-kit` project:
- Windows build scripts & CMake setup: https://github.com/media-kit/libmpv-win32-video-build and https://github.com/media-kit/libmpv-win32-video-cmake
- Android build scripts & NDK setup: https://github.com/media-kit/libmpv-android-video-build
- GNU LGPL v2.1 text: https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html
- GNU LGPL v3.0 text: https://www.gnu.org/licenses/lgpl-3.0.html

Nothing in the Svaris proprietary license restricts end users from exercising their rights under LGPL-2.1+ or LGPL-3.0+ with respect to replacing or debugging those dynamically linked media libraries.

---

## 4. Typography (SIL Open Font License 1.1)

| Typeface | License | Designer / Foundry | Source | Role in Svaris |
| --- | --- | --- | --- | --- |
| **Plus Jakarta Sans** | SIL OFL 1.1 | Gumpita Rahayu (Tokotype) | https://fonts.google.com/specimen/Plus+Jakarta+Sans | Primary UI, headlines & dense tracklist typography |
| **Instrument Serif** | SIL OFL 1.1 | Rodrigo Fuenzalida (Instrument) | https://fonts.google.com/specimen/Instrument+Serif | Editorial accent display serif |
| **JetBrains Mono** | SIL OFL 1.1 | Philipp Nurullin & Konstantin Bulenkov (JetBrains) | https://fonts.google.com/specimen/JetBrains+Mono | Timestamps, audio telemetry, room codes & API schemas |

---

## 5. Community Data Sources & Open Catalogs

Svaris dynamically queries public community catalogs and third-party APIs without claiming ownership or endorsement:

- **LRCLIB** — Open, crowd-sourced synchronized lyrics database (`https://lrclib.net`)
- **Better Lyrics** — Word-by-word TTML lyrics synchronization ecosystem (`https://lyrics-api.boidu.dev`)
- **LyricsPlus** — Community word/line synced lyrics aggregation service
- **SimpMusic Lyrics API** — Community YouTube Music synced lyrics database (`https://api-lyrics.simpmusic.org`)
- **Lyrics.ovh** — Open lyrics lookup API (`https://lyrics.ovh`)
- **MusicBrainz** — Open music encyclopedia & ISRC contributor metadata (`https://musicbrainz.org`, CC0 core data)
- **Wikipedia REST & Action API** — Artist and track background summaries (`https://en.wikipedia.org`, CC BY-SA 4.0)
- **Internet Archive** — Publicly archived lossless FLAC audio collections (`https://archive.org`)
- **Radio Paradise** — Listener-supported live FLAC radio streams (`https://radioparadise.com`)

*Other external platforms queried or linked optionally (such as YouTube Music, Spotify, Apple Music / iTunes, Deezer, Genius, KuGou, Last.fm, and ListenBrainz) remain trademarks and services of their respective owners.*

---

## 6. Engineering & Format Acknowledgements

- **BitChord** — Inspiration for KuGou synced LRC fallback integration in `apps/api/src/services/lyrics.ts`.
- **Better Lyrics** — Inspiration for word-by-word TTML duet, backing vocal, and millisecond offset rendering standards.

---

## Updates & Inquiries

Full transitive Flutter/Dart package licenses are also inspectable inside official builds, and npm/Bun dependency manifests live in the monorepo. If any copyright holder or maintainer notices a missing, outdated, or inaccurate attribution, please open a private report via GitHub Security Advisories on [`svaris-music`](https://github.com/Stalker-moment/svaris-music/security/advisories).
