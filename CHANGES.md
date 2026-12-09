# pve-live, Enlightenment edition

Fork of [LongQT-sea/pve-live](https://github.com/LongQT-sea/pve-live) (Proxmox VE 9
live ISO, Debian 13 trixie, live-build) with the LXDE desktop replaced by
Enlightenment. Everything else — PVE install, persistence, networking,
GitHub Actions build — is untouched.

## Build fix (2026-12-09)

The first build failed in `0100-install-packages.hook.chroot`: dpkg hit an
interactive prompt while configuring lightdm, and chroot hooks run with no
stdin, so dpkg got EOF and returned error 1 — killing the build before any
ISO was produced (the `mv: cannot stat 'live-image-amd64.hybrid.iso'`
error was only the follow-on). Fix, applied here:

- `0100` and `0200` hooks now run apt with
  `DEBIAN_FRONTEND=noninteractive` and
  `-o Dpkg::Options::=--force-confdef -o Dpkg::Options::=--force-confold`,
  so no conffile or debconf prompt can ever stall the build. (The
  upstream hooks ran plain `apt-get install -y` and got away with it
  only because none of the LXDE packages prompt on a fresh install.)
- The LightDM autologin config is now written by the `9999` hook instead
  of being shipped via `includes.chroot`, so no lightdm config file can
  pre-exist when dpkg configures the package.

## What changed

1. **`config/hooks/normal/0100-install-packages.hook.chroot`** — the desktop
   block now installs `enlightenment` (0.27.1 in trixie), `terminology`
   (E's terminal), `pcmanfm` (Enlightenment ships no file manager),
   `adwaita-icon-theme` (GTK apps need an icon theme; the build uses
   `--no-install-recommends`, so nothing pulls one in otherwise),
   `lightdm` + `lightdm-gtk-greeter`, and `upower`. Removed: `lxde-core`,
   `lxde-icon-theme`, `lxde-settings-daemon`, `lxappearance`, `lxterminal`.
   Kept: `xserver-xorg`, `desktop-base`, `firefox-esr`, `galculator`.
2. **`config/hooks/normal/9999-final-touch.hook.chroot`** — now also
   creates `/etc/lightdm/lightdm.conf.d/50-autologin.conf`, autologin-ing
   the `user` account straight into the Enlightenment session, so the ISO
   boots to the desktop. Note: the upstream repo ships no display manager
   at all (no LightDM/LXDM/SDDM, no `xinit`), so its LXDE build boots to
   a console login; this fixes that properly rather than working around
   it. The config is written by the hook (after lightdm is installed)
   rather than shipped via `includes.chroot`, so no lightdm config file
   pre-exists when dpkg configures the package.
3. **`.github/workflows/build.yml`** — artifact renamed to
   `pve-9_live_enlightenment.iso`, release notes updated. The workflow
   itself (Debian 13 container, `lb config && lb build`, artifact upload,
   optional release) is unchanged.
4. **`README.md`** — LXDE mentions swapped to Enlightenment.

A unified diff of all of the above is in `enlightenment.patch`
(`git apply enlightenment.patch` on a clean checkout of upstream).

## How to use

1. Fork [LongQT-sea/pve-live](https://github.com/LongQT-sea/pve-live) on
   GitHub, or push this tree to a new repo.
2. Enable Actions on the repo, run the **Build ISO** workflow, and grab
   the ISO from the run's artifacts (or pass a tag to cut a release).
3. Boot it. First login shows Enlightenment's one-time setup wizard —
   pick the "Standard" profile. With a persistence partition configured,
   it won't ask again.

## Known notes

- X11 session, not Wayland: E 0.27's Wayland support is still
  experimental; `xserver-xorg` was already in the build.
- No network GUI: networking is still ifupdown2 + wpa_supplicant, as
  upstream. E's network module needs ConnMan, which isn't installed. For
  a WiFi GUI later, add `connman` + `econnman`, or re-add
  NetworkManager (which the PVE hook currently purges).
- Passwords are still `live` for both `user` and `root` (upstream
  default, set in `9999-final-touch.hook.chroot`).
