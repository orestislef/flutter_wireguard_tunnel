## 0.1.3

- A screenshot for the pub.dev listing.
- The example app shows the tunnel state and the public key of the device as cards. Its Android project moved to Android Gradle Plugin 9.3.1, Kotlin 2.4.20 and Gradle 9.5.0, which Flutter 3.50 needs to build it.
- The plugin itself is unchanged.

## 0.1.2

- Example app on [material_ui](https://pub.dev/packages/material_ui) (`package:material_ui/material_ui.dart`), the Material library that replaced `package:flutter/material.dart` in Flutter 3.47. It now needs Dart 3.13 and Flutter 3.47, and its dependencies are at their latest versions. The plugin itself does not use Material and is unchanged, as are its requirements.

## 0.1.1

- Android: WireGuard library `com.wireguard.android:tunnel` 1.0.20260102. Its native libraries are 16 KB page aligned. 0.1.0 used 1.0.20230706, whose libraries are only 4 KB aligned, and Google Play rejects apps with those ("Your app does not support 16 KB memory page sizes"). No API changes.

## 0.1.0

First release.

- `WireGuardTunnel`: `prepare`, `start`, `stop`, `state`, `isPrepared`, `publicKey`.
- `WireGuardConfig` with one interface and one peer: addresses, allowed IPs, DNS, MTU, keepalive, own or device private key, preshared key. Checked before it reaches the platform. `WireGuardConfig.parse` reads wg-quick files.
- Android on the WireGuard GoBackend (`com.wireguard.android:tunnel`). Device key encrypted with an Android Keystore key.
- iOS through a packet tunnel extension with WireGuardKit and a prebuilt wireguard-go. Device key in the Keychain. `dart run flutter_wireguard_tunnel:setup_ios` copies the extension kit into the app.
- The tunnel goes down when the app is closed, on both platforms.
