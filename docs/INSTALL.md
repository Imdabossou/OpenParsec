# Installation and troubleshooting

Install with the steps in the [README](../README.md#install). This page covers everything after that. For Ubuntu, see [the original project](https://github.com/cottarts/Open-Parsec-for-Linux).

## GPU drivers

| GPU | Packages |
| --- | --- |
| AMD | `vulkan-radeon` (VA-API comes with `mesa`) |
| Intel | `vulkan-intel`, `intel-media-driver` |
| NVIDIA | `nvidia-utils` and the matching kernel driver |

## What setup does

`open-parsec-setup` signs you in to Parsec, starts `open-parsecd.service` now and at boot, enables the session helper, and adds the panel to your login. It asks whether the panel may change settings without a password. Settings are kept in `/etc/openparsec` and `~/.config/openparsec`.

If you used the original project's `install.sh` before, remove that install first with its `scripts/uninstall-openparsec.sh`.

## Desktop support

| Desktop | Streaming | Display modes in the panel | Clipboard |
| --- | --- | --- | --- |
| KDE Plasma (Wayland) | yes | yes, needs `libkscreen` | through Plasma's clipboard |
| GNOME | yes | yes | switch in Settings |
| Others | needs a session that reaches `graphical-session.target` | no | no |

This table is what the code supports, not a list of tested machines. Plasma keeps every mode change, so if the panel dies during the 15 second confirmation, set the mode back in System Settings.

## When something is wrong

```sh
systemctl status open-parsecd.service --no-pager
systemctl --user status open-parsec-session.service --no-pager
journalctl -u open-parsecd.service -b --no-pager
open-parsec doctor
```

Before sharing any output, remove tokens, account details, hostnames, IP addresses and personal paths. Never share `/etc/openparsec/session.env`.

If your sign-in expired, run `sudo open-parsec-login --install`. Closing the panel does not stop hosting, because the service runs separately.

The official Parsec client for Linux can fail to decode with FFmpeg 8; see [client compatibility](CLIENT-COMPATIBILITY.md).

## Update

Pull, then run `makepkg -si` again in `arch/` and restart `open-parsecd.service`. Restarting disconnects clients.

## Remove

```sh
open-parsec-setup --undo
sudo pacman -Rns open-parsec
```

Your sign-in and settings stay until you delete `/etc/openparsec` and `~/.config/openparsec`. Removing the package does not sign the session out on Parsec's servers; `sudo open-parsec-login --logout` does, if you run it first.
