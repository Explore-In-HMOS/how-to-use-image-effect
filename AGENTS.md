# How to use Image Effects

HarmonyOS smart watch codelab that applies color filters to a bundled photo. The page decodes `rawfile/cat.jpg` into an RGBA_8888 `PixelMap`, keeps an untouched clone, and offers six buttons (NONE, GRAY, SEPIA, VINTAGE, COOL, WARM); each one runs `effectKit.createEffect(original).setColorMatrix(...)` and shows the result. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page; color matrices in a `.ts` file |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | Image Kit (`image`), ArkGraphics 2D (`effectKit`) |
| Permissions | None |
| Bundle name | `com.hmosdemos.wearable.how_to_use_image_effect` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Loads the image in `aboutToAppear`, `applyFilter()`, two rows of three filter buttons around the image |
| `entry/src/main/ets/lib/ColorEffects.ts` | The six 4x5 color matrices (`none`, `gray`, `sepia`, `vintage`, `cool`, `warm`) |
| `entry/src/main/resources/rawfile/cat.jpg` | Source photo |

## How the filters work

- Every filter starts from `pixelMapOriginal`, so filters do not stack.
- The button rows are `Object.keys(colorEffects).slice(0, 3)` and `.slice(3)`: a new matrix added to `ColorEffects.ts` lands in the second row automatically. Keep six entries or adjust the rows for the round screen.
- Matrices are 20 values (4 rows x 5 columns, last column is the offset), the format `setColorMatrix` expects.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
