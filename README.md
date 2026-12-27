# NativeForgeRom

**NativeForgeRom — Android Framework & System Modification PIF • Bootloader Spoof • Apps/Games Spoof • HMA**

Developed by **[Ahmad Wael](https://github.com/ahmadwael)**  
Repository: [ahmadwael/NativeForgeRom](https://github.com/ahmadwael/NativeForgeRom)

NativeForgeRom is a toolkit for modifying Android framework and system components to customize selected system behaviors. It integrates framework-level patches, runtime components, and configuration tools into a unified patching workflow, providing a structured approach to system-level customization across supported HyperOS versions.

NativeForgeRom is an independently maintained derivative project based on **FrameworkForgePatcher**, originally created by **[Jefino9488](https://github.com/Jefino9488)**.

Original project: [FrameworkForgePatcher](https://github.com/FrameworksForge/FrameworkForgePatcher)  
Upstream license attribution: [Jefino9488/FrameworkForgePatcher](https://github.com/Jefino9488/FrameworkForgePatcher)

## Status & Compatibility

NativeForgeRom is primarily designed for **Xiaomi HyperOS**. Has been tested successfully on:

- **HyperOS 4 — Android 17**
- **HyperOS 3 — Android 16**
- **HyperOS 2 — Android 15**

NativeForgeRom may work on other Android systems, but they have not been tested. If you choose to try it on an untested system, do so at your own risk.

**For users who want to test NativeForgeRom on systems other than HyperOS:**

- Do not patch the system's `Settings.apk`.
- Instead, use the **`NFR-Manager.apk`** application included in the project files under [Releases](https://github.com/ahmadwael/NativeForgeRom/releases).
- NFR Manager requires **root access** to work.
- Use NFR Manager to configure and customize NativeForgeRom settings.

## Features

- **Native Spoofing:** Customize supported device identity, build information, and system properties.
- **Play Integrity & PIF:** Framework-level modifications and controls for supported PIF profiles and target applications.
- **Keybox & Attestation:** Keybox management and certificate/attestation-related framework components.
- **App Spoofing:** Configure device profiles for supported individual applications.
- **HMA (Hide My Apps):** Control application visibility through supported hiding and caller-visibility rules.
- **Secure Flag Control:** Modify handling of secure-window restrictions related to screenshots and screen recording.
- **Settings Integration:** Optional integration of NativeForgeRom controls into the system Settings application.
- **NFR Manager:** A separate application for managing supported features when Settings integration is not used.

## Screenshots

### NFR Manager

The standalone manager interface for configuring NativeForgeRom features.

<p align="center">
  <img src="screenshots/manager-master-device.webp" width="30%" alt="NFR Manager — Master Switch and Device Profile" />
  <img src="screenshots/manager-keybox.webp" width="30%" alt="NFR Manager — Hardware Keystore" />
  <img src="screenshots/manager-app-spoofing-hma.webp" width="30%" alt="NFR Manager — App Spoofing and HMA" />
</p>

### NativeForgeRom Settings Integration

NativeForgeRom controls integrated directly into the system Settings application.

<p align="center">
  <img src="screenshots/settings-master-device.webp" width="30%" alt="Settings Integration — Master Switch and Device Profile" />
  <img src="screenshots/settings-keybox-spoofing.webp" width="30%" alt="Settings Integration — Keybox and App Spoofing" />
  <img src="screenshots/settings-hma.webp" width="30%" alt="Settings Integration — HMA" />
</p>

## Deployment Methods

NativeForgeRom supports two deployment approaches:

- **Inside ROM:** Apply the patches to an unpacked ROM and integrate the generated files into the system image.
- **Root Module:** Package the generated components for installation through a supported root-module environment.

Settings integration is optional. When the system Settings application is not patched, **NFR Manager** can be used instead and requires root access.

## Guides

- [Automatic Patcher Guide](Guides/Automatic%20Patcher%20Guide.md) — setup, required input files, running the patcher, and replacing the generated files.
- [Manual Patcher Guide](Guides/Manual%20Patcher%20Guide.md) — manual framework and services patching, runtime files, and ROM integration.

## License

NativeForgeRom retains the original **FrameworkForgePatcher Non-Commercial Attribution License** unchanged. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).

Use, modification, and redistribution must comply with the original license, including its non-commercial, attribution, notice-preservation, and modification-documentation requirements. No commercial use or relicensing is granted here.

## Reusing NativeForgeRom

When reusing, forking, adapting, or redistributing NativeForgeRom:

- Keep the original [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
- Document your modifications.
- Follow all conditions of the upstream license.
- Preserve clear credit to both projects. The following attribution is recommended:

> NativeForgeRom — developed by **Ahmad Wael**: https://github.com/ahmadwael/NativeForgeRom  
> Based on FrameworkForgePatcher — created by **Jefino9488**: https://github.com/FrameworksForge/FrameworkForgePatcher  
> Upstream license attribution: https://github.com/Jefino9488/FrameworkForgePatcher

The NativeForgeRom credit is an additional attribution request; it does not amend or replace the original upstream license.

## Credits

- [**FrameworkForgePatcher — Jefino9488**](https://github.com/FrameworksForge/FrameworkForgePatcher) — Original upstream project and base for NativeForgeRom.
- [**Play Integrity Fix [INJECT]**](https://github.com/jyotidwi/PlayIntegrityFix) — chiteroman, KOWX712 — PIF profile formats and spoofing concepts.
- [**AlwaysStrong**](https://gitlab.com/Evokerr/AlwaysStrong) — Evokerr, JingMatrix, Enginex0, osm0sis, KOWX712 — Strong Integrity and keybox/attestation approaches.
- [**TrickyStoreOSS — beakthoven**](https://github.com/beakthoven/TrickyStoreOSS) — KeyStore attestation behavior and implementation concepts; NativeForgeRom has an independent implementation.
- [**TEESimulator — JingMatrix**](https://github.com/JingMatrix/TEESimulator) — KeyStore attestation behavior and implementation concepts; NativeForgeRom has an independent implementation.
- [**resetprop-rs — Enginex0**](https://github.com/Enginex0/resetprop-rs) — Reference tooling for Android system-property operations.
- **Obito (XdPreference Inject Module)** — XML preference injection into Android Settings.
- [**Kaorios Toolbox — hzzmonetvn**](https://github.com/hzzmonetvn/Kaorios-Toolbox) — Android framework hook points and patching techniques.
- [**Keybox Hub — hzzmonetvn**](https://github.com/hzzmonetvn/keyboxhub-web) — Keybox-related information and checks.
- [**get_the_canary_miner — Vagelis1608**](https://github.com/Vagelis1608/get_the_canary_miner) — Android Canary build information retrieval.
- [**Magisk / magiskpolicy — topjohnwu**](https://github.com/topjohnwu/Magisk) — SELinux policy inspection and modification.
- **WSMALI, WDexSearcher, WDexUpdater, WArscTool**
- [**Apktool**](https://github.com/iBotPeaches/Apktool), [**smali / baksmali / dexlib2**](https://github.com/baksmali/smali), [**APKEditor**](https://github.com/REAndroid/APKEditor), and **zipalign** — APK and DEX processing/build tools.
- [**KernelSU**](https://github.com/tiann/KernelSU), [**APatch**](https://github.com/bmax121/APatch), and [**Magisk**](https://github.com/topjohnwu/Magisk) — Root and module ecosystems considered for deployment compatibility.
- [**ChatGPT — OpenAI**](https://chatgpt.com/) — AI-assisted research, Bulid and organized repo

For complete credits, source links, and details about how each project or tool was used, see [CREDITS.md](CREDITS.md).
