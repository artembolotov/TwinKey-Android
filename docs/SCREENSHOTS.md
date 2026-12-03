# Google Play screenshots

How to take the Play Store screenshots of TwinKey on a real Android device. The code for
it is **not kept in the repository**: it is written when screenshots are needed, used,
and thrown away (`git checkout` + delete new files), so the app carries no test code
between runs. This document is the spec to rebuild it from, and lists the pitfalls found
along the way.

The screenshots are plain PNGs. Device frames, titles and backgrounds are added later when
the Play Console cards are designed (outside this repo).

The iOS / iPad counterpart lives as `SCREENSHOTS.md` next to the iOS project (same screen
set, same demo accounts, same frozen-clock formula). Keep both in sync when the product UI
changes — e.g. next-code previews on `02_list_expiring`.

## What to take

Seven screens, for every language, device and theme:

| File | Screen | Countdown |
|---|---|---|
| `01_list` | accounts | 18 s, blue codes |
| `02_list_expiring` | accounts, other codes **and next-code previews** | 5 s, orange codes |
| `03_scan` | QR scanner full screen, a QR in place of the camera | 18 s behind |
| `04_manual` | "New account" full screen | 18 s behind |
| `05_edit` | editing the 2nd account (Google) over the list in edit mode | — |
| `06_export` | export, all accounts ticked but the 3rd, 6th and 10th | 18 s behind |
| `07_import` | import of a backup with two accounts, only the 2nd ticked | 18 s behind |

Output layout (same as iOS):

`Desktop/TwinKey Screenshots/<lang>/<device>-<theme>/01_list.png … 07_import.png`

- Languages: `ru` (`ru-RU`), `en` (`en-US`), `es` (`es-ES`).
- Themes: `dark` and `light` (`adb shell cmd uimode night yes|no`).
- Status bar: **real** One UI bar (Samsung ignores Android demo mode). Before a run, clear
  notification icons, turn off VPN if its key icon shows, leave Wi‑Fi on. Do not paint a
  fake status bar unless you deliberately bring that mask code back.

| Device folder | Hardware used so far | Size | Notes |
|---|---|---|---|
| `s22-ultra` | Galaxy S22 Ultra (SM-S908B), portrait | **1440×3088** | Play phone slot |
| `tab-s4` | Galaxy Tab S4, landscape | device native | Play 7" tablet slot |

## Device prep (S22 Ultra)

Do this **before** installing the screenshot build:

1. **WQHD+ (QHD) resolution.** Settings → Display → Screen resolution → **WQHD+**.
   Existing `s22-ultra-*` PNGs are 1440×3088. FHD+ (1080×2316) produces a different
   density and must not be mixed with the older set.
   - Via adb (temporary override; reset after the shoot):
     ```bash
     adb shell wm size 1440x3088
     adb shell wm density 600
     # afterwards:
     adb shell wm size reset
     adb shell wm density reset
     ```
2. **Edge panels off.** Settings → Display → Edge panels → off. Their handle otherwise
   sits on the right edge of every frame (`adb shell settings put secure edge_enable 0`).
3. USB debugging on, phone unlocked and awake for the whole run. Keep the screen on
   (screenshot mode also sets `FLAG_KEEP_SCREEN_ON`).
4. Optional: raise screen timeout so the device does not sleep mid-run.

## Demo data

Twelve accounts (fills a tablet grid). Same sets as iOS.

**Russian** — must include VK and Gosuslugi; must not show services blocked in Russia
(Instagram, Discord) or ones that left it (Figma, Notion):

```
vk.com twinkey · Google twinkey@gmail.com · Gosuslugi twinkey · Github twinkey
Mail.ru twinkey@mail.ru · Dropbox twinkey@gmail.com · Selectel twinkey · Timeweb twinkey@mail.ru
Cloudflare twinkey@gmail.com · Twitch twinkey · Habr twinkey · Slack twinkey
Import: Reg.ru twinkey · Yandex account@yandex.com
```

**Other languages** (one set for `en` and `es`):

```
Microsoft twinkey@outlook.com · Google twinkey@gmail.com · Amazon twinkey@icloud.com · Github twinkey
Reddit twinkey · Dropbox twinkey@gmail.com · Discord twinkey · Figma twinkey@gmail.com
Cloudflare twinkey@gmail.com · Twitch twinkey · Notion twinkey@gmail.com · Slack twinkey
Import: Instagram username · Proton account@proton.me
```

TOTP, SHA1, 6 digits, 30 s. Derive each secret from the account (the first 20 bytes of
`"<issuer>:<name>"` as UTF‑8), so an account shows the same code on every run and matches iOS.

Pick the set from the app locale (`ru` → Russian set, otherwise the other set). Pass
`--es lang ru-RU` (etc.) on launch **and** set per-app locales:

```bash
adb shell cmd locale set-app-locales com.artembolotov.twinkey.screenshots --locales ru-RU
```

