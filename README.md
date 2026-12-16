# Raíz

🇺🇸 **English** | [🇪🇸 Español](README.es.md)

A root-access file explorer for LG webOS, in the spirit of ZArchiver on Android: browse, open and edit, copy, move, delete, change permissions, compress/extract and search — all from the remote, with a Magic Remote/mouse, or with a keyboard.

By [Klyntara Studio](https://github.com/Klyntara-Studio).

> ⚠️ **Status: experimental, single developer.** This app modifies system files with root permissions on an unofficially rooted TV. Use it at your own risk: a permission change or a delete in the wrong folder can leave your TV unable to boot. There is no official support, not from LG, not from webOS, and not from this repository.
>
> This repository publishes **documentation, images, and the already-packaged app** (`.ipk`, with the JS code obfuscated). The source code is not public.

## ⚠️ Only tested on this device

| | |
|---|---|
| **Model** | LG 60UP7750PSB |
| **webOS** | 6.0 (firmware 03.53.46) |
| **Root method** | [SlopBro](https://github.com/webosbrew/) exploit |
| **Homebrew Channel** | installed and working |

Not tested on other models, firmware versions, or root methods (RootMyTV, other exploits). Folder layout, mount points, and protected paths can vary between webOS versions. If you try it on another device, please open an issue with how it went — it helps gauge how portable this is.

## Screenshots

| | |
|---|---|
| ![File explorer](docs/screenshots/explorer.png) | ![Action menu](docs/screenshots/context-menu.png) |
| ![Text editor](docs/screenshots/editor.png) | ![Permissions and ownership](docs/screenshots/permissions.png) |
| ![Installing an .ipk](docs/screenshots/installipk.png) | ![Image viewer](docs/screenshots/view.png) |

## What it does

- **Files:** browse, copy, move, delete, and rename, with multi-select, live progress, cancel, and conflict handling (replace / keep both / skip).
- **Editing:** text editor with safe saving (preserves permissions, CRLF/LF line endings, and Latin-1/UTF-8 encoding), image viewer, audio/video player, and a hex viewer for binaries.
- **Extra:** permissions and ownership (with recursive apply), compress/extract (zip, tar, tar.gz/bz2/xz), wildcard search (`*`/`?`), and properties with computed folder size.
- **Read-only mounts:** if the root filesystem is mounted read-only, the app offers to remount it read-write on the spot.
- **Install packages:** pick an `.ipk`/`.deb` right from the explorer and choose between three install modes:
  - **Verified** — goes through webOS's real developer-mode installer (the same one `ares-install` and Homebrew Channel use for unsigned apps). Registers the app in the launcher correctly, no extra steps.
  - **Forced** — installed directly by the daemon (which already runs as root) via `opkg`/`ipkg`. On TVs with a read-only `/` (common on roots like SlopBro), it automatically installs into `/media/developer/apps` instead (the same path Homebrew Channel uses, with real free space) and restarts `sam.service` so the launcher picks up the app without a full TV reboot.
  - **Custom** — if neither "Verified" nor "Forced" works on your particular TV (every firmware/root combo can behave differently), write the exact command that runs as root yourself, with `$ipk` (the package path) and `$id` (its name, read from the `.ipk` itself) as variables — it's remembered for next time on that TV.
- **Controls:** built around the remote (color buttons + D-pad + OK), but works just as well with a Magic Remote/mouse or a USB/Bluetooth keyboard.
- **Language:** Spanish and English. Defaults to the TV's system language (`navigator.language`); can be changed under Blue → *Settings* → *Language*, with an "Automatic" option.
- **Settings:** a new entry in the Blue menu, next to *About*. From there you can change the language and force the app to always retry provisioning through Homebrew Channel on launch (see below).

## Persistent startup

Early builds had a bug: the daemon (`tvfilesd`) didn't survive a TV restart. The boot hook that auto-provisioning wrote to `/var/lib/webosbrew/init.d/50-tvfiles` was a direct symlink to `start.sh`, but Homebrew Channel runs those scripts **with no arguments**, and `start.sh` needs the `start` argument to do anything — so on every reboot the app had to fall back on Homebrew Channel (slow) to bring the daemon up from scratch. This is now fixed: a small wrapper script is written instead (`#!/bin/sh` + `"$DIR/start.sh" start`), so the daemon **starts on its own with the TV**, without touching Homebrew Channel again.

With that fix, the normal flow is:

1. **First run** (or after clearing the app's data): no local token yet, so the app uses Homebrew Channel to copy itself to `/home/root/tvfiles`, register the init.d hook, and start the daemon — takes a few seconds.
2. **Later TV restarts:** the init.d hook brings the daemon up on its own; the app pings the service and, if it answers, never touches Homebrew Channel again. Fast startup.
3. **After updating the app** (new `.ipk` version): the app detects its version changed since last time and forces one re-provisioning pass, to copy the new daemon and re-register the init.d hook — then goes back to step 2's behavior.
4. **If anything fails** (for example, a firmware update resets root): the app detects the service isn't responding and falls back to automatic provisioning through Homebrew Channel, as always.

If you want the app to **always** re-provision through Homebrew Channel on launch (for example, to diagnose something), there's a toggle under Blue → *Settings* → *Persistent root* → *Force re-provisioning…* (off by default).

## Requirements

- A **rooted** LG webOS TV (any exploit that gives you a root shell; the background service only needs `/bin/sh`, Node.js, and optionally `tar`/`zip`/`unzip` for compression).
- [Homebrew Channel](https://www.webosbrew.org/) installed, so you can install unsigned apps (`.ipk`).
- Node.js on the TV (most root exploits already bundle or install it).

## Installing

### Option A — add this repository in Homebrew Channel (recommended)

1. Open **Homebrew Channel** on the TV → **Settings** → **Add Repository**.
2. Paste this URL:

   ```text
   https://raw.githubusercontent.com/Klyntara-Studio/raiz/main/repository.json
   ```

3. **Raíz** will show up in Homebrew Channel's app list. Install it from there; future updates will arrive the same way.

### Option B — download the `.ipk` manually

1. Go to this repository's **Releases** tab and download the latest `.ipk`.
2. Install it with Homebrew Channel (drag the file onto its installer, or copy it to the TV and install it from there) or with `ares-install` if you have the webOS SDK.

In either case, on first launch the app detects the background service isn't running yet and asks Homebrew Channel (via `org.webosbrew.hbchannel.service`, which already runs as root on a rooted TV) to copy itself to `/home/root/tvfiles`, register its startup hook, and start it — this takes a few seconds and needs nothing from you. See **Persistent startup** above for what happens on later reboots.

> **Upgrading from an older build?** Versions before 1.1.0 used a different app id (`com.india.tvfiles` instead of `com.klyntarastudio.raiz`). webOS treats that as a different app, so it won't auto-replace an old install — uninstall the old one from the launcher first.

Install it yourself once and confirm (Blue → *About*) that the service comes up on its own, before recommending it to anyone else. If something doesn't start, check `/tmp/tvfilesd.log` over SSH and open an issue.

## Controls

| Remote | Action |
|---|---|
| ▲▼◀▶ | Move (◀ from the list = sidebar, ▲ on the first item = top bar) |
| OK | Open (if items are selected: toggle selection) |
| Hold OK / Green | Action menu for the item or the selection |
| Red | Select the item and move down |
| Yellow | Paste / new folder / new file / search / select all |
| Blue | Sort, hidden files, go to path, remount, diagnostics, settings, exit |
| INFO | Properties |
| CH ± | Page up/down |
| Back | Clear selection → exit search → parent folder |

Magic Remote and mouse: click to open, click the circle to select, right-click or long-press for the menu. USB/Bluetooth keyboard: Ctrl+A/C/X/V, Delete, F2 rename, F5 refresh, F7 new folder, Ctrl+F search, Ctrl+H hidden files, Ctrl+L go to path, Space selects. Editor: Green save, Yellow search, Blue options, Back closes (asks if there are unsaved changes).

## Security

- The background service listens **only on 127.0.0.1:8777** and requires a token on every call. Any process running on the TV itself that knows that token has root access through it — the same trust level you already give any app installed on a rooted TV.
- `/` and mount points can never be deleted, moved, or renamed. Critical system folders (`/usr`, `/etc`, `/var`, `/home/root`…) ask for extra confirmation before you touch them.
- Recursive delete doesn't cross mount points (like `rm --one-file-system`).
- The JavaScript code packaged in the `.ipk` is distributed **obfuscated**. This makes casual reading of the code harder; it is not a cryptographic security measure.
- "Install (forced)" runs `opkg install`/`ipkg install` directly as root, **without** going through webOS's app verifier (`com.webos.appInstallService`) or Homebrew Channel's. That's deliberate — it's what lets you install packages those verifiers would reject — but it means there's no signature check involved: only install `.ipk`/`.deb` files you trust. "Install (verified)" does go through webOS's official developer-mode installer (same as `ares-install`/Homebrew Channel), so it can reject a package that mode doesn't accept. "Custom install" goes one step further: it runs, as root, exactly the command you write (and remembers it) — the app shows you the final command (with `$ipk`/`$id` already substituted) before running it, but it's on you to make sure that command is safe.

## Diagnostics

Inside the app, Blue → *About* shows the service version, uid (should be `0`), and which tools (`tar`, `unzip`, `zip`, `gzip`…) are available on the TV. For more detail, over SSH:

```bash
ssh -p 2222 -i ~/.ssh/webos_tv root@127.0.0.1 '/home/root/tvfiles/start.sh status; tail -n 50 /tmp/tvfilesd.log'
```

(adjust the port, key, and SSH host to your own TV).

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

Not yet defined. Until one is added, all rights are reserved by default — if you plan to distribute or modify this project, check with [Klyntara Studio](https://github.com/Klyntara-Studio) first.

## Credits

Made by [Klyntara Studio](https://github.com/Klyntara-Studio), with help from Claude (Anthropic) during development.
