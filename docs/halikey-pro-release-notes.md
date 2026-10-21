# QK4 0.8.1-beta.1.1-halikey-pro (hardware testing)

This unofficial prerelease adds dedicated [HaliKey Pro](https://electronics.halibut.com/product/halikey-pro/) support to QK4, built directly from [upstream PR #219](https://github.com/mikeg-dal/QK4/pull/219) on upstream `development` at [3eee5dc](https://github.com/mikeg-dal/QK4/commit/3eee5dc241683a458a15724901d3298caacb290b) (building on [upstream PR #218](https://github.com/mikeg-dal/QK4/pull/218) by @aa5sh).

Highlights:

- **Dedicated HaliKey Pro device type:** Auto-selects `HaliKey Pro-*` MIDI ports, routes MoMIDI note 30 through timed straight-key passthrough (`KZD`/`KZU`), and suppresses QK4's computer sidetone stream so only HaliKey Pro's ~2 ms hardware headset sidetone plays.
- **Voice-mode PTT:** Supports the HaliKey Pro's dedicated PTT jack and OHIS headset PTT (MIDI note 31) in USB, LSB, AM, and FM via QK4's PTT option.
- **Bidirectional USB serial console sync:** Automatically pairs `HaliKey Pro-<ID>` with its matching USB CDC serial port (`0x2E8A:0x10CD`), mirrors K4 WPM (preserving Farnsworth ratios), CW pitch (`/tone`), Iambic A/B (`/mode a|b` without overriding Straight Key or Software Keyer), and paddle swap (`/swap on|off`), and polls `/wpm` while idle so turning the physical Speed knob updates the K4 via `KS`. Unchecking serial sync (or leaving the serial port open in a terminal/flasher) falls back cleanly to MIDI-only keying and PTT.
- **K4 CW monitor mute:** Keeps QK4's **Mute the K4's CW monitor while keying** option available so delayed radio sidetone does not double over HaliKey Pro's local sidetone.

Downloads:

- **macOS:** Apple Silicon, macOS 15 or newer. Install **QK4 HaliKey Pro.app** at `/Applications/QK4 HaliKey Pro.app` alongside the official `/Applications/QK4.app`. Its bundle identifier is `com.rwjblue.qk4.halikey-pro`. The build is ad-hoc signed without Apple notarization (on first launch, use System Settings → Privacy & Security → Open Anyway). Both apps share QK4 settings; close one before opening the other.
- **Windows:** Windows 11 x64 portable ZIP. Extract the complete `QK4-windows` folder and run `QK4.exe`. Dependencies and the Microsoft runtime are included. The app is unsigned.
- **Linux:** x86_64 Flatpak using the KDE 6.10 runtime. Its application ID remains shared with upstream QK4.
- **SHA256SUMS.txt** covers all three packages.

Automated validation covers the full Linux test suite (normal and ASAN/UBSAN), RealtimeSanitizer, focused native CW/HaliKey Pro/PTT suites on macOS and Windows, Windows DXBC shader precompilation, and bundle verification on all three platforms. On-radio bench verification with a physical HaliKey Pro and K4 is in progress.
