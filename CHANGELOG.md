# Changelog

All notable changes to NativeForgeRom are documented here.

## [1.0.0] - 2026-12-27

First public release.

### Features
- Framework-level spoofing and integrity controls integrated into Android Settings.
- Global NativeForge master switch.
- Secure-window flag control for supported screenshot and screen-recording restrictions.
- PIF controls for Google Play Services, Google Play Store, and Google Photos.
- Built-in PIF device selection and custom profile import from JSON or PROP files.
- Custom security-patch configuration.
- Keybox management: enable or disable Keybox use, apply it globally or to selected target apps, download available Keybox files, import a custom XML file, and clear the custom Keybox.
- Per-app and game spoofing with configurable device profiles.
- Custom device-profile creation, editing, selection, and removal.
- HMA (Hide My Apps) controls, including custom-app hiding, blacklist and whitelist management, caller-specific visibility rules, and HMA rule management.
- Force-stop action for configured spoofed applications.
- Remote configuration for Canary Miner device lists and the KeyboxHub verification-file endpoint.
- Persistent fallback values for remote endpoints when remote configuration cannot be refreshed.
- Canary Miner source selection for device and beta profile lists.
- Background retrieval of remote configuration and device lists.
- Independent per-source device-list caching and a 23-minute cache for Canary Miner endpoint configuration and fetched device lists.

### Compatibility
Tested successfully on:
- HyperOS 2 — Android 15
- HyperOS 3 — Android 16
- HyperOS 4 — Android 17

### Notes
- NativeForgeRom is primarily designed for Xiaomi HyperOS. Other Android systems have not been confirmed as tested.
