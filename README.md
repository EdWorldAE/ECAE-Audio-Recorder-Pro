# ECAE-Audio-Recorder-Pro
A free, ad-free Android audio recording and engineering laboratory featuring live vocal pitch detection, vibrato analysis, noise reduction, spectral editing, multitrack mixing, advanced DSP, audio restoration and scientific signal analysis.

ECAE Audio Recorder Pro

Advanced Audio Recording & Engineering Laboratory

Capture. Analyze. Restore. Transform.

<p align="center">
  <img src="https://img.shields.io/badge/version-0.2.2-blue" alt="Version">
  <img src="https://img.shields.io/badge/platform-Android-green" alt="Platform">
  <img src="https://img.shields.io/badge/Android-10%2B-green" alt="Android">
  <img src="https://img.shields.io/badge/license-Freeware-blue" alt="License">
  <img src="https://img.shields.io/badge/price-100%25%20Free-brightgreen" alt="Price">
  <img src="https://img.shields.io/badge/advertisements-None-brightgreen" alt="Advertisements">
  <img src="https://img.shields.io/badge/DSP-Audio%20Engineering-blueviolet" alt="DSP">
  <img src="https://img.shields.io/badge/operation-Offline-orange" alt="Offline">
  <img src="https://img.shields.io/badge/audio-Lossless-red" alt="Lossless Audio">
  <img src="https://img.shields.io/badge/edition-Live%20Voice-blueviolet" alt="Live Voice">
</p>Developer: Edmundo Alemany (EdWorldAE)
Development Studio: ECAE Game Studios

Overview

ECAE Audio Recorder Pro is a completely free native Android application designed to combine advanced audio recording, digital signal processing, audio restoration, vocal analysis, spectral editing, multitrack arrangement and scientific audio engineering within a unified mobile laboratory.

Designed for musicians, vocalists, sound engineers, content creators, researchers, students and audio enthusiasts, the application provides tools for capturing, examining, processing and transforming audio directly on Android devices.

Unlike conventional mobile voice recorders, ECAE Audio Recorder Pro integrates mathematical signal analysis, configurable audio processing, nondestructive editing and scientific measurement instruments.

The application operates locally without requiring cloud processing or a proprietary online backend.

100% Free. No ads.

What's New in v0.2.2

Live Voice and Appearance Update

- Real-time microphone pitch detection.
- Musical note identification.
- Frequency measurements in Hertz.
- Tuning deviation in cents.
- Estimated vocal vibrato rate.
- Estimated vibrato depth.
- Live microphone noise reduction.
- Three noise reduction presets.
- Adjustable noise reduction strength during recording.
- Automatic preservation of matching pre-effect dry recordings.
- Consistent ECAE-themed dialogs and selectors.
- Matching notification accents.
- Retained Android 15 startup compatibility safeguards.

Core Features

Advanced Audio Recording

- Native Android microphone recording.
- Consent-based internal playback recording.
- Combined microphone and internal audio recording.
- Mixed audio capture.
- Separate-source recording modes.
- Background recording controls.
- Real-time waveform visualization.
- Audio level meters.
- Configurable recording parameters.
- PCM16 acquisition.
- Optional Float32 acquisition requests with fallback.
- Recording timestamp diagnostics.
- WAV interruption recovery.
- Recording checkpoint management.
- Configurable recording destinations.

Recording capabilities depend on Android permissions, device hardware and supported audio routes.

Internal audio capture is restricted to eligible applications and playback sources that permit Android playback capture.

Live Vocal Pitch Analysis

Analyze monophonic microphone signals during recording.

- Musical note detection.
- Fundamental frequency estimation.
- Tuning deviation in cents.
- Estimated vibrato frequency.
- Estimated vibrato depth.
- Confidence-aware signal tracking.
- Background analysis processing.
- Automatic tracking reset when recording is paused.
- Suppression of unsuitable or silent measurements.

The pitch analysis system does not start a separate microphone recording session.

Vocal pitch and vibrato measurements are estimates of the captured audio signal, not medical assessments of vocal fold activity.

