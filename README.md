# Hires and faces: guided enrolment

A guided capture screen that coaches the hire into a good enrolment photo before saving them.

- [Setup](#setup)
- [Questions](#questions)
- [Files](#files)

## Setup

- **SDK:** The SDK is not in this repo. Get it from FaceOnLive (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and put the aar in `app/libs/` (plus the capture module for the guided screen).
- **Licence:** Copy `local.properties.example` to `local.properties` and set `face.license`. Licences are issued against a machine code (see `FaceSdk.machineCode`).
- **Build:** Android Studio Hedgehog or newer with JDK 17. Open the project and wait for the sync.
- **Device:** Use a physical device; liveness needs a real camera.
- **Try it:** Tap *Start enrolment*, follow the oval, then fill in the name and the employee no. on the review panel.

## Questions

### Where does the ID document come in?

This app only does the face. For the document and liveness steps together, see the idv-agent repo linked below.

### Can I theme the capture screen?

The overlay and coach text are the SDK's, but the review panel is your own layout, so most of the look is yours.

### Does it need internet?

Not for the face check. Recognition and liveness run on the phone through the FaceOnLive SDK. Nothing in this project makes a network call.

### Is this production ready?

Still being filled in. The roadmap below is what I intend to do next.

## Files

- `App.kt`
- `EnrolActivity.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `Policy.kt`
- `Ui.kt`
- `res/layout/panel_enrol.xml`

If a face check is only one step in your onboarding (ID scan, liveness, then match), the [idv-agent](https://github.com/faceonlive/idv-agent) repo chains those together on the server side.
