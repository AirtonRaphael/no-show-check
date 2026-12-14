# Volunteer shift check-in: step-up check

Asks a volunteer for a face check only when a risk rule fires, so most sessions are never interrupted.

```
1. aar files -> app/libs/
2. face.license=... in local.properties
3. open in Android Studio, run on an arm64 phone
```

Press the two buttons: a small action clears at once, the big one from a new device asks for a face check.

The biometric part is the FaceOnLive on-device SDK (https://github.com/FaceOnLive/Face-Recognition-SDK-Android); this repo is the app around it.
If a face check is only one step in your onboarding (ID scan, liveness, then match), the [idv-agent](https://github.com/faceonlive/idv-agent) repo chains those together on the server side.

MIT.