Live Noise Reduction

Version 0.2.2 introduces configurable real-time microphone noise reduction using a causal four-band expander.

Preset| Initial Strength
Gentle| 30%
Voice| 55%
Strong| 82%

Features include:

- Adjustable processing strength.
- Strength changes during an active recording.
- Exact bypass at 0% strength.
- Reduction of relatively quiet, steady background noise.
- Preservation of matching dry recordings.
- Separate processing of microphone audio.
- Local processing without cloud services.

When live noise reduction is armed, both the processed recording and a matching pre-effect dry recording are retained.

In combined mix mode, the dry recording represents the full mix before the live noise reduction effect. In separate-source mode, the additional dry file contains the microphone track.

Internal playback audio is not passed through the live noise reduction filter.

The dry recording remains subject to source gain and Android audio route processing. It is not necessarily an unprocessed hardware ADC signal.

Digital Signal Processing

ECAE Audio Recorder Pro includes an extensive collection of local audio processing tools.

- Streaming PCM conversion.
- Polyphase FIR resampling.
- High-pass filtering.
- Notch filtering.
- Audio gain adjustment.
- Automatic gain control.
- Dynamic compression.
- Sample-peak limiting.
- Noise-shaped quantization.
- Oversampled nonlinear processing.
- Offline loudness normalization.
- Estimated reconstructed peak analysis.
- Configurable processing and export workflows.
- Original recording preservation.

Higher export bit depths and sample rates do not create information that was absent from the original recording.

Spectral Studio

Explore and modify the frequency-domain representation of audio recordings.

- Offline spectrogram visualization.
- Time-frequency selection.
- Selected frequency attenuation.
- Selected frequency amplification.
- Learned-profile noise reduction.
- Spectral restoration workflows.
- Residual signal analysis.
- Weighted overlap-add reconstruction.
- Cancellable spectral processing.
- Preservation of original source recordings.

Spectral processing can help reduce unwanted frequency components but cannot guarantee restoration of missing or irreversibly damaged audio information.

Nondestructive Audio Editor

Edit supported PCM recordings without overwriting the original source.

- Trim audio.
- Delete selected regions.
- Splice and paste audio.
- Insert silence.
- Adjust gain.
- Reverse selected audio.
- Apply fades.
- Create crossfades.
- Mix two compatible PCM sources.
- Render selected channels.
- Export edited recordings.

The editor uses a nondestructive PCM timeline rather than a full professional digital audio workstation.

Multitrack Studio

Arrange and combine multiple audio sources in a local multitrack workspace.

- Track positioning.
- Source trimming.
- Track offsets.
- Gain adjustment.
- Stereo panning.
- Mute and solo controls.
- Session autosaving.
- Stereo mix rendering.
- Sample-rate conversion.
- Optional offline time and pitch processing.
- Source recording preservation.

Multitrack automation and a full per-clip effect graph are not included in this preview.

Time and Pitch Transformation

- Independent tempo adjustment.
- Independent pitch shifting.
- Pitch-preserving tempo changes.
- Combined speed and pitch processing.
- Offline rendered transformations.
- Stereo-aware processing.
- Source preservation.

Host-side tests include independent pitch shifts of up to one octave in either direction.

Audio Analysis Laboratory

Investigate the mathematical and physical properties of recorded audio signals.

- Frequency-domain analysis.
- Fast Fourier Transform analysis.
- Dominant frequency detection.
- Total harmonic distortion estimation.
- Signal-to-noise ratio estimation.
- Stereo correlation.
- DC offset measurement.
- Clipping analysis.
- Sample-peak measurement.
- Estimated reconstructed peak measurement.
- Integrated loudness measurement where supported.
- Test-signal generation.

Measurements are calculated from actual audio samples rather than simulated display values.

The analysis tools are not certified compliance instruments.

Scientific Laboratory Instruments

Explore audio at the sample and filter-design level.

