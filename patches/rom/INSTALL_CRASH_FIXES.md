# Install the D4RK OS Android 13 crash fixes

This guide prepares source changes on the ROM build server. It does not claim that a ROM has been built or that the fixes have passed device testing.

## What the resource fixes do

1. **Individual App info:** selects the native `com.android.settings.overlay.FeatureFactoryImpl` when Google Settings Intelligence is absent. This prevents SettingsGoogle from selecting its missing Google battery-history provider. If SettingsGoogle defines the resource in its own vendor directory, that final definition must be aligned separately.
2. **Lock-screen long-press button:** sets SystemUI's `config_wallpaperPickerPackage` to the installed `com.android.wallpaper` ThemePicker instead of the absent Google Wallpaper package.

Current D4RK OS builds use `WITH_GMS=false` and `android_packages_apps_Settings:V3-END`, which removes the LineageParts preferences. The ConfigCenter Gestures shortcut is removed; native Settings still has its own Gestures page.

## 1. Clone ConfigCenter's integration branch

Run on the build server:

```sh
cd ~/havoc
test ! -e packages/apps/ConfigCenter
git clone --branch V3-END --single-branch \
    https://github.com/D4RK-Os/android_packages_apps_ConfigCenter.git \
    packages/apps/ConfigCenter
```

If `packages/apps/ConfigCenter` already exists, preserve it and update it deliberately rather than deleting it.

## 2. Add the product include

Open the top-level product makefile that already selects the ROM and GApps configuration:

```sh
PRODUCT_MK="/path/to/havoc/top-level-product.mk"
${EDITOR:-vi} "$PRODUCT_MK"
```

Add this direct include **after** the GApps/product configuration:

```make
include packages/apps/ConfigCenter/product/d4rk_crash_fixes.mk
```

Do not use `inherit-product` for this line. The direct include ensures the corrective product overlay precedes inherited overlay paths.

## 3. Verify build variables after `lunch`

```sh
cd ~/havoc
source build/envsetup.sh
lunch your_existing_on7xelte_target

get_build_var PRODUCT_PACKAGE_OVERLAYS
get_build_var PRODUCT_ENFORCE_RRO_EXCLUDED_OVERLAYS
get_build_var PRODUCT_PACKAGES | tr ' ' '\n' | grep -x LineageParts
```

Before building, verify:

- `packages/apps/ConfigCenter/product/overlay` is the first matching product-overlay root.
- The same path is present in `PRODUCT_ENFORCE_RRO_EXCLUDED_OVERLAYS`.
- The final command prints nothing.

## 4. Handle a separate SettingsGoogle factory resource on older checkouts

The base Android 13 Settings source already uses the native factory. SettingsGoogle may override it from a separate vendor resource directory, which the `packages/apps/Settings` overlay cannot target.

Find the final definition and SettingsGoogle module files:

```sh
cd ~/havoc
rg -n --glob='*.xml' 'config_featureFactory' packages vendor device
rg -n 'SettingsGoogle|overrides:[[:space:]]*\[?[[:space:]]*"Settings"' \
    packages vendor device
```

If the final SettingsGoogle XML still contains `com.google.android.settings.overlay.FeatureFactoryImpl`, preview the guarded one-value change first:

```sh
SETTINGS_OVERRIDE_XML="/path/to/the/actual/SettingsGoogle/config.xml"

python3 packages/apps/ConfigCenter/tools/fix_rom_crash_resources.py \
    --settings-config "$SETTINGS_OVERRIDE_XML"
```

Review the diff. Only then apply it:

```sh
python3 packages/apps/ConfigCenter/tools/fix_rom_crash_resources.py \
    --settings-config "$SETTINGS_OVERRIDE_XML" --apply
```

The tool creates a `.d4rk-crash-fix.bak` backup and refuses unknown, duplicate, or markup-containing definitions.

Current D4RK OS selects native `Settings` via `WITH_GMS=false` and does not need this resource edit.

## 5. Build and flash using your normal server process

No generic build or flashing command is provided here because the device/product invocation belongs to the server configuration. Review the source changes, then use the project's established build and installation procedure.

## 6. Verify after the new build is installed

```sh
adb shell pm path org.lineageos.lineageparts
adb shell cmd overlay lookup --user 0 \
    com.android.settings com.android.settings:string/config_featureFactory
adb shell cmd overlay lookup --user 0 \
    com.android.systemui com.android.systemui:string/config_wallpaperPickerPackage
adb shell cmd package resolve-activity --brief \
    -a android.intent.action.SET_WALLPAPER -p com.android.wallpaper
```

Expected results:

- `pm path` prints no LineageParts APK.
- Settings reports `com.android.settings.overlay.FeatureFactoryImpl`.
- SystemUI reports `com.android.wallpaper`.
- `ACTION_SET_WALLPAPER` resolves to the installed ThemePicker.

Then manually retest:

1. Settings → Display.
2. Individual App info and native Settings → Gestures.
3. The actual lock-screen long-press settings button.

## Not verified by this repository work

- No ROM was built.
- No APK or ROM was installed.
- Nothing was flashed.
- The build-server product and GApps files were not available for inspection.
- The resulting behavior has not been tested on a device.
