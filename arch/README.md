# Open Parsec on Arch Linux

A package that compiles the 0.2.0 host from the source in the release archive, with the changes Arch and KDE Plasma need. The binaries bundled in the archive are not used.

## Install

You need a working Vulkan driver and hardware encoder for your GPU (see the optional dependencies).

```sh
git clone https://github.com/Imdabossou/Open-Parsec-for-Linux
cd Open-Parsec-for-Linux/arch
makepkg -si
open-parsec-setup
```

Run `open-parsec-setup` from a terminal in your desktop session, as your normal user. It signs you in to Parsec, starts the host service and adds the panel to your login. The host service runs as root, because capturing the screen this way requires it.

If you used the archive's own `install.sh` before, remove that install first.

## What works where

| Desktop | Streaming | Display modes in the panel | Clipboard |
| --- | --- | --- | --- |
| KDE Plasma (Wayland) | yes | yes, needs `libkscreen` | through Plasma's clipboard |
| GNOME | yes | yes | switch in Settings |
| Others | needs a session that reaches `graphical-session.target` | no | no |

This table is what the code supports, not a list of tested machines. Plasma keeps every mode change, so if the panel dies during the 15 second confirmation, set the mode back in System Settings.

## What the patch changes

- Screens are detected and can be chosen, instead of assuming `DP-1` and `HDMI-A-1`.
- Display modes work on Plasma through `kscreen-doctor`.
- The panel shows Plasma's clipboard as ready.
- Sign-in finds Konsole and other terminals, not only Debian's and GNOME's.
- The GNOME clipboard service that the panel switches on is included.

The PKGBUILD also moves the files from `/opt` and `/usr/local` to `/usr/lib/open-parsec`.

## Remove

```sh
open-parsec-setup --undo
sudo pacman -Rns open-parsec
```

Your sign-in and settings stay in `/etc/openparsec` and `~/.config/openparsec` until you delete them.

## Changing the patch

Extract the archive, commit it to a scratch Git repository, apply `arch.patch`, edit, then write `git diff` back to `arch.patch` and run `updpkgsums`.
