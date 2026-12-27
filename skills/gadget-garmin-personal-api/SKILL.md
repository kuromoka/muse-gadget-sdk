---
name: gadget-garmin-personal-api
description: >-
  Read personal Garmin Connect fitness, sleep, HRV, Body Battery, stress, and activity data
  through Garmin's official Personal API using a user-supplied API key (read-only). Cloud only;
  works with any Garmin account that creates a Personal API key. Not an official Muse or Garmin
  integration; does not write workouts or control watches.
---

# Garmin Connect Personal API (Read-Only)

Use this skill when the user supplies a Garmin Connect Personal API key and asks about their own
activities, sleep, heart rate, HRV, Body Battery, stress, steps, VO2 Max, fitness age, SpO2,
hydration, weight, nutrition logs, or profile settings.

All endpoints in this skill come directly from Garmin's official open-source Python client
([`garmin/connect-personal-api-python`](https://github.com/garmin/connect-personal-api-python)).
The API is strictly **read-only**.

## Prerequisites

Read and follow the Home Link networking and safety rules in `~/docs/devices/home_link.md`.

- A user-supplied Personal API key created on Garmin Connect Web:
  `https://connect.garmin.com/app/settings/personalApiToken` (shown only once when created).
- Store the key only in a file readable solely by the user (`chmod 600`) or in an environment
  variable — never paste it into chat, command lines, logs, or version control:
  - Default key file used by `gc-personal`: `~/.config/garmin/connect-personal-api-key`
  - Environment variable: `GARMIN_PERSONAL_API_KEY`
  - Default bearer-token cache file (created with `0600` on POSIX):
    `~/.config/garmin/connect-personal-api-bearer-token.json`
- Base URL: `https://personal.connectapi.garmin.com` (overridable via `GARMIN_PERSONAL_API_BASE_URL`).
- Optional official client (requires Python 3.12+):
  `python3 -m pip install garmin-connect-personal-api-python` (provides the `gc-personal` CLI).
- **Verified live (2026-12-27):** Tested against `https://personal.connectapi.garmin.com` with a
  real Personal API key using Python 3.14 (OpenSSL 3.x). Token exchange returned `200` (raw JWT
  text body, not JSON), and 14 read endpoints returned `200` JSON (`profile-settings`,
  `activity-types`, `activities`, `daily-summaries`, `steps`, `stress`, `sleep`,
  `sleep-summaries`, `body-battery`, `heart-rate`, `hr-zones`, `spo2`, `vo2-max`, `fitness-age`);
  `hrv` returned `204` (empty body) when no reading was available for the queried day.
  Endpoint list matches `garmin/connect-personal-api-python` (`main`). Not yet tested through a
  live Muse VM or Home Link session.

## Authentication

Your static API key is exchanged for a short-lived Bearer token before calling data endpoints:

```
POST https://personal.connectapi.garmin.com/personalapitoken-service/personal-api/personal-api-key/token
Authorization: ApiKey <personal-api-key>
Accept: */*
```

- The token endpoint returns `200` with the JWT bearer token as a **plain-text response body**
  (not wrapped in JSON). Strip surrounding whitespace before storing or sending it.
- Reuse a cached bearer token while more than 1 hour remains before its JWT `exp` claim (matching
  `PersonalApiAuthenticator`'s 1-hour refresh window).
- On every data request, send:
  - `Authorization: Bearer <access_token>`
  - `Accept: application/json` (except activity ZIP downloads below)
- Check for `204` / empty response bodies before decoding JSON (for example, `GET /hrv-service/hrv/{date}`
  returns `204` with an empty body when no HRV reading is present for that date).
- Use a modern TLS stack (Python 3.12+ / OpenSSL 3.x): macOS system Python 3.9 (older LibreSSL)
  fails the handshake with `TLSV1_ALERT_PROTOCOL_VERSION`.
- On `401`, refresh the bearer token once (for example `gc-personal refresh-token` or deleting
  the cache file). If it fails again, stop and ask the user to verify or regenerate the key.
- On `429`, stop polling immediately and back off; Garmin's Personal API terms allow throttling
  without prior notice.

## Read-Only Endpoints

Dates use `YYYY-MM-DD` (inclusive calendar date ranges where both `start_date` and `end_date` are
taken).

### Activities

| Data | Method & Path | Query params |
|---|---|---|
| Activity types (cache ~48 h) | `GET /activity-service/activity/activityTypes/simple` | — |
| Search activities | `GET /activitylist-service/activities/search/activities` | `start` (0), `limit` (20), optional `startDate`, `endDate`, `activityType`, `activitySubType` |
| Activity summary/details | `GET /activity-service/activity/{activity_id}` | — |
| Workouts for an activity | `GET /activity-service/activity/{activity_id}/workouts` | — |
| Original activity file (ZIP) | `GET /download-service/files/activity/{activity_id}` | `Accept: application/zip, application/x-zip-compressed, application/octet-stream` |

### Daily Health & Metrics

| Data | Method & Path | Query params |
|---|---|---|
| Profile settings | `GET /userprofile-service/userprofile/settings` | — |
| Heart rate zones | `GET /biometric-service/heartRateZones/v2` | — |
| Daily summaries | `GET /usersummary-service/v2/dailysummaries` | `startDate`, `endDate` |
| Daily steps | `GET /usersummary-service/stats/steps/daily/{start}/{end}` | — |
| Daily stress | `GET /usersummary-service/stats/stress/daily/{start}/{end}` | — |
| Daily hydration | `GET /usersummary-service/stats/hydration/daily/{start}/{end}` | — |
| Daily sleep (single day) | `GET /sleep-service/sleep/dailySleep` | `date` |
| Daily sleep summaries | `GET /sleep-service/sleep/dailySleepSummariesByDate` | `startDate`, `endDate` |
| Daily Body Battery | `GET /wellness-service/wellness/bodyBattery/reports/daily` | `startDate`, `endDate`, optional `chunks` |
| Daily heart rate | `GET /wellness-service/wellness/dailyHeartRate` | `date` |
| Daily SpO2 / acclimation | `GET /wellness-service/wellness/daily/spo2acclimation/{date}` | — |
| Daily HRV (single day) | `GET /hrv-service/hrv/{date}` | — |
| Daily HRV summaries | `GET /hrv-service/hrv/daily/{start}/{end}` | — |
| Daily VO2 Max | `GET /metrics-service/metrics/maxmet/daily/{start}/{end}` | optional `sport` (repeatable) |
| Fitness age | `GET /fitnessage-service/fitnessage/v2/{date}` | — |
| Weight measurements | `GET /weight-service/weight/range/{start}/{end}` | `includeAll=true` |
| Effective weight goals | `GET /goal-service/goal/user/effective/weightgoal/{start}/{end}` | — |
| Food logs | `GET /nutrition-service/food/logs/{date}` | — |
| Wellness activity summaries | `GET /wellnessactivity-service/activity/summary/range/{start}/{end}` | — |
| Menstrual cycle summary | `GET /periodichealth-service/menstrualcycle/summary/{date}` | — |
| Menstrual cycle day view | `GET /periodichealth-service/menstrualcycle/dayview/{date}` | `todayDate` |

## Workflow

1. Prefer `gc-personal` when installed (JSON goes to stdout, logs/errors to stderr, so output pipes
   cleanly into `jq`):
   - `gc-personal profile-settings`
   - `gc-personal activities --limit 10`
   - `gc-personal sleep --date YYYY-MM-DD`
   - `gc-personal steps --start-date YYYY-MM-DD --end-date YYYY-MM-DD`
   - `gc-personal activity-download <id> -o ./run.zip`
2. Use `GET /activity-service/activity/activityTypes/simple` to discover valid `activityType` and
   `activitySubType` keys before filtering searches; do not guess key names.
3. For direct HTTP calls without `gc-personal`, exchange the key at the token endpoint first,
   cache the bearer token with `0600` permissions, and reuse it until within 1 hour of expiry.
4. Keep date ranges narrow and fetch only the endpoints needed to answer the user's question.
   Avoid tight polling loops.

## Verify the Result

- Report only values actually present in the API response, together with the calendar date or
  activity timestamp they cover.
- Treat `null`, empty responses, and missing fields as unavailable — never report them as `0`.
- For `activity-download`, verify the response is non-empty and save without overwriting unless
  explicitly requested (`--force`). Validate `activity_id` is a positive decimal integer before
  building the URL.
- If a date range is rejected (`400`), shorten the window and retry once rather than looping.

## Limits

- **Read-only:** This API does not upload workouts, change watch settings, delete activities, or
  push messages to a watch screen.
- **No realtime streaming:** Data reflects what the watch has synced to Garmin Connect; it does not
  provide live mid-workout heart rate or GPS streams.
- **Never use account passwords or scraping:** Only use a user-supplied Personal API key. Do not
  fall back to undocumented SSO/cookie endpoints if the key is missing or expired.
- **Sensitive personal data:** Health, sleep, location (in activity `.FIT` ZIP files), and women's
  health responses are private. Share only what the user asked for.
- **No CLI secret flags:** Do not pass the API key via `gc-personal --api-key`, which exposes it
  in shell history and process lists.

## Sources

- [Garmin Connect Personal API overview](https://developer.garmin.com/gc-developer-program/personal/personal-api)
- [Garmin Connect Personal API Python client (`garmin/connect-personal-api-python`)](https://github.com/garmin/connect-personal-api-python)
- [Create a Personal API key (Garmin Connect Web)](https://connect.garmin.com/app/settings/personalApiToken)
