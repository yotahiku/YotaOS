# YotaOS

YotaOS is my independent Fedora 44-based Linux distribution, built around the KDE Plasma desktop. I want it to work as a normal desktop first, with development and cybersecurity tools available without turning the base system into a mix of random shiz.

The design has its own identity: the fox, a dark desktop, a compact floating panel, and a terminal prompt that looks tuff. Under the hood, it's still Fedora and KDE though soo

Maintained by [@yotahiku](https://github.com/yotahiku).

[Project website](https://yota-os.github.io/) · [Download YotaOS](https://sourceforge.net/projects/yotaos/files/) · [Report an issue](https://github.com/yotahiku/YotaOS/issues)

[![Source checks](https://github.com/yotahiku/YotaOS/actions/workflows/source-checks.yml/badge.svg)](https://github.com/yotahiku/YotaOS/actions/workflows/source-checks.yml)

## Where it stands

YotaOS is **in development**, not ready for regular installation on important hardware.

| | |
| --- | --- |
| Source version | `0.3` (development ISO available) |
| Base | Fedora 44, x86_64 |
| Desktop | KDE Plasma |
| Image builder | KIWI NG |
| Security packages | 41 entries in the KIWI security profile; runtime verification pending |

The earlier 0.2-dev ISO booted in a VM with the custom desktop layout. The **YotaOS 0.3** source includes the updated installer setup, Plasma splash, Kicker security menu, and expanded security packages. A local 0.3 image has been tested in a VM. The published cloud-built 0.3 ISO has a SHA-256 checksum; that does not establish that a clean installation and disk-only reboot of that exact artifact have passed.

## Download YotaOS 0.3

The current development ISO is available for x86_64 on [SourceForge](https://sourceforge.net/projects/yotaos/files/cloud-build-46497846656-1/).

- [ISO image](https://sourceforge.net/projects/yotaos/files/cloud-build-46497846656-1/YotaOS-0.3-x86_64.iso/download) (approximately 4 GB)
- [SHA-256 checksum file](https://sourceforge.net/projects/yotaos/files/cloud-build-46497846656-1/YotaOS-0.3-x86_64.iso.sha256/download)

Download both files into the same folder. In a Linux terminal, run `sha256sum -c YotaOS-0.3-x86_64.iso.sha256` to check download integrity. Test the ISO in a disposable UEFI virtual machine first; installation on hardware containing important data is not recommended yet.

## Design decisions

- **Fedora as the base.** Use its packages and boot infrastructure instead of writing replacements for everything.
- **KDE Plasma for the desktop.** The YotaOS layout keeps a 48 px floating panel, fox launcher, dark colors, and a custom wallpaper.
- **Keep the default usable.** Browser, file manager, editor, and terminal belong in the desktop image.
- **Security tools as a profile.** Networking, forensics, wireless analysis, and debugging packages have their own KIWI component. A smaller base edition is a future goal, not a separate release today.
- **Builds should be repeatable.** The Fedora KIWI source revision is pinned, YotaOS changes are kept in an overlay, and CI checks source files before a full build.

More on the desktop and package choices: [DESIGN.md](DESIGN.md).

## Build it

On a Fedora build machine with KIWI dependencies installed:

```bash
git clone https://github.com/yotahiku/YotaOS.git
cd YotaOS
python3 scripts/validate-source.py
python3 scripts/check-security-packages.py
./build/build.sh
```

The last command runs a full ISO build, which can take hours and requires substantial free space. Read the [build notes](docs/BUILDING.md) before running it. Test new images in a disposable VM before touching real partitions.

**Build note:** The build can prompt for your `sudo` password near the final ISO copy and wait for input. Review the build script and [build notes](docs/BUILDING.md) before running it.

## Repository

- `build/yotaos/` contains the image profiles and filesystem overlay.
- `build/upstream.conf` pins the Fedora KIWI source.
- `build/version.conf` controls the YotaOS image version.
- `branding/` keeps the source artwork.
- `scripts/` contains build-related checks.
- `packages/base.txt` is a planning list; the active package selection is in the KIWI XML files.

[Current roadmap](docs/ROADMAP.md) · [Security packages](docs/SECURITY.md) · [Report a problem](https://github.com/yotahiku/YotaOS/issues)

YotaOS is an independent project, not an official Fedora or Kali Linux distribution. Fedora, KDE, KIWI, and included applications remain the work of their respective upstream projects and retain their own licenses. Use security tools only on systems you own or have permission to test.

If you'd like to contribute, go ahead! any help is appreciated.
