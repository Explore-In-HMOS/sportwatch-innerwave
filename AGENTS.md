# Sport Watch - InnerWave

Activity and training app for SportWatch. A splash page opens a three-page swiper: menu, tracking (live steps, heart rate and estimated calories, plus daily and weekly cards) and a list of four yoga trainings. A training page runs a countdown per exercise with play, pause, previous and next; a settings page changes screen brightness and tries out vibration. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, `apiType: faMode`). No ArkTS, no `module.json5` |
| SDK | `compatibleSdkVersion` 5.0.0(12), `targetSdkVersion` 5.1.0(18) |
| System modules | `@system.sensor`, `@system.file`, `@system.device`, `@system.app`, `@system.vibrator`, `@system.brightness`, `@ohos.router`; `@system.wearengine` only inside the unused vendored SDK |
| Permissions | `ohos.permission.READ_HEALTH_DATA`, `ohos.permission.ACTIVITY_MOTION` |
| Supported devices | GT 4/5/6, GT 5/6 Pro, Fit 3/4, Fit 4 Pro, D2, Ultimate 1 (README device list) |

## Layout

Paths are under `entry/src/main/js/MainAbility/` unless they start with `entry/`.

| Path | Role |
|---|---|
| `pages/index/` | Splash; replaces itself with `mainPage` after 800 ms |
| `pages/mainPage/` | Swiper with menu, tracking and trainings; sensor subscriptions and calorie estimate |
| `pages/training/` | Exercise countdown for the training passed in the route params |
| `pages/settings/` | Vibration switch and brightness slider; nothing is persisted |
| `utils/utils.js` | `getTime()`: 12-hour clock text and am/pm |
| `wearengine/wearEngineHandler.js`, `common/constants.js` | Phone messaging helper and its peer constants; no page imports them |
| `wearengine/wearengine.js` | Vendored Huawei Wear Engine SDK, do not edit |
| `i18n/` | `en-US.json`, `zh-CN.json`; most labels are still hard-coded in HML |
| `entry/src/main/resources/rawfile/training.txt` | Training list as JSON |

## Data and state

- `mainPage.getTrainings()` reads `internal://app/rawfile/training.txt` in 4,000-character chunks, then parses it as JSON: `data[]` with `training_name`, `total_duration` (seconds, string), `src` and `exercises[]` (`name`, `duration`). `total_duration` must equal the sum of the exercise durations.
- `training.js` also reads `exercise.difficulty`, which the data file does not contain.
- Pages are switched with `router.replace`/`replaceUrl`, so there is no back stack; a right swipe on `training` and `settings` returns to `mainPage`. `currentIndex` in the params picks the swiper page (0 menu, 1 tracking, 2 trainings).
- The weekly card, the targets and the arc percentages are static sample values. Only the daily steps, heart rate and calories are live.
- The phone link is not wired up. To use it, align `common/constants.js` (default export `packageName`, `fingerPrint`) with the named imports in `wearEngineHandler.js` (`PHONE_APP_PACKAGE_NAME`, `PHONE_APP_FINGERPRINT`) first, then replace the placeholder values.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later and let it sync.
2. `signingConfigs` in `build-profile.json5` is empty. For a physical watch, configure signing in DevEco Studio and do not commit the result.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Steps and heart rate need a physical SportWatch. Device setup: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).

## Conventions

- Pair every `subscribe*` call with its `unsubscribe*` call when the page is destroyed.
- Lite JS only: `@system.*` modules and `@ohos.router`; no `@kit.*` imports, no ArkUI components.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
