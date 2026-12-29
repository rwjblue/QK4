# QK4 0.8.1-beta.1.5-vail (hardware testing)

This unofficial fork build packages the landed [Vail adapter](https://vailadapter.com/) integration ([upstream PR #184](https://github.com/mikeg-dal/QK4/pull/184), now merged in upstream `development` as [25d8eee](https://github.com/mikeg-dal/QK4/commit/25d8eeebe54a)) before the next official QK4 beta tag. Vail is an [open-source hardware and firmware project](https://github.com/Vail-CW/vail-adapter); its onboard keyer and buzzer provide immediate local sidetone while QK4 forwards the timed elements to the K4.

Changes since `vail-v0.8.1-beta.1.4`:

- **Merged upstream on top of HaliKey Pro (#219):** `HalikeyDevice::DeviceType` is now permanently `Serial=0, Midi=1, Pro=2, Vail=3` (if upgrading from `vail-v0.8.1-beta.1.4`, re-select **Vail Adapter** in Options → CW Keyer once).
- **CW Keyer page layout:** Keeps Vail's sidetone-source and buzzer/computer controls while giving PTT its own container so HaliKey Pro retains voice PTT (note 31) and Vail stays outside the PTT path.
- **Restored threading invariants:** Updated `src/controllers/cwcontroller.h` to document the `TcpClient::setKzFrameFilter` per-source epoch contract explicitly.

In **CW Keyer**, **Vail buzzer** remains the default sidetone source. **Computer audio** enables QK4's sidetone volume control, with MIDI and audio-device latency. Selecting computer audio does not mute the adapter: disconnect Vail in QK4 and use its manual buzzer-mute gesture before reconnecting. No adapter firmware update is required.

**Mute the K4's CW monitor while keying** is available for both Vail and HaliKey. Enable it if the radio's delayed sidetone returns through receive audio. It leaves the local buzzer and computer volume independent, then restores the radio's observed monitor level after buffered sending finishes.

Downloads:

- **macOS:** Apple Silicon, macOS 15 or newer. Install **QK4 Vail.app** at `/Applications/QK4 Vail.app` alongside the official `/Applications/QK4.app`. Its bundle identifier remains `com.rwjblue.qk4.vail`. The fork is ad-hoc signed without Apple notarization. Both apps share QK4 settings; close one before opening the other.
- **Windows:** Windows 11 x64 portable ZIP. Extract the complete `QK4-windows` folder and run `QK4.exe`. Dependencies and the Microsoft runtime are included. The app is unsigned.
- **Linux:** x86_64 Flatpak using the KDE 6.10 runtime. Its application ID remains shared with upstream QK4.
- **SHA256SUMS.txt** covers all three packages.

Publication is gated on the full Linux test suite normally and under ASAN/UBSAN, RealtimeSanitizer, focused native CW/Vail/PTT tests, Windows shader precompilation, and package verification on all three platforms. Previous release tags and assets (`fork-v*`) remain fixed.
