# 📱 SymphonyRecomp Ultimate — Community Android & Handheld Port

<p align="center">
  <a href="https://github.com/dmillerzx/SymphonyRecomp-Ultimate-Android/releases/latest">
    <img src="https://img.shields.io/github/v/release/dmillerzx/SymphonyRecomp-Ultimate-Android?label=Latest%20Android%20APK&color=brightgreen&style=for-the-badge" alt="Latest Android APK">
  </a>
  <a href="https://github.com/dmillerzx/SymphonyRecomp-Ultimate-Android/releases">
    <img src="https://img.shields.io/badge/Platform-Android%20arm64--v8a-blue?style=for-the-badge&logo=android" alt="Platform: Android arm64-v8a">
  </a>
  <img src="https://img.shields.io/badge/Graphics-OpenGL%20ES%201080p%2060FPS-red?style=for-the-badge&logo=opengl" alt="OpenGL ES 1080p 60FPS">
  <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/dmillerzx/SymphonyRecomp-Ultimate-Android">
    <img src="https://img.shields.io/badge/Updates-Obtainium%20Ready-purple?style=for-the-badge" alt="Obtainium Ready">
  </a>
  <img src="https://img.shields.io/badge/Verified-Retroid%20Pocket%205-blueviolet?style=for-the-badge" alt="Verified on Retroid Pocket 5">
  <a href="https://github.com/dmillerzx/SymphonyRecomp-Ultimate-Android/blob/android-port-ultimate/LICENSE">
    <img src="https://img.shields.io/github/license/dmillerzx/SymphonyRecomp-Ultimate-Android?style=for-the-badge&color=lightgrey" alt="License">
  </a>
  <img src="https://img.shields.io/badge/Game%20Data-BYOD%20Required-blue?style=for-the-badge" alt="BYOD Required">
  <a href="https://github.com/sponsors/dmillerzx">
    <img src="https://img.shields.io/badge/Sponsor-%40dmillerzx-pink?style=for-the-badge&logo=githubsponsors" alt="Sponsor @dmillerzx">
  </a>
  <a href="https://droidports.com/games/castlevania-sotn-ultimate-recomp/">
    <img src="https://img.shields.io/badge/Listed%20on-DroidPorts-2ea44f?style=for-the-badge" alt="Listed on DroidPorts">
  </a>
  <a href="https://github.com/dmillerzx/SymphonyRecomp-Ultimate-Android/issues">
    <img src="https://img.shields.io/github/issues/dmillerzx/SymphonyRecomp-Ultimate-Android?style=for-the-badge&color=orange" alt="GitHub Issues">
  </a>
  <a href="https://github.com/dmillerzx/SymphonyRecomp-Ultimate-Android/releases">
    <img src="https://img.shields.io/github/downloads/dmillerzx/SymphonyRecomp-Ultimate-Android/total?style=for-the-badge&color=teal" alt="Total Downloads">
  </a>
  <a href="https://github.com/dmillerzx/SymphonyRecomp-Ultimate-Android/actions/workflows/android-ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/dmillerzx/SymphonyRecomp-Ultimate-Android/android-ci.yml?style=for-the-badge&label=Android%20CI" alt="Android CI">
  </a>
</p>

