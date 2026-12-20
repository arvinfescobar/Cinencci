Cinencci

Cinencci is an offline-first Android music player built around precise audio reproduction, advanced signal processing, and a refined listening experience.

Combining native Android audio capabilities with a dedicated C++17 DSP engine, Cinencci brings together high-precision audio processing, spatial audio rendering, and comprehensive playback controls in one application.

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

Latest Release

<escape>**</escape>Version 1.14.0

Download the latest version of Cinencci from the official GitHub Releases page.

"Download Cinencci" (https://github.com/arvinfescobar/Cinencci/releases)

Installation

1. Download the latest APK from the Releases page.
2. Open the downloaded APK on your Android device.
3. Allow installation from unknown sources if Android requests permission.
4. Complete the installation.
5. Open Cinencci and start listening.

System Requirements

- Android 8.0 (Oreo) or later.
- Compatible Android device.
- Compatible external USB DAC for USB audio functionality.
- USB audio operation may require additional device permissions and compatible hardware.

About

Cinencci is a personal project conceptualized, designed, and directed by Arvin Escobar.

The application was brought to life through AI-assisted development, guided by my own product ideas, technical direction, interface decisions, and audio engineering vision.

Cinencci is distributed free of charge so listeners can enjoy its features and experience the project.

License

Copyright (c) 2026 Arvin Escobar

Cinencci is licensed under the PolyForm Noncommercial License 1.0.0.

Permissions

You are permitted to:

- Download and use Cinencci for personal purposes.
- Share the original application with others.
- Use, modify, and redistribute the software for non-commercial purposes, subject to the license terms.

Restrictions

Commercial use is strictly prohibited.

You may not:

- Sell Cinencci or modified versions of it.
- Distribute paid versions of the application.
- Monetize the software through subscriptions, advertisements, or in-app purchases.
- Commercially exploit derivative works.

See the ""LICENSE"" (./LICENSE) file in the root of this repository for the complete legal terms.
