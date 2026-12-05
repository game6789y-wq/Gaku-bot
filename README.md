# MaaHatsuboshiTA Android

Native Android companion/controller project inspired by [Carpenter-MK1/MaaHatsuboshiTA](https://github.com/Carpenter-MK1/MaaHatsuboshiTA).

> **Status: early functional foundation.** The app supports local ADB Wireless Debugging discovery, pairing, authenticated TLS connection, and a read-only device-model probe. These flows still need validation on physical devices and across OEM Android builds.

## Architecture

- **Kotlin + Jetpack Compose** — Android application and dashboard.
- **Kadb** — ADB Wireless Debugging pairing, authenticated transport, and read-only shell probe.
- **Android Keystore + AES-256-GCM** — protects the persisted ADB RSA host identity at rest.
- **C++ + JNI + CMake** — native library foundation.
- **Rust** — platform-independent task-state core with unit tests.
- **GitHub Actions** — Rust tests, Android debug APK build, checksum verification, and artifact upload.

## Implemented

- Compose dashboard for target IPv4 address, ADB connect port, pairing port, and pairing code.
- IPv4, port-range, and six-digit pairing-code validation.
- DNS-SD discovery for `_adb-tls-pairing._tcp` and `_adb-tls-connect._tcp` services on the local network.
- Displays discovered service address, port, and name; selecting an endpoint fills the matching field.
- Removes discovered endpoints when their services disappear.
- ADB-compatible RSA-2048 host identity encrypted at rest with AES-256-GCM; the wrapping key is held in Android Keystore.
- Wireless ADB pairing using the six-digit code entered from the target device.
- Authenticated ADB TLS connection followed by a read-only `getprop ro.product.model` probe.
- Rust task-state machine with start, pause, resume, complete, and fail transitions plus unit tests.
- CI workflow for Rust tests and Android debug APK build.

## Not implemented

- Persistent ADB session state, explicit disconnect, timeout, and reconnect handling.
- Remote screen capture or streaming.
- Touch/key input forwarding.
- OCR, template matching, or game recognition.
- Daily, Contest, Farm New Account, or other automation pipelines.
- Rust task engine integration with the Android application.

Network discovery is not pairing: a service appearing in the list only means its DNS-SD advertisement was found. Pairing requires the code displayed by the target device and Wireless Debugging enabled on that device. The app does not obtain or infer the pairing code.

## Test on devices

1. Install the debug APK on the controller Android device.
2. Connect controller and target to the same Wi-Fi network.
3. On the target, open Developer options → Wireless debugging.
4. Start scanning in the app.
5. Select the discovered pairing endpoint and enter the pairing code shown on the target.
6. After pairing, select or enter the separate connect endpoint and run the read-only device identification probe.

Some routers isolate Wi-Fi clients or block multicast DNS; discovery may not work even when both devices have internet access. Pairing and connection behavior must be tested on real devices before claiming OEM compatibility.

## Build locally

Requirements: JDK 17, Android SDK Platform 37, CMake 3.22.1, and Gradle 9.3.1 (or the compatible Gradle version required by Android Gradle Plugin 9.1.1).

```bash
gradle --no-daemon assembleDebug
cd rust && cargo test --locked
```

APK output: `app/build/outputs/apk/debug/app-debug.apk`

## CI and artifacts

See [GitHub Actions](https://github.com/game6789y-wq/Gaku-bot/actions). A debug APK is available only after a successful workflow run, verification, and artifact upload. A debug artifact is not a production release.

## Roadmap

1. Restore a passing Android build with a toolchain compatible with Kadb's Android API requirement.
2. Validate pairing, TLS authentication, and the read-only shell probe on physical Android devices.
3. Add persistent connection state, timeout, disconnect, and reconnect handling.
4. Implement authorized screen capture and input forwarding.
5. Add OCR and template matching.
6. Port automation pipelines only after reviewing upstream licenses and dependencies.
7. Test on multiple OEM builds and document verified compatibility.

## Security and licensing

Kadb is an Apache-2.0 licensed third-party dependency: [flyfishxu/Kadb](https://github.com/flyfishxu/Kadb). The app encrypts the persisted ADB host private key with an AES wrapping key held in Android Keystore. The unwrapped RSA key exists in memory during protocol operations. Only connect to devices you own or are authorized to control. Never log or commit pairing codes, ADB private keys, credentials, or private screen content.

This project is inspired by the upstream project. Review its license and all third-party notices before reusing source code, resources, models, binaries, or framework components. No upstream automation assets are claimed to be included in this foundation.
