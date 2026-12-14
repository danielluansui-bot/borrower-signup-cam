# Borrowers and faces: guided enrolment

_Working notes for a small project. Work in progress. Things move around between releases._

## Where it is at

A guided capture screen that coaches the borrower into a good enrolment photo before saving them. The use case I had in mind: a self-service desk recognises a registered borrower so they can check out without scanning a card.

The biometric part is the FaceOnLive on-device SDK (https://github.com/FaceOnLive/Face-Recognition-SDK-Android); this repo is the app around it.

## What I learned

- Overridden signatures follow the SDK reference. If your SDK build differs slightly, the compiler will tell you where.
- Retake is cheap and bad enrolments are expensive. Do not skip the review step.
- The capture module is optional in the SDK. Add its aar next to the main one.
- Children outgrow their enrolment photo quickly. Re-enrol under-16s once a year.

## Rough edges

- No instrumented tests that need a licence, so the SDK calls are only exercised by hand.
- The UI is deliberately plain.
- Thresholds (0.78 match, 0.50 liveness) are a first guess, not a measurement.

## Next

- [x] SDK-driven oval capture with coaching
- [ ] Capture two angles per person
- [ ] Show the quality report on the review panel
- [ ] Re-enrol flow for people who keep failing
- [ ] Large-text mode for assisted enrolment

## Running it

- [ ] Download the Android SDK from the FaceOnLive repo (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and copy the aar files into `app/libs/` (plus the capture module for the guided screen).
- [ ] Request a licence with your device's machine code (`FaceSdk.machineCode(context)`), then add `face.license=...` to `local.properties`.
- [ ] Sync Gradle in Android Studio (JDK 17).
- [ ] Use a physical device; liveness needs a real camera.
- [ ] Tap *Start enrolment*, follow the oval, then fill in the name and the card no. on the review panel.

## See also

Want the document and the face checked together? That is what [idv-agent](https://github.com/faceonlive/idv-agent) is for.
