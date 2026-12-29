# QK4 0.8.1-beta.1.3-rwjblue (hardware testing)

This curated prerelease layers Robert's open QK4 PR branches on top of upstream `development` at [25d8eee](https://github.com/mikeg-dal/QK4/commit/25d8eeebe54a) (which now includes both merged HaliKey Pro [#219](https://github.com/mikeg-dal/QK4/pull/219) and Vail Adapter [#184](https://github.com/mikeg-dal/QK4/pull/184)):

- **K4 Quick Memories during STORE/RCL** (`rwjblue/memory-restore-quick-memories`, [upstream PR #220](https://github.com/mikeg-dal/QK4/pull/220)): restores per-band Quick Memories (`STORE`/`RCL` -> `M1`–`M4`) while QK4's 200-channel memory overlay is open, and suppresses `M1`–`M4` right-click repeat while armed.
- **HaliKey Pro follow-ups** (`rwjblue/halikey-pro-followups`, [upstream PR #221](https://github.com/mikeg-dal/QK4/pull/221)): prevents 5–7 WPM Speed-knob pushback below the K4's 8 WPM floor, debounces CW pitch serial writes alongside WPM, and clarifies hardware-keyer vs Software Keyer mode usage.
- **Latest upstream `development` (`25d8eeeb`):** Now includes **HaliKey Pro support** ([#219](https://github.com/mikeg-dal/QK4/pull/219), building on [#218](https://github.com/mikeg-dal/QK4/pull/218) by @aa5sh), **Vail Adapter support** ([#184](https://github.com/mikeg-dal/QK4/pull/184)), message-memory right-click repeat ([#188](https://github.com/mikeg-dal/QK4/pull/188), [#215](https://github.com/mikeg-dal/QK4/pull/215)), the five-level waterfall SPEED ladder with frame duplication, HaliKey Serial and MIDI voice PTT ([#212](https://github.com/mikeg-dal/QK4/pull/212), [#213](https://github.com/mikeg-dal/QK4/pull/213)), and Windows DXBC shader/vcpkg hardening.

Downloads:

- **macOS:** Apple Silicon, macOS 15 or newer. Install **QK4 rwjblue.app** at `/Applications/QK4 rwjblue.app` alongside `/Applications/QK4.app`. Its bundle identifier is `com.rwjblue.qk4.rwjblue`. The build is ad-hoc signed without Apple notarization. All QK4 builds share settings; close one before opening another.
- **Windows:** Windows 11 x64 portable ZIP. Extract the complete `QK4-windows` folder and run `QK4.exe`. Dependencies and the Microsoft runtime are included. The app is unsigned.
- **Linux:** x86_64 Flatpak using the KDE 6.10 runtime. Its application ID remains shared with upstream QK4.
- **SHA256SUMS.txt** covers all three packages.

Publication is gated on the full Linux test suite (normal and ASAN/UBSAN), RealtimeSanitizer, focused native CW/Vail/HaliKey Pro/PTT suites, Windows DXBC shader precompilation, and package verification on all three platforms.
