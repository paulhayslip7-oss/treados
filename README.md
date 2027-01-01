# TreadOS updates

Over-the-air update host for **TreadOS** — the custom console on my NordicTrack Commercial 1250.

The treadmill checks `treaddash.json` and, if a newer `versionCode` is published, downloads
`treaddash.apk` and installs it (with an on-screen confirmation).

## Set it up on the treadmill (once)

In TreadOS: **Admin** (hold the status text, enter PIN) → **Software update** → paste this URL into
the field → **Save URL**:

```
https://raw.githubusercontent.com/paulhayslip7-oss/treados/main/treaddash.json
```

> ⚠️ This repo must be **Public** for the treadmill to fetch these files — it has no GitHub login.
> While it's private, "Check now" will fail.

## Publishing a new version

1. Build the new signed APK (same key — `dash.jks`, alias `dash` — so it updates in place and keeps
   all profiles/history).
2. Replace `treaddash.apk` in this repo with the new one.
3. Bump `versionCode` (must increase), `versionName`, and `notes` in `treaddash.json`.
4. Commit and push to `main`.

The treadmill picks it up on the next **Check now** (and auto-checks a few seconds after each boot).

## Files

- `treaddash.json` — version manifest the app reads.
- `treaddash.apk` — the current signed build (v1.5, build 12).
