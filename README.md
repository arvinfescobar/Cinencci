Cinencci

Cinencci is an offline-first Android music player built with Kotlin, Jetpack Compose (Material 3), and native C++17 NDK audio/DSP modules. Designed around precise audio reproduction, advanced signal processing, and a refined listening experience, Cinencci combines native Android audio capabilities with a dedicated high-precision DSP engine.

Screenshots

<p align="center">
  <img src="screenshots/now-playing.jpg" width="30%" alt="Cinencci Now Playing">
  <img src="screenshots/library.jpg" width="30%" alt="Cinencci Library">
  <img src="screenshots/engine.jpg" width="30%" alt="Cinencci Engine">
</p>Key Capabilities

- Audio Transport & Output Inspection: Native AAudio (MMAP Exclusive & Shared), AudioTrack Direct/Offload, Android 14+ "AudioMixerAttributes" USB Bit-Perfect negotiation, USB Bit-Perfect via libusb, and negotiated Bluetooth A2DP codec telemetry.
- 64-bit Studio DSP & Spatial Audio: Double-precision Parametric EQ, Crossfeed, Pultec-style EQ, Tube Harmonics, Stereo Width, partitioned FFT FIR convolution with custom ".wav" impulse response import, 4-stem Acoustic Isolation, and native C++ Spatial Audio Framework (SAF) featuring Binaural/Ambisonics/SOFA HRTF rendering with 3-DOF head tracking.
- Audio Signal Diagnostics: Audio signal-path reporting, true-peak anti-clipping protection, real-time 64-band FFT spectrum visualization, and Dynamic Range (DR) detection using embedded tags or offline PCM signal analysis.
- Library & Playback Experience: Storage Access Framework / MediaStore hybrid scanning, synchronized ".lrc" and embedded lyrics, cue/bookmark loop regions, home screen playback widgets, and adaptive layouts for phones, foldables, tablets, and Digital Audio Players (DAPs).

Tech Stack

- UI: Kotlin, Jetpack Compose, Material Design 3, Coil
- Database: Room ("AppDatabase") with versioned migrations
- Native / NDK: C++17, CMake ("3.22.1"), Android NDK ("28.2.13676358"), AAudio, MediaNDK, SAF, KissFFT, Eigen, libmysofa, zlib
- Testing: JUnit4, Kotlin Coroutines Test, Robolectric

Release & Installation

Current Release: v1.14.0

Download the latest release from the official GitHub Releases page:

"Download Cinencci v1.14.0" (https://github.com/arvinfescobar/Cinencci/releases)

Installation

1. Download the latest Cinencci APK from GitHub Releases.
2. Open the downloaded APK on your Android device.
3. If prompted, allow installation from unknown sources for your browser or file manager.
4. Follow the installation instructions.
5. Launch Cinencci and enjoy your music.

System Requirements

- Android 8.0 (Oreo) or later.
- Compatible Android device.
- Compatible external USB DAC for USB audio functionality.
- USB audio functionality may require additional device permissions and compatible hardware.

Development Setup

1. Prerequisites

Ensure the following development tools are installed:

- Android Studio with Android Gradle Plugin compatible with "compileSdk = 36".
- Android SDK 36.
- Android NDK "28.2.13676358".
- CMake "3.22.1".
- JDK 11 or a compatible Gradle-supported JDK.

Project SDK Configuration:

Configuration| Version
"compileSdk"| 36
"minSdk"| 26
"targetSdk"| 36
Android NDK| 28.2.13676358
CMake| 3.22.1

2. Clone the Repository

Clone the repository and navigate to the project directory:

git clone https://github.com/arvinfescobar/Cinencci.git
cd Cinencci

3. Environment Configuration

For local development:

- Copy ".env.example" to ".env" if you need local Secrets Gradle Plugin properties.
- Keep ".env" excluded from Git version control.
- Configure release signing through environment variables rather than committing signing credentials.

Required release signing variables:

- "KEYSTORE_PATH"
- "STORE_PASSWORD"
- "KEY_PASSWORD"

Never commit keystore files, passwords, or other sensitive signing credentials to the repository.

4. Build & Run

Build the debug APK:

./gradlew :app:assembleDebug

The generated APK will be available under:

app/build/outputs/apk/debug/

You can install and run the application on a compatible Android device or use Android Studio for development and debugging.

5. Run Tests

Execute the debug unit test suite:

./gradlew :app:testDebugUnitTest

This runs the configured unit tests using JUnit4, Kotlin Coroutines Test, and Robolectric.

About & Transparency

Cinencci is a personal project conceptualized, designed, and directed by Arvin Escobar.

The application was brought to life through AI-assisted development, guided by my own product ideas, technical direction, interface decisions, and audio engineering vision.

I am making Cinencci and its source code available for free so others can explore, learn from, and build upon the project within the terms of its license.

License

Copyright (c) 2026 Arvin Escobar

Cinencci is licensed under the PolyForm Noncommercial License 1.0.0.

Permissions

You are free to:

- View and study the source code.
- Copy and modify the software.
- Redistribute original or modified versions.
- Use the software for personal, educational, research, and other non-commercial purposes.

Restrictions

Commercial use is strictly prohibited.

You may not:

- Sell Cinencci or any modified version of it.
- Distribute paid versions or offer the software through paid app listings.
- Monetize the software through subscriptions, in-app purchases, advertisements, or other commercial arrangements.
- Commercially exploit derivative works.

See the ""LICENSE"" (./LICENSE) file in the root of this repository for the complete legal terms.
