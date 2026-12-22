# Packaging notes

To install, see the [main README](../README.md#install).

The PKGBUILD downloads the original project's 0.2.0 archive, deletes the binaries bundled in it, applies `arch.patch` and compiles the rest. Files go to `/usr/lib/open-parsec` instead of `/opt` and `/usr/local`.

## What the patch changes

- Screens are detected and can be chosen, instead of assuming `DP-1` and `HDMI-A-1`.
- Display modes work on Plasma through `kscreen-doctor`.
- The panel shows Plasma's clipboard as ready.
- Sign-in finds Konsole and other terminals, not only Debian's and GNOME's.
- The window buttons show under the Breeze theme.
- The GNOME clipboard service that the panel switches on is included.
- The web panel works with the second screen's settings.
- Custom modes read the monitor's EDID again after a swap.
- The password prompt has English text.

## Changing the patch

Extract the archive, commit it to a scratch Git repository, apply `arch.patch`, edit, then write `git diff` back to `arch.patch` and run `updpkgsums`. New files need `git add -N` first to appear in the diff.
