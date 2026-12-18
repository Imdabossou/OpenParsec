# OpenParsec

An experimental Parsec **host** for Arch Linux, with a GTK control panel and KDE Plasma support. Connect to your Arch PC from the official Parsec clients.

This is the Arch variant of [Open Parsec for Linux](https://github.com/cottarts/Open-Parsec-for-Linux), which is based on [Lowlat](https://github.com/nomi-san/lowlat). **On Ubuntu, use the original.** It is not the [iPad client](https://github.com/hugeBlack/OpenParsec) of the same name, whose logo it uses.

> **Status:** the package builds and the panel runs on Arch with Plasma 6. A full remote session has not been tested with this package yet.

## Features

- **Hardware encoding:** H.264 or HEVC through VA-API or NVENC, captured with DRM and Vulkan.
- **One or two screens:** pick which screens to stream, each with its own FPS, bitrate and codec.
- **Plasma and GNOME:** switch display modes from the panel and share clipboard text.
- **Control panel:** live status, connected clients, profiles and a tray icon, in English or French.
- **Built from source:** a normal pacman package; the binaries bundled in the release archive are not used.

PipeWire capture and AV1 are not supported. You need a Parsec account.

## Install

On x86_64 with a working Vulkan driver and hardware encoder:

```sh
sudo pacman -S --needed base-devel git
git clone https://github.com/Imdabossou/OpenParsec
cd OpenParsec/arch
makepkg -si
open-parsec-setup
```

Run `open-parsec-setup` from a terminal in your desktop session, as your normal user. The host service runs as root, because capturing the screen this way requires it.

See [installation and troubleshooting](docs/INSTALL.md) for removal, logs and desktop support, and the [packaging notes](arch/README.md) for what the Arch patch changes.

## Licence

Host and application code: [MIT](LICENSE), with [upstream attribution](UPSTREAM.md). The OpenParsec logo has a separate [GPL-3.0 notice](docs/LOGO-NOTICE.md) and [licence](docs/LICENSE.GPL-3.0). This project is independent of Parsec/Unity, Lowlat and the original Open Parsec for Linux maintainers. Parsec may change its services at any time.
