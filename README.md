# Camera gate for the main gate

![arm64](https://img.shields.io/badge/ABI-arm64--v8a-lightgrey) ![Kotlin](https://img.shields.io/badge/Kotlin-1.9-7F52FF) ![MIT](https://img.shields.io/badge/license-MIT-green)

## What's new

**0.1.0** — first cut

- Continuous camera stream with a throttled analyzer
- Liveness-gated identification
- Per-person cooldown so decisions do not repeat
- Front camera, portrait or landscape

**Unreleased** — planned

- Hold-to-confirm to avoid walk-by triggers
- Sound and vibration feedback
- Per-person cooldown persisted across restarts
- Door relay output over HTTP

## About

Watches the live camera at the main gate and reports one decision per attendee per cooldown window. Matches ticket holders to the photo they registered with at the gate.

FaceOnLive provides the engine ([Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)); this project is the use-case code on top of it.

## Getting started

- **SDK:** The SDK is not in this repo. Get it from FaceOnLive (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and put the aar in `app/libs/`.
- **Licence:** You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`.
- **Build:** Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync.
- **Device:** Deploy to a phone, not an emulator.
- **Try it:** Grant the camera permission and stand in front of the phone. The banner changes when someone is recognised.

## Links

Want the document and the face checked together? That is what [idv-agent](https://github.com/faceonlive/idv-agent) is for.
