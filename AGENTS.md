# Download Center

HarmonyOS smart watch codelab that simulates a file download ("Music.mp4") with progress, pause, resume and cancel. No network transfer happens: a 1 s timer adds 2% per tick. While the "download" runs, the app holds a transient task (`backgroundTaskManager.requestSuspendDelay`) and publishes a progress notification with the `downloadTemplate` template. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | Background Tasks Kit (transient task), Notification Kit (`notificationManager`), Ability Kit (`wantAgent`), Basic Services Kit, Performance Analysis Kit |
| Permissions | `ohos.permission.KEEP_BACKGROUND_RUNNING` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Download card, state machine (`start`, `pause`, `resume`, `cancel`), timer, transient task request and cancel |
| `entry/src/main/ets/common/utils/NotificationUtil.ets` | `createWantAgent`, `publishNotification` (download template + basic text), `openNotificationPermission` |
| `entry/src/main/ets/common/constants/CommonConstants.ets` | File name, progress total and step, update interval, notification ID, `DOWNLOAD_STATUS` enum |
| `entry/src/main/ets/common/utils/Logger.ets` | `hilog` wrapper |

## How the download state works

- States: `INITIAL` -> `DOWNLOADING` <-> `PAUSE` -> `FINISHED`; `cancel()` returns to `INITIAL`, clears the timer, cancels the transient task and the notification. Back press also cancels.
- The transient task is requested on start and resume, cancelled on pause, cancel and finish; its timeout callback cancels the download.
- Notifications are published only when `isSupportTemplate('downloadTemplate')` is true.
- Titles are set with `$r('app.string.…').toString()`, which does not resolve the string; use `resourceManager.getStringSync` if you need the real text.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator; allow notifications when asked. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
