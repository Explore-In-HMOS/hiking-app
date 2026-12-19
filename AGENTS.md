# Hiking App

Smart wearable (HarmonyOS watch) activity app. The home page is an `ArcList` of activities (Running, Trekking, Cycling, Jogging); picking one opens a Map Kit map centered on the current location with a marker. "More Info" opens a progress page with a stopwatch (`TextTimer`), heart rate and calories. Heart rate and calories are simulated with random numbers, not read from sensors. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `PagesMap` builder in `Index.ets`; `ArcList` and `ArcButton` components |
| SDK | HarmonyOS 5.0.2(14), compatible (`build-profile.json5`; no `targetSdkVersion`) |
| Kits | Map Kit (`MapComponent`, markers, my-location layer), Location Kit (`geoLocationManager.getCurrentLocation`), Crypto Architecture Kit (`cryptoFramework.createRandom` for simulated values), Ability Kit, Core File Kit (backup ability) |
| Permissions | `ohos.permission.INTERNET`, `ohos.permission.LOCATION`, `ohos.permission.APPROXIMATELY_LOCATION` (requested in `LocationService`) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Activity list and `Navigation` root |
| `entry/src/main/ets/pages/Location.ets` | Map page; falls back to a fixed coordinate when location fails |
| `entry/src/main/ets/pages/TrackProgress.ets` | Stopwatch, heart rate and calorie components, Finish button |
| `entry/src/main/ets/components/HeartRateComponent.ets`, `CalorieTracker.ets` | Random values on `setInterval` |
| `entry/src/main/ets/services/LocationService.ets` | Permission request and current location |
| `entry/src/main/ets/viewModel/ActivityModel.ets` | Activity list data |

## Before it runs

- Map Kit needs an AppGallery Connect project: enable Map Kit, use a bundle name that matches the AGC app (`com.hmosdemos.wearable.hiking_app` now) and sign with a manual certificate whose fingerprint is registered in AGC. `module.json5` has no `client_id` metadata; add it if your setup needs it.
- The watch needs internet access for map tiles and location enabled.

## Build and run

1. Open the repository root in DevEco Studio 5.0.2 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Map Kit needs a manual signature registered in AGC.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a physical watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Clear the simulation intervals when the components disappear; replace them with Sensor Service Kit if real values are added (that also needs `ohos.permission.READ_HEALTH_DATA`).
- Never commit `agconnect-services.json` or signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
