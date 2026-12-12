# FLUXMOLT • Offline Android physics puzzle game

Build a rover that jumps on its own. Fit a sensor to the nose, wire it to a jump coil and hold Drive. Can you clear both gaps before the landing knocks your machine off balance?

**[Download FLUXMOLT 1.2 for Android](https://github.com/biteasier/fluxmolt/releases/download/v1.2.0/Fluxmolt-1.2.0.apk)** · [Release notes and checksums](https://github.com/biteasier/fluxmolt/releases/tag/v1.2.0) · [Report an issue](https://github.com/biteasier/fluxmolt/issues)

![A sensor-controlled rover jumps a gap on the Twin Signals course](images/jump.jpg)

## Install on Android

1. Download the signed APK above on a phone running Android 7.0 or newer with an up-to-date Android System WebView.
2. Open the APK and follow Android’s installation prompts. The ZIP and tar.gz files on GitHub contain the showcase, not the game.
3. Turn your phone sideways. Choose **Play** for the first puzzle or **Aurora Works** to try the new parts immediately.

The public package is `com.biteasier.fluxmolt`. It installs separately from earlier debug builds. To move a machine, export its blueprint in the old app and import it into the same level in the new app. Stars and times stay with the original installation.

## Try Twin Signals

Open **Aurora Works → 6**. Mount the motor to the left of Piko and a sensor to the right. Put a wheel under each. Place a jump coil above the pod and set both the sensor and coil to **J**. The dotted line shows the control connection.

![Six-part assembly showing the sensor connected to the jump coil](images/twin.jpg)

Tap **Test** and hold the right arrow. The first beacon triggers the coil. Watch the recharge timer before the next jump. For a demonstration, open **Tools → Hints → Outline → Watch solution**.

## Explore the workshop

- Solve 40 levels across five worlds and earn up to 120 stars.
- Build with 21 parts including rockets, magnets, shields, air brakes and sensors.
- Experiment in the sandbox, share blueprint codes or play the daily challenge.
- Inspect joints and replay a run in slow motion to find out what went wrong.

![A shield protecting the rover as it passes through a pink energy curtain](images/shield.jpg)

## How it works

FLUXMOLT uses a Kotlin and Jetpack Compose Android host with a local WebView. Planck.js steps the physics simulation 60 times per second. A sensor triggers its control group when it reaches a beacon. Moving it forward changes the launch point.

Developed with help from GPT-6.3 Astra in OpenAI Codex. Gameplay runs offline, with no account or AI service required. This is an independent project with no endorsement by OpenAI or Google.

## Privacy and distribution

The game stores progress and blueprints locally and requests no internet permission. Device backup settings may apply. If you report a problem, include the course, Android version and reproduction steps. Avoid personal details in public issues.

This repository hosts the Android download, screenshots and [third-party notices](NOTICES.md). The game source is not published here.
