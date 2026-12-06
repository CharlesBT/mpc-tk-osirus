# OSIRUS single-skin checks

## Windows ARM64 build and SDK package

- Version 1.1.1, VST UID OsrS. The Release link rebuilt the plugin entry point against the existing engine libraries for AArch64 GNU/Linux.
- Package TK-OSIRUS-1.1.1-mpc-sdk-arm64.zip, SHA-256 adad53206b9527ea7b609d54274a43a17e87830ecfd16e56ae7eff70e4add429.
- Module VST/osirus-arm64.so, SHA-256 abd2c6f375cda8105020d9eeab8bb893d3ec7c053e24fe8975dda51e334191f1.
- ARM64 package validation passed with 0 errors, 0 warnings. ZIP integrity, binary identity, ELF architecture and exported VST entry point passed.

## UI-01

Pass. Galaxpel. 13 tabs and 330 PNG files. The tab structure, resources and Q-Link maps match the Galaxpel package. Every referenced PNG was present.

## MPC One Gen 2

Ticket 159. Replacement passed installed binary SHA-256, active skin inventory and preservation of 79 user files. 332 skin files matched the SDK archive. Firmware 3.10.1.12. Previous installation backed up at /storage/.osirus-tk.XXXGpYhp/previous.

- AUD-01 Blocked. Non-silent output was not verified.
- REL-01 Blocked. Installed and checked SHA-256 on disk. MPC service restarted. Evidence: D:\SOURCES\2_PROJECTS\mpc\.tmp\runs\tk-arm64\2026-12-06-single-skin-01\logs\osirus-install.log Application loading and project playback require confirmation.
- UI-02 Blocked. The plug-in editor was not exercised in the MPC application.
- PAR-02 Blocked. Physical Q-Links were unavailable to this installation session.
- STA-04 Blocked. Project recall and automation in the MPC application require confirmation.

Project replay, ticket 165. REPLAY restore 1, state 11987 bytes, 84 MIDI events, 7.769 seconds, peak -7.004 dBFS, rms -21.756 dBFS