> [!NOTE]
> **Native Android-Only Fork**: This repository is a community-driven fork maintained by [dmillerzx](https://github.com/dmillerzx) dedicated **exclusively to native Android (`arm64-v8a` / `x86_64`) handheld releases** of **Castlevania: Symphony of the Night (Ultimate v1.5)** — actively maintained and verified on the **Retroid Pocket 5** (Qualcomm Snapdragon 865, Adreno 650, Android 13).
>
> * **Android Releases Only**: We do **not** publish Windows, Linux, or macOS releases from this repository. Upstream desktop work lives at **BlackLabelHQ** and the upstream Android port lives at [sergiomanzur/SymphonyRecomp](https://github.com/sergiomanzur/SymphonyRecomp) / [sergiomanzur/RecompOne](https://github.com/sergiomanzur/RecompOne).
> * **SOTN Ultimate v1.5 Credit**: All Ultimate gameplay enhancements, Saturn content, PSP dub/script, and ROM hack patches belong to **[renanbianchi/sotn-ultimate](https://github.com/renanbianchi/sotn-ultimate)** (*Castlevania: SotN Ultimate*).
> * **Issue Reporting**: Please report Android-specific issues on [dmillerzx/SymphonyRecomp-Ultimate-Android/issues](https://github.com/dmillerzx/SymphonyRecomp-Ultimate-Android/issues) rather than upstream `BlackLabelHQ`, `sergiomanzur`, `renanbianchi/sotn-ultimate`, or SOTN Decomp trackers.
> * **No Game Assets (Pre-Patched Ultimate v1.5 Disc Required)**: This repository and its releases contain **no game data**. You must supply your own **pre-patched Castlevania: Symphony of the Night (Ultimate v1.5)** `.bin`/`.cue` or `.chd` disc image built using [renanbianchi/sotn-ultimate](https://github.com/renanbianchi/sotn-ultimate) (unpatched vanilla USA dumps are not supported).

> [!TIP]
> **Save Data & Checksum Verification**: Save files, memory cards, and runtime logs live in `/sdcard/Android/data/com.blacklabelhq.sotn/files/` (back up this folder before uninstalling if a signing key ever rotates). Every release includes a `.sha256` file (`sha256sum -c com.blacklabelhq.sotn-Signed.apk.sha256`).

<p align="center">
  <img src="docs/assets/icon.png" width="128" height="128" alt="SymphonyRecomp Ultimate Android Icon" /><br>
  <b>Native Android Handheld Port (arm64-v8a / OpenGL ES)</b><br>
  <i>Verified at 1080p 60 FPS on Retroid Pocket 5 (Snapdragon 865 / Adreno 650)</i>
</p>

| Castle Entrance Drawbridge (1080p 16:9 on RP5) | Castle Gatehouse (1080p 16:9 on RP5) |
| :---: | :---: |
| ![SymphonyRecomp Ultimate drawbridge widescreen on Retroid Pocket 5](docs/assets/android-drawbridge.png) | ![SymphonyRecomp Ultimate gatehouse widescreen on Retroid Pocket 5](docs/assets/android-gatehouse.png) |

---

### What Makes This Android Fork Different

| Feature | Android Handheld Implementation |
| :--- | :--- |
| **Ultimate v1.5 Static Recompilation** | Built against Ultimate v1.5 overlays (`main`, `dra`, `sel`, `st0`, `no3`, `te1`–`te4`, and stage overlays via `config_ultimate/` + `*Aliases.cs`) with verified hooks for `CamCol`, `SetNextRoomToLoad`, `RenderTilemap`, `InitFade`, `SetFadeWidth`, `SetFadeMode`, and `AllocPrimitives` |
| **QOL & Castle Entrance (`NO3`) Fixes** | Fixed `Skip Prologue` on Ultimate v1.5, gated `Tetra Spirit`/`Hellfire` behind `UseEasySpellInput`, fixed `DoGravityJump` early return, unhooked mis-mapped `RemoveFlashes` from `CreateHPNumMove`, and resolved the `NO3` stack-leak crash |
| **Expanded QoL, Cheats & Gladius Fixes (`v0.14.7`–`v0.14.9`)** | Exposes **2x XP Gain** and **2x Item Drop Rate** toggles (`func_800FCC74` / `func_800FE2D0`), **Gold Max** button, on-demand `bo4` / weapon swaps, Ultimate `StatusAddr` (`0x80097978`) fix for Cheats/Stats/Inventory, and `+0x20` `w0_000`/`w1_000` funcmap fix for Gladius |
| **Dual-Screen Map & Menu Nav (`v0.14.10`–`v0.14.11`)** | Intercepts Android Back/gesture nav in `DispatchKeyEvent`/`OnBackPressed` (plus `Select+Start`, `R3`, `Guide` chords) and adds an opt-in **Dual-screen castle map** (`Display` settings) via Android `Presentation` |
| **True 16:9 Widescreen & Edge Clamping** | Uses `WindowManager.MaximumWindowMetrics` / `Display.GetRealMetrics` for exact `1.778` (`1920x1080`) aspect detection, full `RenderTilemapWide` column expansion, and background edge clamping |
| **FMV, Room Fills & GLES Fixes** | Clamps cross-buffer `offY` in `GlCore.PresentDisplay`, embeds `room_fills.json` with unpacked asset fallback, reattaches GLES `_presentTex` to `_presentFbo`, and strips `noperspective` for Adreno stability |
| **60 FPS Handheld Tuning & Adaptive Icon** | Compiles Release with `PublishTrimmed=false` / `AndroidLinkMode=None`, removes per-flush `GlDiag` logcat spam and `glReadPixels` GPU stalls, defaults to `RenderScale = 2`, widens `WaitVBlanks` sleep margin (`4.0ms`), and includes a full-bleed adaptive icon |
| **Ultimate v1.5 Disc Validation** | Validates `SLUS_000.67` and `DRA.BIN` entry point (`0x800E3008`) on import/launch, clearly rejecting unpatched vanilla USA or older v1.4 discs instead of silently exiting |

---

### 🎮 Android Quick Start & Hardware Compatibility

1. **Download**: Grab `com.blacklabelhq.sotn-Signed.apk` from [GitHub Releases](https://github.com/dmillerzx/SymphonyRecomp-Ultimate-Android/releases/latest).
2. **Disc Import (In-App Picker)**: On first launch, use **Choose disc folder** (recommended on Android 13+ if `Downloads` hides `.bin`/`.cue`/`.chd` files) or **Choose disc files** to select your **pre-patched Castlevania: Symphony of the Night (Ultimate v1.5)** `.chd` file, or `.cue` and `.bin` files, from anywhere on internal storage or MicroSD. The app copies and indexes them into app-private storage once.
3. **Recommended Handheld Settings**:
   - **Render scale**: `2x` (default for locked 60 FPS on Snapdragon 865 / Adreno 650; adjustable up to `4x` in the in-game Display menu).
   - **Aspect ratio**: `Fitting the device` (`AutoDevice`, default) for automatic `16:9` widescreen on RP5 or `4:3` on 4:3 handhelds, with manual `4:3 original` / `16:9 widescreen` overrides.
4. **Obtainium Auto-Updates**: Add `https://github.com/dmillerzx/SymphonyRecomp-Ultimate-Android` in Obtainium with APK filter `\.apk$` to receive automatic updates.

---

## Features

- **Native Performance**: Statically recompiled PS1 MIPS to C#/.NET — no emulator and no BIOS file required.
- **Physical Controllers & Touch Controls**: Full handheld/Bluetooth/USB controller support with PlayStation / Xbox / Nintendo button layouts, plus a customizable PSX touch overlay (D-pad or virtual stick, opacity, and hide toggle).
- **Save States & Memory Cards**: 5 save-state slots plus `.mcr`/`.mcd`/`.sav` (and DexDrive/VGS) memory card import/export.
- **Quality of Life & Cheats**: Skip Prologue, Easy Spell Inputs, Gravity Boots jump fix, 2x XP Gain, 2x Item Drop Rate, Extra Invincibility Frames, Infinite Wing Smash, Colorblind palettes, Anti-Freeze toggles, item/relic/spell editor, and on-device Roslyn C# mod compilation.

---

## Building from Source

Building from source requires a compatible **SOTN Ultimate v1.5** disc image for recompilation and the **.NET 10 Android workload (`net10.0-android`)**:

```powershell
git clone --recursive https://github.com/dmillerzx/SymphonyRecomp-Ultimate-Android.git
cd SymphonyRecomp-Ultimate-Android
dotnet clean RecompOne.SoTN.Android.csproj -c Release
dotnet publish RecompOne.SoTN.Android.csproj -c Release -p:AndroidPackageFormat=apk
```

> **Note (`net10.0-android` Release)**: Always run `dotnet clean -c Release` before `dotnet publish -c Release -p:AndroidPackageFormat=apk` (without `-r android-arm64`) so Android JNI typemaps (`libxamarin-app.so`) stay intact.

---

## Upstream Project & Credits

- **Castlevania: SotN Ultimate v1.5**: **[renanbianchi/sotn-ultimate](https://github.com/renanbianchi/sotn-ultimate)** — Saturn areas, Saturn & PSP Maria, PSP dub/script, Castle Entrance rework, and ROM hack patches.
- **Upstream Android Port & Runtime**: **[sergiomanzur/SymphonyRecomp](https://github.com/sergiomanzur/SymphonyRecomp)** & **[sergiomanzur/RecompOne](https://github.com/sergiomanzur/RecompOne)** — PS1-to-.NET static recompilation runtime and Android host.
- **Desktop Recompilation & Mods**: **BlackLabelHQ** — original `SymphonyRecomp` architecture, widescreen patches, QOL, and mod system.
- **SOTN Decomp & Original Game**: The **SOTN Decomp** community and **Konami / KCET**.

---

## More Android Ports

Check out my other native Android ports on [github.com/dmillerzx](https://github.com/dmillerzx) (**OutRun 2006**, **Castlevania: SotN**, **Diddy Kong Racing**, **Banjo-Kazooie**, **SSX 3**), or track automatic APK updates with [Obtainium-Emulation-Pack](https://github.com/dmillerzx/Obtainium-Emulation-Pack).

---

## Support

If this project has been useful to you, you can support ongoing development on [GitHub Sponsors](https://github.com/sponsors/dmillerzx), [Ko-fi](https://ko-fi.com/dmillerzx), or [Buy Me a Coffee](https://buymeacoffee.com/dmillerzx). Totally optional—everything stays free and open source.
