# Release History

The changes of each release, newest first. The add-on's own **What's new**
text (in `addon.xml`) only carries the latest version; this page keeps the
rest. The full detail is in the
[commit history](https://github.com/CE-Repo/script.tinyppi/commits/main).

---

## Unreleased (on `main` after 2.14.0)

- **Dashboard:** a library scan is no longer felt — Kodi's per-item
  notifications are coalesced (the lists are dropped once the scan pauses for
  2 s, or after 10 s on a long scan), and concurrent readers share one
  database read. Fixes for races in the library cache.
- Hardened the dashboard, improved stability, cleaned up code and comments.
- New unit tests and an end-to-end Kodi 22 test suite.

## 2.14.0 — 2026-10-01

- Every color is chosen in **Kodi's color picker**: a palette of named tiles,
  and the setting row shows the color in force.
- The last tile, **HEX color**, takes any color as a 6-digit HEX code; the
  opacity stays a slider of its own.
- Colors set in earlier versions are carried over automatically.

See [Colors and Themes](Colors-and-Themes).

## 2.13.1 — 2026-10-01

- Hardened the service, the dashboard and the codec-logo splash.
- Centralised, tagged logging (`TinyPPI [area]: …`).

## 2.13.0 — 2026-09-29

- Tidied up the code and made TinyPPI lighter on the box.

## 2.12.0 — 2026-09-26

- **Dashboard:** format logos replaced by **format badges** (picture and sound
  rows); badge tint adjusted for the live panels; the snapshot's rows kept in
  sync with the overlay skin.
- **Live radio** handled in the PVR playback-time display.
- **N/A** shown consistently for missing values.

## 2.11.1 — 2026-09-24

- **Dashboard:** *Recently added* rows for films and series; the unwatched
  shelves shown as sideways-scrolling rows.
- Orphaned dashboard strings and an unused import removed.

## 2.11.0 — 2026-09-23

- **Dashboard split into tabs** (Live, Metadata, Films, Series, History,
  Settings) with a floating tab bar.
- A **title dialog** for films, series and episodes, **watched / unwatched
  marks**, and walls of unwatched titles.

## 2.10.2 — 2026-09-23

- **Dashboard:** a **Continue watching** row.
- **IMAX:** title list extended; German release names are matched (umlauts
  spelled out).

## 2.10.1 — 2026-09-22

- **VS10 dialog:** new **Bar** and **Single button** layouts, and a
  configurable position.
- Overlay performance improved.

## 2.9.6 — 2026-09-19

- **VS10:** the display is reset after *every* VS10 output switch, so the TV
  follows the new format.
- **VS10:** the driver is allowed to finish one Dolby Vision mode before the
  next is applied (fixes later switches landing on SDR).

## 2.9.5 — 2026-09-13

- **Dashboard:** open pages are told when the library changes.
- Films and series are offered while something is playing, too.

## 2.9.4 — 2026-09-13

- **Dashboard:** **series library** with episode playback.
- Rating (IMDb / TMDb) and running-time badges on posters.
- Posters served from Kodi's texture cache; show fanart tag included.
- Lower cost while idle; better cache busting for artwork.

## 2.9.2 — 2026-09-11

- **Dashboard:** improved film library display and interaction on the idle
  page.

## 2.8.4 — 2026-09-11

- **Dashboard:** shows the time the title **ends at**.

## 2.8.3 — 2026-09-11

- **Codec logos:** more customisation options for the logos of each situation
  and for the Dolby Vision layer pill.
- README shows the fanart banner.

## 2.8.1 — 2026-09-06

- **Codec-specific audio logos** (AAC variants, Dolby, DTS families, lossless
  and compressed formats).
- Icon and fanart replaced with PNG assets.

## 2.7.7 — 2026-09-03

- License changed to **AGPL-3.0-or-later**; name, logo and artwork documented
  under `LICENSE-ASSETS`. See [License and Credits](License-and-Credits).

## 2.7.6 — 2026-09-01

- Last release under the MIT license.

---

*Releases before 2.7.6 are not covered by this page.*