- Sample-level waveform microscope.
- Exact PCM sample inspection.
- IEEE floating-point sample inspection.
- Sample timestamps.
- Stereo channel inspection.
- FIR filter design.
- Kaiser-window filter design.
- Blackman–Harris filter design.
- Filter frequency response analysis.
- Passband ripple measurements.
- Stopband attenuation measurements.
- Group delay analysis.
- Numerical audio forensics.

Engineering Workspace

- A/B signal comparison.
- Residual difference analysis.
- Offline loudness normalization.
- Batch processing recipes.
- Estimated peak-cap normalization.
- Numerical signal inspection.
- Processing and export configurations.
- Original source preservation.

Audio Formats

The application includes native or locally implemented support for multiple audio formats.

Format| Support
WAV| PCM and floating-point workflows
RF64| Large-file audio workflows
AIFF| Supported PCM export
FLAC| Lossless audio export
Platform compressed formats| Dependent on available Android codecs

PCM processing supports 8-bit, 16-bit, 24-bit and 32-bit integer representations, alongside supported IEEE floating-point workflows.

MP3, ALAC and Ogg Vorbis encoders are not bundled.

Platform-dependent compressed audio export is subject to the encoders available on the device.

Recording Library and File Management

- Private local recording library.
- Recording playback.
- Audio file import.
- Audio file export.
- Android Storage Access Framework integration.
- One-time save destinations.
- Remembered default folders.
- App-only recording preservation.
- Recording retention when an external save operation fails or is cancelled.
- Matching dry and processed recording management.
- Recovery of supported interrupted recordings.

Users can retain original recordings independently of edited or processed exports.

Interface Modes

ECAE Audio Recorder Pro provides three interface modes:

- Simple
- Professional
- Scientific

These modes provide different levels of access to recording, processing and analytical controls.

Appearance and Personalization

The application includes six ECAE visual palettes.

Version 0.2.2 expands theme consistency across application-owned dialogs, selectors, input controls, dropdowns, banners and notification accents.

Android-controlled permission prompts, system file pickers and sharing interfaces retain their native appearance.

Supported Languages

- English
- Spanish
- Simplified Chinese
- Hindi

Primary navigation and supported interface controls are localized. Some technical labels, codec messages and system notifications may remain in English.

Privacy and Offline Operation

ECAE Audio Recorder Pro is designed around local audio recording and processing.

- No Android internet permission declared.
- No cloud audio processing required.
- No advertisements.
- No mandatory online account.
- Local recording storage.
- Local signal analysis.
- Local digital signal processing.
- User-controlled audio exports.
- Android microphone and playback capture permissions respected.
- No automatic microphone listening outside the recording workflow.

The application does not bypass Android playback capture restrictions, protected content restrictions or recording consent requirements.

Users are responsible for obtaining any necessary permission or consent before recording audio.

Technical Specifications

Specification| Details
Application| ECAE Audio Recorder Pro
Version| 0.2.2
Version code| 5
Edition| Live Voice and Appearance Preview
Platform| Android
Minimum Android version| Android 10
Minimum API level| 29
Target SDK| 35
Compile SDK| 35
Android Build Tools| 35.0.0
Programming language| Java 17
Gradle| 8.9
Application ID| com.ecae.audiorecorderpro
Distribution| APK
Runtime libraries| No bundled third-party runtime libraries
License| Proprietary Freeware
Price| Free
Advertisements| None

Installation

1. Open the Releases section of this GitHub repository.
2. Download ECAE-Audio-Recorder-Pro-0.2.2-Voice-Preview.apk.
3. Open the downloaded APK on your Android device.
4. Allow installation from the selected source if prompted.
5. Complete the installation.
6. Launch ECAE Audio Recorder Pro.
7. Grant the microphone permission when required.

Existing users should install the update over their previous compatible installation.

Do not uninstall or erase application data unnecessarily, as privately stored recordings may be lost.

The preview APK is locally signed. Future APKs signed with a different certificate cannot update the existing installation directly.

Back up important recordings to a location outside the application.

Getting Started With Live Voice Analysis

