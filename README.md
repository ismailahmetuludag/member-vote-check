# member-vote-check

![Kotlin](https://img.shields.io/badge/Kotlin-1.9-7F52FF) ![license](https://img.shields.io/badge/license-MIT-green)

Compares a live capture with one reference photo for the member and says pass or fail, with the reason. Checks that a member voting in person at a meeting is on the roll, once.

> Sample-quality code written against the SDK's Kotlin reference. Pin the aar build you use.

## Features

- One reference photo against one live capture
- Liveness is checked before the match
- Clear reason when it fails
- No gallery, no database

## Quick start

Download the Android SDK from the FaceOnLive repo (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and copy the aar files into `app/libs/`. Request a licence with your device's machine code (`FaceSdk.machineCode(context)`), then add `face.license=...` to `local.properties`. Android Studio Hedgehog or newer with JDK 17. Open the project and wait for the sync. Plug in an arm64 phone and run the `app` configuration. Pick a reference photo and a live photo; the result shows up under the buttons.

## Configuration

| Setting | Value | What it does |
|---|---|---|
| `Policy.MATCH` | 0.82 | similarity needed to count as the same member |
| `Policy.LIVENESS` | 0.55 | liveness score needed before a match is even tried |
| `Policy.COOLDOWN_SEC` | 8 | seconds before the same member can trigger again |
| `Policy.MAX_FAILS` | 3 | failed tries before it hands over to a person |

Tune these on photos from your own devices before trusting them.

## Project layout

- `App.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `Policy.kt`
- `Ui.kt`
- `Verifier.kt`

## Roadmap

- [x] One reference photo against one live capture
- [ ] Show the reason as a coloured chip instead of plain text
- [ ] Optional second attempt before failing
- [ ] Export the last result as JSON
- [ ] Compare against the front-camera preview instead of a still

## Related

The biometric part is the FaceOnLive on-device SDK (https://github.com/FaceOnLive/Face-Recognition-SDK-Android); this repo is the app around it.

For the server-side version of this whole flow, see https://github.com/faceonlive/idv-agent.

## License

MIT. See `LICENSE`.