## How it was built

A debug-only screenshot mode, switched on by intent extras, plus a small shell/PowerShell
driver. Everything is gated on `BuildConfig.SCREENSHOTS`, so release / Play builds are
unaffected.

### Gradle / package

In `app/build.gradle.kts` for the duration of the shoot only:

- `defaultConfig`: `buildConfigField("boolean", "SCREENSHOTS", "false")`
- `debug`: `applicationIdSuffix = ".screenshots"` and `SCREENSHOTS = true`

The debug APK installs as **`com.artembolotov.twinkey.screenshots`** — a second icon next to
the Play Store TwinKey. Wiping its storage never touches the user’s real accounts. Skip
AppMetrica when `BuildConfig.SCREENSHOTS` is true (`TwinKeyApplication`).

After the shoot: uninstall the package, revert gradle / sources, delete the temporary Kotlin
files.

### In the app

- **`ScreenshotMode.setUp(activity, firstLaunch)`** from `MainActivity.onCreate` when
  `BuildConfig.SCREENSHOTS` and intent extra `screenshots=true`:
  - On first launch: clear keychain, save the demo accounts, set
    `twinkey_settings` → `initialized=true` and **`show_next_code=true`** (needed for
    `02_list_expiring` next-code chips; default is already true, but set it explicitly).
  - Apply `lang` / keep-screen-on from extras.
- **Frozen clock**, intent `--ei secondsLeft <n>` (18 by default). All OTP / remaining /
  next-code math in `AccountsViewModel.updateCodes()` must read `ScreenshotMode.now()`
  instead of `System.currentTimeMillis()`.
  - Formula (same as iOS):  
    `Date(timeIntervalSince1970: 1_767_225_600 + (n <= 5 ? 30 : 0) + 30 - n)` in seconds,  
    then × 1000 for ms. 1 Jan 2026 00:00 UTC starts a 30 s period; 5 s or less falls into
    the next period so `01_list` and `02_list_expiring` show different codes. At 5 s
    remaining, `NextCodeLeadSeconds` (5) makes next-code previews visible.
- **`--es screen scan|manual|edit|export|import`** opens that screen once after accounts
  load (`AccountsScreen` / overlays). On Android these are **full screens**, not sheets
  over the list — that is how the app looks.
- **Camera**: in screenshot mode show a QR bitmap instead of CameraX (any `otpauth://` URL
  on light grey), same idea as iOS.
- Export / import selection helpers mirror iOS (export: skip indices 2, 5, 9; import: only
  the 2nd).

Launch example:

```bash
adb shell am start -n com.artembolotov.twinkey.screenshots/com.artembolotov.twinkey.MainActivity \
  --ez screenshots true --ei secondsLeft 5 --es lang ru-RU
```

Capture with binary-safe redirection on Windows (PowerShell `>` corrupts PNGs):

```bat
adb exec-out screencap -p > "C:\Users\...\Desktop\TwinKey Screenshots\ru\s22-ultra-dark\02_list_expiring.png"
```

### Driver script

A per-session `shoot.sh` (Git Bash) + optional helpers in a Claude/Cursor scratchpad:
force-stop → set locale → set night mode → launch with extras → wait ~5 s →
`screencap`. For a single reshoot (e.g. only `02_list_expiring`), loop languages × themes
with `secondsLeft=5` and skip the other screens.

## Pitfalls

- **Resolution.** Forgetting WQHD+ yields 1080×2316 frames that do not match the published
  phone set. Prefer the system Display setting over a lasting `wm size` override; if you
  override, always `wm size reset` / `wm density reset` afterwards.
- **Edge panels** leave a handle on the right edge — turn them off every time.
- **PowerShell and `screencap`.** `adb exec-out screencap -p > file.png` inside PowerShell
  mangles binary output; use `cmd /c "..."` or write bytes explicitly.
- **Do not drive the UI by taps** for screenshots — launch arguments are reliable;
  coordinates break with resolution overrides and foldables.
- **One UI ignores** `adb shell am broadcast … DEMO_MODE`. Live with the real status bar
  (or revive the old alpha-mask approach from an earlier shoot if cards demand 9:41 / 100 %).
- **Separate package.** Never point screenshot mode at `com.artembolotov.twinkey` without
  the `.screenshots` suffix — it would wipe the user’s keychain.
- **Temporary code must not land on `main`.** Rebuild from this doc; do not leave
  `ScreenshotMode.kt` or the debug suffix committed.
- **Next codes.** If `02_list_expiring` shows only the countdown digit and no preview chip,
  check `show_next_code` and that `updateCodes()` uses the frozen clock (at 5 s remaining,
  next codes must be non-empty).
- **Tablet.** Landscape; account set still follows language. Column count depends on window
  width (Tab S4 was three columns historically). Reshoot tablet frames when the phone
  `02_list_expiring` changes (next codes, etc.).
