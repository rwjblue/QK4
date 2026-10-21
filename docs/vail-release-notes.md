# QK4 0.8.1-beta.1.3-vail (hardware testing)

This unofficial fork adds [Vail adapter](https://vailadapter.com/) support to QK4. Vail is an [open-source hardware and firmware project](https://github.com/Vail-CW/vail-adapter); its onboard keyer and buzzer provide immediate local sidetone while QK4 forwards the timed elements to the K4.

This release refreshes the fork onto upstream development at [96cfd74](https://github.com/mikeg-dal/QK4/commit/96cfd741f38d5accfe29f09c3ff640cf86b31025), incorporating four upstream commits since fork 0.8.1-beta.1.2. See the [upstream changes](https://github.com/mikeg-dal/QK4/compare/2ad70d69338ed44358567d71cdd82fd5de290f49...96cfd741f38d5accfe29f09c3ff640cf86b31025).

Changes since fork 0.8.1-beta.1.2:

- [Upstream #206](https://github.com/mikeg-dal/QK4/pull/206) fixes the blank Windows waterfall. The previous fork release contained the affected shader even though its build passed. The DirectX shader loop now has a constant integer bound.
- [Upstream #211](https://github.com/mikeg-dal/QK4/pull/211) makes Windows packaging reject shaders that contain HLSL source instead of compiled DXBC. The gate checks all eight application shader packs before packaging, including those used by the mini-pan. Upstream proved that the broken shader fails this gate while the corrected shader passes.
- The graphic equalizer uses narrower columns and labels its frequency keys in kHz.
- [Upstream #212](https://github.com/mikeg-dal/QK4/pull/212) adds optional HaliKey MIDI PTT in USB, LSB, AM and FM. It defaults to off and applies only to HaliKey MIDI. The serial device is now labelled HaliKey Serial. The Vail page retains its sidetone-source selector and shared K4 monitor mute; regression checks verify that the PTT option stays hidden for Vail and its PTT note cannot enter Vail keying.
- Native macOS and Windows packaging now runs 21 focused suites, adding PTT policy, transmit ownership and the real-time thread wake-up tests. Full Linux and sanitizer coverage remains required.

In **CW Keyer**, **Vail buzzer** remains the default sidetone source. **Computer audio** enables QK4's sidetone volume control, with MIDI and audio-device latency. Selecting computer audio does not mute the adapter: disconnect Vail in QK4 and use its manual buzzer-mute gesture before reconnecting. No adapter firmware update is required.

**Mute the K4's CW monitor while keying** is available for both Vail and HaliKey. Enable it if the radio's delayed sidetone returns through receive audio. It leaves the local buzzer and computer volume independent, then restores the radio's observed monitor level after buffered sending finishes. An abrupt network or power loss can prevent restoration; check the radio's monitor level after reconnecting if it remains silent.

**Remote Keying → Key-Down Delay** keeps the K4's saved delay; it does not delay Vail's buzzer. **Escape** aborts sending; release the paddles before resuming. The [setup guide](https://github.com/rwjblue/QK4/blob/fork-v0.8.1-beta.1.3/docs/vail-fork.md) covers these controls and the manual buzzer-mute procedure.

Downloads:

- **macOS:** Apple Silicon, macOS 15 or newer. Install **QK4 Vail.app** at `/Applications/QK4 Vail.app` alongside the official `/Applications/QK4.app`. Its bundle identifier remains `com.rwjblue.qk4.vail`. The fork is ad-hoc signed without Apple notarization. Both apps share QK4 settings; close one before opening the other.
- **Windows:** Windows 11 x64 portable ZIP. Extract the complete `QK4-windows` folder and run `QK4.exe`. Dependencies and the Microsoft runtime are included. The app is unsigned.
- **Linux:** x86_64 Flatpak using the KDE 6.10 runtime. Its application ID remains shared with upstream QK4.
- **SHA256SUMS.txt** covers all three packages.

Publication is gated on the full Linux test suite normally and under ASAN/UBSAN, RealtimeSanitizer, focused native CW/Vail/PTT tests, Windows shader precompilation, and package verification on all three platforms. Earlier builds were physically tested with a Vail adapter and K4 through 28 WPM, including key-up/disconnect and both buzzer and computer sidetone paths. This release has automated validation only; fresh on-radio regression checks, the new HaliKey MIDI voice-PTT operation, and physical Vail operation on Windows remain unverified. Previous release tags and assets remain fixed.