1. Open the Record workspace.
2. Select Mic or Internal + microphone.
3. Enable Vocal pitch and vibrato.
4. Optionally enable Live noise reduction.
5. Select Gentle, Voice or Strong.
6. Start recording.
7. Sing or produce a sustained monophonic sound.
8. Observe the detected note, frequency and tuning deviation.
9. Adjust noise reduction strength as needed.
10. Stop recording and select a save destination.

If live noise reduction was enabled before recording, both processed and matching dry WAV files are retained.

Building From Source

The complete Android Studio project is available in the source distribution.

Required tools include:

- JDK 17.
- Android SDK Platform 35.
- Android Build Tools 35.0.0.
- Gradle 8.9.
- Compatible Android Studio installation.

Build using the Gradle wrapper:

Linux and macOS:

./gradlew assembleDebug

Windows:

gradlew.bat assembleDebug

The source distribution also includes a standalone Android SDK build script:

"tools/build-sdk.sh"

Consult "docs/BUILD.md" for detailed compilation instructions.

Private APK signing keys are not included.

Development History

v0.2.2 — Live Voice and Appearance Preview

- Live vocal pitch detection.
- Estimated vibrato analysis.
- Live microphone noise reduction.
- Adjustable processing strength.
- Matching dry recording preservation.
- Expanded application theme consistency.
- Retained Android 15 startup safeguards.

v0.2.1 — Startup Compatibility Preview

- Improved startup preference validation.
- Deferred recording recovery and folder prompts.
- Safer audio route enumeration.
- Recovery interface for recoverable initialization errors.
- Manually copyable startup diagnostics.
- Preserved existing recordings and settings.

v0.2.0 — Audio Engineering Lab Preview

- Five main application areas.
- Three interface complexity modes.
- Optional Float32 acquisition.
- Timestamp diagnostics.
- Spectral Studio.
- Multitrack workspace.
- Sample microscope.
- FIR design instruments.
- Audio forensics.
- Loudness normalization.
- Batch processing recipes.

v0.1.1 — Save Destinations and About

- Configurable recording destinations.
- Remembered default folders.
- App-only recording preservation.
- Expanded About information.
- Four language options.
- Six visual themes.

v0.1.0 — Initial Development Preview

- Native microphone recording.
- Consent-based internal audio recording.
- Mixed and separate-source capture.
- Background recording controls.
- Waveform visualization.
- WAV recovery.
- Local recording library.
- PCM processing.
- FLAC export.
- Audio editing and analysis.

Validation and Quality Assurance

The v0.2.2 development documentation reports:

- All 14 host-side test scripts passed.
- Standalone Android SDK APK build passed.
- APK signature verification passed.
- ZIP alignment verification passed.
- Gradle debug assembly passed.
- Android lint completed with zero errors and 84 warnings.
- Android 15 emulator installation and cold launch passed.
- Upgrade from v0.2.1 to v0.2.2 passed.
- Emulator microphone recording workflow completed.
- Matching dry and denoised WAV files appeared in the recording library.

Host-side validation includes audio analysis, capture recovery, waveform editing, multitrack rendering, loudness measurement, time and pitch transformation, vocal pitch detection, live noise reduction, spectral processing and lossless audio encoding.

Real-device microphone accuracy, real singing analysis and audible noise reduction across different phone hardware remain to be validated.

Known Limitations

- Internal audio capture depends on Android playback capture eligibility.
- Protected audio, calls and opted-out applications are not captured.
- Audio routing behavior varies by device and manufacturer.
- Requested acquisition formats do not establish physical ADC resolution.
- Combined capture does not implement hardware drift correction.
- Continuous recording under every power-management condition is not guaranteed.
- Live noise reduction targets relatively quiet, steady background noise.
- Live noise reduction is not speech isolation.
- Vocal pitch and vibrato analysis is intended for monophonic signals.
- Full professional multitrack DAW functionality is not included.
- MP3, ALAC and Ogg Vorbis encoders are not bundled.
- Some advanced audio measurements remain offline-only.
- Comprehensive accessibility, landscape and tablet testing remains outstanding.
- Physical-device audio validation remains incomplete.

Technical Documentation

The source distribution includes extensive documentation:

