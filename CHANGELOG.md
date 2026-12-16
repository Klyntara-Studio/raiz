# Changelog

🇺🇸 **English** | [🇪🇸 Español](CHANGELOG.es.md)

Everything new from **1.0.0** to **1.1.0**.

## 1.1.0

### New

- **Settings.** New button (gear icon) next to the address bar, also available under Blue → *Settings*. From there:
  - **Language**: Automatic (follows the TV's system language) / Spanish / English.
  - **Persistent root**: toggle to force the app to always retry provisioning through Homebrew Channel on launch (off by default — see below).
- **Spanish / English.** The whole interface is translated: menus, dialogs, confirmations, text editor, image viewer, player, hex viewer, error messages, etc. Defaults to the system language (`navigator.language`); can be set manually from Settings.
- **Persistent startup, no longer dependent on Homebrew Channel every time.** Previously, every TV restart went through full provisioning via Homebrew Channel again (slow). Now:
  1. **First run** (or after clearing the app's data): uses Homebrew Channel to copy and install itself, as before.
  2. **Later TV restarts**: the daemon starts on its own (the bug below is fixed); the app pings it first and, if it answers, never touches Homebrew Channel again. Fast startup.
  3. **After updating the app** (new `.ipk` version): the version change is detected and one re-provisioning pass is forced, to copy the new daemon — then it goes back to normal behavior.
  4. If the service doesn't respond for any other reason, it still falls back to automatic provisioning through Homebrew Channel.
  - The toggle in Settings lets you always force the Homebrew Channel path, for anyone who prefers that behavior or wants to diagnose something.

### Fixed

- **"Install (verified)" would stay stuck "in a loop" even after the install had already finished on the TV.** Root cause: progress was read by parsing `luna-send -f`'s output assuming one JSON object per line, but `luna-send -f` actually prints each event as *pretty-printed* JSON split across several lines — so the parser never detected the final `statusValue: 30` (success), and the job kept waiting until the 120s timeout. Replaced with a parser that extracts JSON objects by counting `{ }` braces, with no dependency on line breaks.
- **The daemon didn't survive a TV restart.** Auto-provisioning registered the startup hook at `/var/lib/webosbrew/init.d/50-tvfiles` as a direct symlink to `start.sh`, but Homebrew Channel runs those scripts **with no arguments**, and `start.sh` needs the `start` argument to do anything — so in practice the daemon never ended up running after a reboot. Now a small wrapper script is written instead (`#!/bin/sh` + `start.sh start`), the same way manual installs (`install.sh`) already did it.

### Unchanged (already worked fine)

- "Install (forced)" — opkg against `/media/developer/apps` + `sam.service` restart. Confirmed working in ~10s on the real TV.

### Note for anyone upgrading from 1.0.0

The app id changed from `com.india.tvfiles` to `com.klyntarastudio.raiz`. webOS treats this as a different app, so 1.1.0 won't replace an old 1.0.0 install automatically — uninstall the old one from the launcher first.

---

## 1.0.0

First working version: root-access file explorer (Raíz), browsing, copy/move/delete/rename with progress and conflict handling, text editor, image viewer, audio/video player, hex viewer, permissions and ownership (with recursion), compress/extract, wildcard search, remounting read-only partitions, `.ipk`/`.deb` installation (verified/forced/custom), auto-provisioning through Homebrew Channel, and obfuscation of the packaged JS code.
