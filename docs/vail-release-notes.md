# QK4 0.8.1-beta.1.4-vail (hardware testing)

This unofficial fork adds [Vail adapter](https://vailadapter.com/) support to QK4. Vail is an [open-source hardware and firmware project](https://github.com/Vail-CW/vail-adapter); its onboard keyer and buzzer provide immediate local sidetone while QK4 forwards the timed elements to the K4.

This release refreshes the Vail track (`rwjblue/vail-upstream`) onto upstream `development` at [3eee5dc](https://github.com/mikeg-dal/QK4/commit/3eee5dc241683a458a15724901d3298caacb290b), incorporating 13 upstream commits since `fork-v0.8.1-beta.1.3`. See the [upstream changes](https://github.com/mikeg-dal/QK4/compare/96cfd741f38d5accfe29f09c3ff640cf86b31025...3eee5dc241683a458a15724901d3298caacb290b).

Changes since `fork-v0.8.1-beta.1.3`:

- [Upstream #213](https://github.com/mikeg-dal/QK4/pull/213) extends optional voice-mode PTT to HaliKey Serial in addition to HaliKey MIDI; Vail stays outside the PTT path.
- [Upstream #188](https://github.com/mikeg-dal/QK4/pull/188) and [#215](https://github.com/mikeg-dal/QK4/pull/215) add right-click repeat on message memories M1–M4 with loopback UI regression coverage.
- Waterfall SPEED moves to a five-level ladder using frame duplication for fast steps, with its geometry test fix and Windows vcpkg bootstrap retries.
- Vail keying, sidetone-source selection, and shared K4 CW monitor muting carry forward unchanged.

In **CW Keyer**, **Vail buzzer** remains the default sidetone source. **Computer audio** enables QK4's sidetone volume control, with MIDI and audio-device latency. Selecting computer audio does not mute the adapter: disconnect Vail in QK4 and use its manual buzzer-mute gesture before reconnecting. No adapter firmware update is required.

**Mute the K4's CW monitor while keying** is available for both Vail and HaliKey. Enable it if the radio's delayed sidetone returns through receive audio. It leaves the local buzzer and computer volume independent, then restores the radio's observed monitor level after buffered sending finishes.

Downloads:

- **macOS:** Apple Silicon, macOS 15 or newer. Install **QK4 Vail.app** at `/Applications/QK4 Vail.app` alongside the official `/Applications/QK4.app`. Its bundle identifier remains `com.rwjblue.qk4.vail`. The fork is ad-hoc signed without Apple notarization. Both apps share QK4 settings; close one before opening the other.
- **Windows:** Windows 11 x64 portable ZIP. Extract the complete `QK4-windows` folder and run `QK4.exe`. Dependencies and the Microsoft runtime are included. The app is unsigned.
- **Linux:** x86_64 Flatpak using the KDE 6.10 runtime. Its application ID remains shared with upstream QK4.
- **SHA256SUMS.txt** covers all three packages.

Publication is gated on the full Linux test suite normally and under ASAN/UBSAN, RealtimeSanitizer, focused native CW/Vail/PTT tests, Windows shader precompilation, and package verification on all three platforms. Previous release tags and assets (`fork-v*`) remain fixed.