- docs/USER_MANUAL.md
- docs/ARCHITECTURE.md
- docs/VOICE_022.md
- docs/VOCAL_PITCH.md
- docs/LIVE_NOISE_REDUCTION.md
- docs/DSP.md
- docs/ANALYSIS.md
- docs/SPECTRAL_STUDIO.md
- docs/MULTITRACK_020.md
- docs/ENGINEERING_WORKSPACE.md
- docs/LAB_INSTRUMENTS.md
- docs/CAPTURE_ENGINE.md
- docs/FEATURE_MATRIX.md
- docs/VALIDATION.md
- docs/JVM_TEST_RESULTS_022.txt
- docs/LIMITATIONS.md
- docs/BUILD.md
- docs/DEPENDENCIES.md

Scientific and Professional Disclaimer

ECAE Audio Recorder Pro provides experimental audio engineering and scientific signal analysis tools.

Measurements depend on source quality, device hardware, Android audio routing, mathematical assumptions and processing configurations.

The application is not a certified acoustic measurement instrument, medical diagnostic device or guaranteed substitute for calibrated professional audio equipment.

Users should independently validate measurements before relying on them for consequential scientific, professional or commercial applications.

---

ECAE Audio Recorder Pro Proprietary Freeware License Agreement

License Version: 1.0

Copyright © 2026 Edmundo Alemany (EdWorldAE) — ECAE Game Studios. All rights reserved in the original proprietary materials.

1. Definitions

“Software” refers to ECAE Audio Recorder Pro, including its executable application, original proprietary source code, digital signal processing implementations, documentation, branding, graphical assets, updates and associated materials controlled by the Copyright Holder.

“Copyright Holder” refers to Edmundo Alemany (EdWorldAE), operating under the development studio name ECAE Game Studios.

“User” refers to any individual or organization exercising permissions granted under this agreement.

2. Grant of License

Subject to this agreement, the Copyright Holder grants the User a worldwide, non-exclusive, royalty-free license to download, install and use the Software.

The Software may be used free of charge for personal, educational, academic, research, nonprofit, professional and commercial purposes.

Commercial use of the Software as an audio recording, processing, production or analysis tool is permitted.

Selling, sublicensing for payment or commercially redistributing the Software itself requires prior written authorization.

3. Freeware Distribution

Users may redistribute unmodified copies of the original executable Software without charge, provided that the complete license, copyright notices and applicable third-party notices remain intact.

Redistributed copies must not contain unauthorized modifications, advertisements, malware or unwanted software.

Redistribution must not imply endorsement by the Copyright Holder.

Charging for distribution or distributing modified versions requires prior written authorization, except where applicable law or a separate license permits otherwise.

4. Source Code Availability

Source code may be provided for transparency, inspection, educational study, security review and private development.

Users may download, inspect, compile and privately modify proprietary source code for their own lawful use.

Public source availability does not transfer ownership or constitute unrestricted open-source licensing.

Redistribution of proprietary source code, public distribution of modified applications and incorporation of proprietary portions into other distributed products require prior written authorization, except where applicable law or separate licenses permit such activities.

Platform-specific rights granted under GitHub's applicable Terms of Service remain unaffected.

5. Intellectual Property

The Software is licensed, not sold.

All rights in the original proprietary source code, implementations, documentation, branding and graphical materials remain with their respective copyright holders.

Users may not falsely claim authorship, remove required copyright notices or use ECAE Game Studios branding in a manner that falsely implies affiliation or endorsement.

All rights not expressly granted are reserved.

6. Third-Party Components

Third-party components, platform APIs, codecs, development tools, trademarks and other materials remain subject to their respective licenses and legal terms.

Nothing in this agreement restricts rights independently granted by an applicable third-party license.

This agreement applies only to materials that the Copyright Holder has the legal authority to license.

7. User Recordings and Creative Content

The Copyright Holder does not claim ownership of original recordings, musical compositions, processed audio, audio projects, analytical results or other original content created by Users through lawful use of the Software.

Users may publish, distribute, monetize and commercially exploit their own lawful recordings and creative works without paying royalties to the Copyright Holder.

