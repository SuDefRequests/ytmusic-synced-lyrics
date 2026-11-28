# Synced Lyrics for YouTube Music

> Spotify-style, line-by-line synced lyrics **inside YouTube Music's own Lyrics tab** — not in a floating panel bolted onto the side.

[Chrome / Brave / Edge / Vivaldi · Manifest V3 · No build step · No API key]

## Before / after

| YouTube Music default | With this extension |
| --- | --- |
| ![Plain, unsynced lyrics](docs/before.png) | ![Synced lyrics inside the native Lyrics tab](docs/after.png) |

[Watch the 28-second demo →](docs/demo.mp4)

---

## The problem

YouTube Music shows lyrics, but they're a plain, unsynced block of text from LyricFind. There are no timestamps in the web UI, so nothing ever highlights in time with the song. Spotify (and Apple Music) do this properly: the current line brightens, upcoming lines stay readable, and sung words fill in as the audio plays.

Most extensions "solve" this by rendering a **second lyrics panel** on top of the page. That breaks the native layout, fights with the queue sidebar, and never feels like part of YouTube Music.

## Install

**Easiest:** download the ZIP from the [latest release](https://github.com/SuDefRequests/ytmusic-synced-lyrics/releases/download/v1.0.2/synced-lyrics-ytmusic-v1.0.2.zip), unzip it, then:

1. Open `chrome://extensions`
2. Enable **Developer mode** (top-right)
3. Click **Load unpacked** and select the unzipped `synced-lyrics-ytmusic` folder
4. Open a song on [music.youtube.com](https://music.youtube.com) and select the **Lyrics** tab

**From source:** clone this repo and follow the same steps, selecting the repo folder.

To update: click the extension's **⟳ Reload** button, or remove and re-add it.

## What this extension does

It replaces the plain lyrics **in place**, inside the existing Lyrics tab:

- **Line-by-line sync** driven by the actual `<video>.currentTime` — no audio analysis, no ML, no microphone.
- **Karaoke word fill** on the active line, even when the source only provides line timestamps (word times are estimated from the gap to the next line).
- **Three-tier hierarchy:** bright active line, readable upcoming lines, dimmed/blurred past lines.
- **Click any line to seek** to that point in the song.
- **Read-ahead without fighting you:** manually scrolling pauses auto-follow for 4s and shows a glass **Sync** pill; tap it to jump back to the playing line.
- **Clean states:** shimmer skeleton while loading, `• • •` only for real instrumental gaps (>6s), past dots fade away.
- **Native feel:** no inner boxes, no borders, hidden scrollbars, alpha-faded edges, and the panel's real scroll container.
- **No account, no API key, no analytics, no paywall.**

## How it works

1. The content script reads the current video ID, track metadata and player time.
2. The background worker fetches timed lyrics:
   - **LRCLIB** — free, keyless, real `.lrc` timestamps (primary),
   - YouTube Music's internal API as an optional fallback.
3. Metadata is resolved from the page's `mediaSession` and the mini-player bar — the classic bug where extensions search for `"YouTube Music"` instead of the song title is avoided.
4. An Innertube-style generic parser handles timestamped lyric payloads, and an LRC parser handles `[mm:ss.xx]` lines plus `<mm:ss.xx>` word tags.
5. The lyrics are injected into YouTube Music's own description shelf; the original plain text and `Source: LyricFind` footer are hidden. The native scroller is reused, with a CSS alpha mask at both edges.

YouTube Music's web client does **not** expose timed lyrics in its own responses, so an external source is unavoidable. LRCLIB is used because it's free, keyless and machine-readable.


## Usage

| Action | Result |
| --- | --- |
| Play a song | Lyrics sync automatically in the Lyrics tab |
| Click a line | Seek to that timestamp |
| Scroll manually | Auto-follow pauses 4s; **Sync** pill appears |
| Click **Sync** | Jump back to the currently playing line |
| `Alt + L` | Toggle synced / original plain lyrics |
| Toolbar icon | Settings: sources, auto-apply, source label |

## Settings

- **Enable synced lyrics** — master switch.
- **Auto-apply on track change** — keep it on for every song.
- **Show source label** — small credit above the lyrics.
- **Lyric source** — `Auto` (LRCLIB first, then YouTube), `LRCLIB`, or `YouTube`.


- Note: Coverage depends on LRCLIB's catalogue. Songs with no synced lyrics keep the original plain view.

## Project structure

| File | Purpose |
| --- | --- |
| `manifest.json` | MV3 definition and permissions |
| `background.js` | Network requests, lyric parsing, page-world metadata helper |
| `content.js` | Page integration, mount, sync loop, scroll behaviour |
| `content.css` | Scoped visual layer (`ytm-pro-lyrics-*`) |
| `popup.html` / `popup.css` / `popup.js` | Settings popup |
| `icons/` | Extension icons |

## Similar projects

This isn't the first synced-lyrics extension, and that's fine — different approaches suit different people:

- [YouLy+](https://github.com/prjktla/YouLyPlus) — more features (translation, romanization, Apple Music/Tidal, theming), but renders its own full-screen player/lyrics overlay.
- [Better Lyrics](https://chrome-stats.com/d/better-lyrics) — popular alternative with its own multi-provider setup.
- [Lyrify](https://chrome-stats.com/d/lyrify-for-youtube-music) — another lightweight option.

This project is intentionally the minimal version: no second player UI, no build step, one free keyless source, fully open source, and it stays inside YouTube Music's own Lyrics tab. If you want translations or Apple Music support, those projects are the better fit.

## Contributing

Bug reports and PRs are welcome. Please include the song/artist, a screenshot, and which lyric source was selected.

---

*Personal use. No data is collected or sent anywhere except the lyric sources listed above.*
