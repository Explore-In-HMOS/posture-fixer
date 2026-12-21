# Posture Fixer

Smart watch app meant to remind the user to correct their posture: a countdown (20 minutes by default) with a Start button and a settings page for the interval. The vibration, reminder picture and settings navigation are incomplete, see "State of the code". Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a route map |
| SDK | HarmonyOS 5.0.2(14) compatible; no target set (`build-profile.json5`) |
| Kits | Sensor Service Kit (`vibrator` is imported, not called), Ability Kit |
| Permissions | `ohos.permission.INTERNET` (no code uses the network) |
| OHPM packages | `@ohos/lottie` ^2.0.22 (declared, not imported) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Countdown, Start / Stop, reminder trigger, `Navigation` host |
| `entry/src/main/ets/pages/SettingsPage.ets` | Interval settings with Save |
| `entry/src/main/ets/pages/IntervalSelector.ets` | Buttons for 5, 10, 15, 20, 30, 45, 60 minutes |
| `entry/src/main/ets/pages/settingsData.ets` | Shared in-memory `interval`, in minutes; not saved |
| `entry/src/main/resources/base/profile/route_map.json` | Routes `SettingsPage` and `IntervalSelector` |
| `entry/src/main/resources/base/media/posture_fix_image.png` | Reminder picture |
| `components/CommonConstants.ets`, `view/`, `viewModel/`, `utils/Logger.ets` (under `entry/src/main/ets/`) | Template leftovers, not used by the pages |

## State of the code

| Gap | Where |
|---|---|
| `startTimer` never sets `isRunning` to true, so the button stays "Start", the timer cannot be stopped and each tap adds another interval | `Index.ets` |
| `triggerReminder` only logs; no `vibrator` call, and `ohos.permission.VIBRATE` is not declared | `Index.ets`, `module.json5` |
| `showImage` is not `@State`, and the picture size is written `'%80'` instead of `'80%'` | `Index.ets` |
| Settings pushes `pages/SettingsPage`, but the route is named `SettingsPage` | `Index.ets`, `route_map.json` |
| `SettingsPage` consumes `pathStack`, but `Index` does not `@Provide` it | `SettingsPage.ets` |
| `IntervalSelector` is a `NavDestination` used as a child inside another one | `IntervalSelector.ets` |

- The countdown is a `setInterval` in the page: there is no background task or reminder agent, so do not expect reminders while the app is suspended.
- `remaining` is read from `settingsData` at startup and after each reminder; saving a new interval does not change the running countdown.

## Build and run

1. Open the repository root in DevEco Studio 5.0.2 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Clear the interval timer when the page goes away.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