These permissions remain subject to applicable third-party rights, recording consent requirements and laws.

The Software license does not grant rights to copyrighted music, performances, conversations or other protected materials recorded or processed using the Software.

8. Responsible Recording and Privacy

Users are responsible for obtaining necessary permissions and consent before recording, processing, publishing or distributing audio.

Users must comply with applicable privacy, copyright, recording consent and intellectual property laws.

The Software does not authorize unauthorized surveillance, unlawful interception or circumvention of protected audio restrictions.

Users are responsible for maintaining appropriate backups of important recordings and project files.

The Copyright Holder does not guarantee recovery of deleted, corrupted, interrupted or inaccessible recordings.

9. Scientific and Professional Use

The Software includes experimental audio processing, restoration, vocal analysis and signal measurement functionality.

The Software does not guarantee measurement accuracy, audio fidelity, hardware compatibility, recording continuity or suitability for any particular scientific or professional objective.

The Software is not a medical diagnostic device or certified acoustic measurement instrument.

Users are responsible for independently validating results and determining the suitability of the Software for their intended applications.

10. Updates and Support

Updates, corrections, enhancements and technical support may be provided at the discretion of the Copyright Holder.

Nothing in this agreement creates an obligation to provide continued development, maintenance, compatibility updates or technical assistance.

11. Disclaimer of Warranty

THE SOFTWARE IS PROVIDED “AS IS” AND “AS AVAILABLE,” WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AUDIO FIDELITY, MEASUREMENT ACCURACY, SECURITY, RELIABILITY AND NON-INFRINGEMENT.

THE COPYRIGHT HOLDER DOES NOT WARRANT THAT THE SOFTWARE WILL OPERATE WITHOUT INTERRUPTION, ERRORS, DEFECTS, RECORDING LOSS, DATA LOSS OR COMPATIBILITY ISSUES.

USERS ASSUME RESPONSIBILITY FOR DETERMINING WHETHER THE SOFTWARE IS SUITABLE FOR THEIR INTENDED PURPOSES.

12. Limitation of Liability

TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, THE COPYRIGHT HOLDER AND CONTRIBUTORS SHALL NOT BE LIABLE FOR DIRECT, INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL OR EXEMPLARY DAMAGES ARISING FROM THE USE OF, OR INABILITY TO USE, THE SOFTWARE.

THIS INCLUDES LOSS OF RECORDINGS, LOSS OF DATA, LOSS OF PROFITS, BUSINESS INTERRUPTION, DEVICE DAMAGE, INACCURATE MEASUREMENTS AND DAMAGES ARISING FROM RELIANCE ON AUDIO PROCESSING OR ANALYSIS RESULTS.

NOTHING IN THIS AGREEMENT EXCLUDES LIABILITY OR LIMITS RIGHTS THAT CANNOT LAWFULLY BE EXCLUDED OR LIMITED.

13. Termination

Permissions granted under this agreement terminate automatically upon a material violation of its terms.

Upon termination, the User must cease activities that are no longer authorized under this agreement.

Provisions concerning intellectual property, third-party rights, warranty disclaimers and limitations of liability survive termination to the extent permitted by applicable law.

14. Severability

If any provision is determined to be invalid or unenforceable, the remaining provisions remain effective to the maximum extent permitted by applicable law.

15. Acceptance and Additional Permissions

By exercising permissions granted under this agreement, the User agrees to comply with its terms.

Users who do not agree must refrain from exercising permissions granted exclusively under this agreement.

Additional permissions may be granted through prior written authorization from the applicable copyright holder.

---

Developer Information

Author: Edmundo Alemany (EdWorldAE)

Development Studio: ECAE Game Studios

Contact: edworldalemany44@gmail.com

License: ECAE Audio Recorder Pro Proprietary Freeware License Agreement v1.0

Copyright: © 2026 Edmundo Alemany (EdWorldAE)

---

Capture. Analyze. Restore. Transform.

Your sound. Your science. Your studio.

100% Free. No ads.

ECAE Game Studios
