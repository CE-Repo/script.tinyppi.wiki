# Dashboard Security

While the [web dashboard](Web-Dashboard) is on, it can be reached by anything
on the same network. This page explains how it is protected and how to set it
up for your network.

---

## Recommendations at a glance

| Your network | Recommended settings |
|---|---|
| **Home network, only your own devices** | Defaults are fine: token for control, open reading. |
| **Shared network** (flat share, dorm, office, guest Wi-Fi) | Turn on **Require the token for reading too**. |
| **Read-only use** (no remote, no switching) | Turn off **Allow VS10 switching from the dashboard**. |
| **Not used** | Leave **Enable web dashboard** off (the default). |

And always:

- **Never forward the dashboard's port to the internet.** If you need remote
  access, use a VPN into your home network.
- Leave port 8080 to Kodi's own web server; the dashboard uses 8099 by default.

---

## The access token

- The token is an **8-character code** from an alphabet without look-alike
  characters (`ABCDEFGHJKLMNPQRSTUVWXYZ23456789` — no `0/O`, `1/I/L`), so it can
  be read off the TV and typed on a phone.
- It is generated automatically the first time it is needed, and can be shown
  with **Settings → Dashboard → Show address and token**. You can also type
  your own into **Access token**.
- The browser keeps it per device after you enter it once (on the page's
  **Settings** tab, which shows it with all but the last two characters hidden).
- **Generate a new token** replaces it immediately. Every browser holding the
  old token is asked for the new one.

### What needs the token

| Action | Token needed |
|---|---|
| Switching a VS10 mode | **always** |
| Remote (play/pause, seek, volume, tracks, chapters, stop) | **always** |
| Starting a film or episode, marking watched/unwatched, clearing a resume point | **always** |
| Reading the readings, history, library and artwork | only when **Require the token for reading too** is on, **or** the page was opened under an untrusted host name (see below) |
| Start-up information (version, feature flags, UI strings) | never — it contains no player state |

All write actions additionally require **Allow VS10 switching from the
dashboard**; with it off the server answers them with *403 control disabled*.

---

## Guessing lockout

A device (IP address) that presents **ten different wrong tokens within ten
minutes** is turned away for **ten minutes** — the right token included. It
gets *429 Too Many Requests* with a `Retry-After` header, and the log records:

```
TinyPPI [web]: 192.168.1.57 presented 10 wrong tokens; turning it away for 10 minutes
```

- Only **different** wrong tokens count. A page still holding a token that has
  since been replaced keeps sending that same old token; it is simply asked
  for the new one and is never locked out for it.
- An empty token is not counted as a guess.
- Only a short hash of each wrong token is kept in memory — never the guess
  itself — and nothing is written to disk.

With 32 symbols and 8 positions there are about 10¹² tokens; at ten guesses per
ten minutes, guessing is hopeless.

---

## Trusted host names (DNS rebinding protection)

With **Require the token for reading too** off, a malicious web page could, in
theory, point a host name of its own at your box's IP address and read the
dashboard through the browser of somebody at home (a *DNS rebinding* attack).
The browser would still send the attacker's domain in the `Host` header, so
the dashboard checks it.

Reading **without** a token is only allowed when the page was opened as:

- an **IP address** (`http://192.168.1.20:8099/`, IPv6 included),
- a **single-label name** (`http://coreelec:8099/`),
- the **box's own host name**,
- a name ending in a **home-network suffix**: `.local`, `.localhost`,
  `.localdomain`, `.lan`, `.home`, `.home.arpa`, `.internal`, `.intranet`,
  `.corp`, `.private`, `.fritz.box`, `.speedport.ip`.

Under any other name — a dynamic-DNS name, for example — the page asks for the
token before it shows anything.

---

## Headers and content policy

Every response carries:

| Header | Purpose |
|---|---|
| `X-Content-Type-Options: nosniff` | No content-type guessing. |
| `X-Frame-Options: DENY` | The page may not be shown inside another site's frame (clickjacking). |
| `Referrer-Policy: no-referrer` | Some URLs carry the token; it never leaks in a referrer. |
| `Cache-Control: no-store` | Live player state is never cached (static files and artwork set their own policy). |

The page itself is served with a strict **Content Security Policy**: it loads
and runs nothing but its own files and API — no inline scripts or styles, no
other origin, no plugins, no framing. An injected script (for example in a
film title) has nowhere to run.

---

## Other safeguards

- **Fixed routes.** Only a fixed table of paths is served; no request path is
  ever resolved against the filesystem.
- **File names stay private.** The file path obeys the overlay's **Show file
  name** setting: with it off, the path is not sent to the browser either.
- **Bounded connections.** One device may hold at most **16** connections and
  all devices together **48**; at most **6** live streams run at once. A
  browser opens six connections per host at most, so the caps only ever turn
  away something that is not a browser.
- **Small requests only.** Request bodies are limited to 4 KB of JSON.
- **Bounded timeouts.** Idle connections are closed after 15 s, and a stream
  that stops reading is dropped after 4 s, so nothing can hold the server or
  Kodi's shutdown.
- **Masked logs.** Tokens in request lines are masked as `token=***` before
  anything is logged, because debug logs get posted to forums.
- **Off by default.** The server only runs while **Enable web dashboard** is
  on, and stops cleanly when Kodi shuts down.

---

## License note

TinyPPI is licensed under the AGPL. If you modify TinyPPI and let other people
reach your modified dashboard over a network, section 13 of the AGPL requires
you to offer them the source of your modified version. See
[License and Credits](License-and-Credits).
