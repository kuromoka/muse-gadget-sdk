---
name: gadget-garmin-connect-iq
description: Connect a Garmin Forerunner 265 (Connect IQ) watch as a wrist display companion through a local HTTPS bridge — show short status/prompt/reply cards (416x416 PNG for a Device App, compact JSON for an activity Data Field) and read opt-in workout metrics (heart rate, pace, distance, elapsed time). Not an official Garmin integration.
---

# Garmin Forerunner 265 (Connect IQ Display Companion)

Use this skill when the user runs a local Connect IQ display bridge for a Garmin
Forerunner 265 (`416x416`) or 265S (`360x360`). The user talks to Muse through
their phone (for example with bone-conduction headphones), while the watch acts
as a glanceable read-only display.

## Verification Status

- **Verified on hardware (2026-12-27):** Garmin Forerunner 265 (firmware `29.52`,
  USB Vendor/Product `091e:50a1`, MTP mode), Connect IQ SDK `9.2.0` (`-l 3 -w`),
  routed over a temporary `cloudflared` HTTPS quick tunnel from a mock bridge.
  - Device App confirmed receiving and rendering 416x416 8-bit indexed sRGB PNG
    cards from `GET /display.png?token=...` with Japanese text and zero dithering
    artifacts.
  - Activity Data Field confirmed receiving compact JSON from
    `GET /state?compact=1&token=...` via `Toybox.Background` (5-minute interval)
    and displaying HR/Pace/Distance alongside short `Q:` / `A:` cards.
- **Not yet verified:** Live Muse VM pairing (`--live` via `meta/muse-gadget-sdk`),
  Forerunner 265S (`360x360`) hardware, and long-run battery consumption.

## Prerequisites

Read and follow the Home Link networking and safety rules in
`~/docs/devices/home_link.md`.

- A running bridge HTTP server reachable over HTTPS from the user's phone
  (Garmin Connect proxies outbound requests from the watch).
- A shared API token configured on the bridge and in the watch app settings.
  Keep tokens in the host environment; never paste tokens into chat or into
  this skill.
- Personal sideload only: do not bundle or redistribute third-party avatar
  assets outside Apache 2.0.

## API Contract

### Health check (read-only)

```
GET /health
```

Returns `{ "ok": true, "size": 416, "connected": bool, "version": int, "moods": [...] }`.

### Read current display state and workout metrics (read-only)

```
GET /state
Authorization: Bearer <token>
```

Returns the full state (`version`, `mood`, `prompt`, `message`, `prompt_ascii`,
`reply_ascii`, `connected`, `updated_at`, and `activity`: `hr`, `pace_sec_km`,
`dist_m`, `timer_s`, `updated_at`).

For low-memory Connect IQ Data Fields, pass `?compact=1` to receive
`{ "v": int, "m": str, "q": str, "a": str, "c": 0|1, "t": int }`.

Query-parameter authentication (`?token=<token>`) is also accepted because
`Communications.makeImageRequest()` does not support custom HTTP headers. Do not
log query strings on the bridge.

### Update the watch display

```
POST /update
Authorization: Bearer <token>
Content-Type: application/json

{
  "mood": "happy",
  "prompt": "今のペースどう？",
  "message": "いい感じ！このままEペースでいこう",
  "prompt_ascii": "Pace check?",
  "reply_ascii": "Hold easy E-pace"
}
```

Valid `mood` values: `idle`, `listening`, `thinking`, `working`, `speaking`,
`happy`, `error`, `off`.

## Workflow

1. Check `/health` before reporting bridge availability.
2. When summarizing a voice answer for the wrist, keep `prompt` under roughly
   30 characters and `message` under roughly 40 Japanese characters (one or two
   lines fit cleanly on a round 416x416 screen).
3. When the user is in an activity using the Connect IQ Data Field, also supply
   short `prompt_ascii` and `reply_ascii` values (built-in Connect IQ fonts do
   not render CJK characters).
4. Before quoting `activity` metrics (`hr`, `pace_sec_km`, `dist_m`), check
   `activity.updated_at` and state how fresh the reading is. Data Field
   background sync runs at most once every 5 minutes.

## Limits and Hardware Quirks

- **No microphone or speaker on Forerunner 265.** Keep voice interaction on the
  phone / headphones; do not imply the watch can record audio.
- **Device App vs. Data Field:**
  - Device App polls `GET /display.png` (8-bit indexed sRGB PNG) every few
    seconds while open in the foreground.
  - Data Field uses `Toybox.Background` (`makeWebRequest()` with JSON) at a
    minimum 5-minute interval and cannot dynamically download PNGs.
- **Query token on Data Field:** Passing the token via `?token=...` matched the
  working Device App path reliably when using an HTTPS tunnel proxy.
- **Sideload settings cache (`.SET`):** Overwriting a sideloaded `.prg` in
  `GARMIN/Apps` keeps the existing `GARMIN/Apps/SETTINGS/<app>.SET` file. If
  default properties change (for example switching from localhost to HTTPS),
  delete the old `.SET` file before transferring the rebuilt `.prg`.
- **Transient background errors:** Immediately after disconnecting USB, the
  first Data Field background run can return `-104` (`BLE_CONNECTION_UNAVAILABLE`)
  until Garmin Connect finishes reconnecting over Bluetooth. A misconfigured
  unreachable URL commonly surfaces as `-300` (`NETWORK_REQUEST_TIMED_OUT`).
- **Empty image guard:** `makeImageRequest()` can invoke its callback with
  `responseCode == 200` and `data == null` when the endpoint returns a non-image
  or undecodable body; handle `data == null` explicitly.
- **Label width on round 416x416 displays:** Long uppercase status strings
  (such as `LISTENING`) clip against the right bezel in `FONT_SMALL`; use short
  labels (`LISTEN`, `THINK`, `WORK`, `SPEAK`, `HAPPY`, `IDLE`, `ERROR`, `OFF`).
- **MTP on macOS:** Forerunner 265 uses MTP rather than USB mass storage;
  `libmtp` (`mtp-folders`, `mtp-delfile`, `mtp-sendfile`) or OpenMTP works over
  a direct data-capable USB connection.
- **No shell or device control:** expose only display read/write endpoints. Do
  not register `system.run`, `file.read`, or `file.write` for this companion.
- **Real device HTTPS requirement:** plain HTTP works in the Connect IQ
  simulator, but real watches require HTTPS with a full valid certificate chain.

## Sources

- Garmin Connect IQ Developer Documentation: https://developer.garmin.com/connect-iq/
- Muse Gadget SDK Device & Skills Guide: https://github.com/meta/muse-gadget-sdk
