# oddor-handbrake-dkms

Linux driver for the ODDOR-HANDBRAKE USB handbrake (`1021:1888`).

## Supported devices

Only `1021:1888` (ODDOR-HANDBRAKE). It won't touch anything else. If you've got a different handbrake with a different VID:PID, open an issue and I'll look at adding it.

Exposes:
- `ABS_THROTTLE` - brake axis, 0-32767
- `BTN_TRIGGER`

## Requirements

DKMS, kernel headers, gcc/make. On Arch:

```bash
sudo pacman -S --needed linux-headers dkms base-devel
```

Debian/Ubuntu:
```bash
sudo apt install linux-headers-$(uname -r) dkms build-essential
```

Fedora:
```bash
sudo dnf install kernel-devel dkms make gcc
```

## Install

Arch users, there's a PKGBUILD in `pkg/`:
```bash
git clone <this-repo-url>
cd oddor-handbrake-dkms/pkg
makepkg -si
```

Everyone else:
```bash
git clone <this-repo-url>
cd oddor-handbrake-dkms
sudo mkdir -p /usr/src/oddor-handbrake-1.0
sudo cp kernel-module/{Makefile,dkms.conf,oddor_handbrake.c} /usr/src/oddor-handbrake-1.0/
sudo dkms add oddor-handbrake/1.0
sudo dkms install oddor-handbrake/1.0
```

After that just unplug/replug the handbrake (or reboot). It'll load on its own from then on and DKMS will rebuild it whenever the kernel updates, same as any other DKMS module.

## Uninstall

Arch:
```bash
sudo pacman -R oddor-handbrake-dkms
```

Other distros:
```bash
sudo dkms remove oddor-handbrake/1.0 --all
sudo rm -rf /usr/src/oddor-handbrake-1.0
```

## License

GPL-2.0-only, see [LICENSE](LICENSE).
