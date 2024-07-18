# school-gate-scanner

![platform](https://img.shields.io/badge/platform-Android-3DDC84) ![language](https://img.shields.io/badge/Kotlin-1.9-7F52FF) ![minSdk](https://img.shields.io/badge/minSdk-24-blue) ![license](https://img.shields.io/badge/license-MIT-green)

Watches the live camera at the school gate and reports one decision per guardian per cooldown window. Staff at the gate scan whoever arrives to collect a child and see whether they are on the approved list.

> Still being filled in. The roadmap below is what I intend to do next.

## Features

- Continuous camera stream with a throttled analyzer
- Liveness-gated identification
- Per-person cooldown so decisions do not repeat
- Front camera, portrait or landscape

## Quick start

Download the Android SDK from the FaceOnLive repo (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and copy the aar files into `app/libs/`. Licence: ask FaceOnLive for a key for your machine code, then set `face.license=` in `local.properties`. Import the project in Android Studio. It builds with compileSdk 34 and minSdk 24. Use a physical device; liveness needs a real camera. Grant the camera permission and stand in front of the phone. The banner changes when someone is recognised.

## Configuration

| Setting | Value | What it does |
|---|---|---|
| `Policy.MATCH` | 0.85 | similarity needed to count as the same guardian |
| `Policy.LIVENESS` | 0.60 | liveness score needed before a match is even tried |
| `Policy.COOLDOWN_SEC` | 12 | seconds before the same guardian can trigger again |
| `Policy.MAX_FAILS` | 2 | failed tries before it hands over to a person |

Tune these on photos from your own devices before trusting them.

## Project layout

- `App.kt`
- `FaceSdk.kt`
- `GateController.kt`
- `MainActivity.kt`
- `Policy.kt`
- `Ui.kt`

## Roadmap

- [x] Continuous camera stream with a throttled analyzer
- [ ] Hold-to-confirm to avoid walk-by triggers
- [ ] Sound and vibration feedback
- [ ] Per-person cooldown persisted across restarts
- [ ] Door relay output over HTTP

## Related

FaceOnLive provides the engine ([Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)); this project is the use-case code on top of it.

Part of a bigger KYC flow? There is a server-side agent for the whole thing: [FaceOnLive/idv-agent](https://github.com/faceonlive/idv-agent).

## License

MIT. See `LICENSE`.
