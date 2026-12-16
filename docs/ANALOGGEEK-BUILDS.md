# TeleDrive by Analoggeek: installer builds

The **Analoggeek installer builds** GitHub Actions workflow can be run manually on the desired branch. It is configured to upload an Android universal debug APK, Windows x64 MSI and EXE, and an Apple Silicon macOS DMG as workflow artifacts. These builds have not yet been run or validated. Artifacts are not automatically published as releases. Android debug APKs use a debug key and are unsuitable for Play Store releases; Windows and macOS packages are not code-signed or notarized. Production distribution requires properly configured signing and testing on real devices.

Intel macOS and iOS are not supported by the copied project. Intel macOS needs an x86_64 TDLib/native dependency and matching VLC packaging; iOS needs an iOS application target, native Telegram integration, platform-specific features, and Apple provisioning/signing. Merely creating a workflow would not produce working installers for those platforms. No Intel DMG or iOS IPA is provided here.

The original source is credited in the root README and retains its Apache 2.0 license. The Android application ID and desktop bundle ID remain unchanged for compatibility; they do not indicate who publishes this repository. Updates now point to Analoggeek's repository, which must have its own releases for update checks to succeed.
