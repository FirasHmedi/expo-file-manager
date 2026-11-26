# RESCUE-LOG — M1 Expo File Manager

Fork of martymfly/expo-file-manager (MIT), upstream commit 48ffd11. Stack: Expo SDK 47 managed, React Native 0.70.5, TypeScript, 10 screens.

## Baseline (measured 2026-11-26 on Firas's Mac, no code changed)
Tools: macOS 14.4, Node 22.19.0, Yarn 1.22.22, OpenJDK 17.0.16 (Zulu), Android SDK platforms 35/36/37 + build-tools 35–37 (Gradle added build-tools 30.0.3 and platform 31 during the build), emulator 36.1.9, AVD Pixel_8. **No Xcode** (Command Line Tools only), no CocoaPods.

| Check | Result |
|---|---|
| `yarn install --frozen-lockfile` | OK (98 s, patch-package applied react-native-image-viewing patch) |
| `npx tsc --noEmit` | FAIL: 1 error, screens/FileTransfer.tsx(48,13) TS2345, useEffect returns a Socket instead of a cleanup |
| `npx expo-doctor` (1.21.9) | FAIL: 3/16 checks fail. app.json `splash.backgroundColor` schema error; SDK 47 targets Android API <= 33 (Play requires >= 34, needs SDK >= 50); expo-av 13.0.2 (want ~13.0.3), react-native 0.70.5 (want 0.70.8) |
| `npx expo run:android` (emulator Pixel_8) | FAIL after prebuild, Gradle 7.5.1, 3 min 35 s: `Execution failed for task ':expo-modules-core:prepareBoost'. Could not read .../boost_1_76_0.tar.gz. Not in GZIP format` (the boost download URL now returns an HTML page), then `java.lang.StackOverflowError`. App never installed. |
| `npx expo run:ios` | NOT ATTEMPTED: no Xcode / simulator / CocoaPods on this Mac |
| Tests | none in repo |

Generated android/, index.js, metro.config.js and prebuild's package.json/yarn.lock edits were removed after measuring; nothing generated was committed.

## Sessions
| Date | Start–end | Who | What | Checks | Result |
|---|---|---|---|---|---|
| 2026-11-26 | — | Claude (Mac) | Fork, kit, baseline only. No app code touched. | see baseline | — |
