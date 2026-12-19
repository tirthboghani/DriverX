<h1 align="center">⚙️ DriverX</h1>

<p align="center">
  A Linux shell script that detects your distro and GPU, then installs the matching graphics drivers.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/shell-bash-4EAA25?logo=gnubash&logoColor=white" />
  <img src="https://img.shields.io/badge/platform-Linux-blue?logo=linux&logoColor=white" />
  <img src="https://img.shields.io/github/license/tirthboghani/DriverX" />
</p>

> 🍴 This is a fork of [Hit-Bheda/DriverX](https://github.com/Hit-Bheda/DriverX).
> Original project by **Hit Bheda**. This fork is where I'm improving and testing it.

## 📖 About
DriverX automates the boring part of setting up a fresh Linux install:
it finds out which distribution and GPU you have and installs the
right driver packages with the native package manager.

## ✨ Features
- Root-privilege check before doing anything
- Automatic distro detection
- GPU detection: NVIDIA, AMD, Intel (falls back to generic drivers)
- Installs `pciutils` automatically if `lspci` is missing
- Installs core Mesa/Vulkan packages plus vendor-specific drivers

## 🐧 Supported Distributions
| Family | Package manager |
|--------|-----------------|
| Ubuntu / Debian | `apt` |
| Arch / Manjaro | `pacman` |
| Fedora | `dnf` |
| openSUSE | `zypper` |

## 🚀 Usage
```bash
git clone https://github.com/tirthboghani/DriverX.git
cd DriverX
chmod +x install-drivers.sh
sudo ./install-drivers.sh
```
Reboot after the script finishes.

## ⚙️ How It Works
1. Checks it is running as root
2. Detects the distro (`lsb_release` or `/etc/os-release`)
3. Makes sure `lspci` exists
4. Detects the GPU vendor from `lspci`
5. Installs base graphics packages, then the vendor driver

## ⚠️ Disclaimer
The script changes system packages. Read it before running it, and
test on a VM or non-critical machine first. Use at your own risk.

## 🛣️ Roadmap
- [ ] Fix distro-name matching on `/etc/os-release`
- [ ] Add `--dry-run` and confirmation prompt
- [ ] Improve GPU detection (VGA / 3D controller only)
- [ ] Update outdated package names
- [ ] Add ShellCheck CI via GitHub Actions
- [ ] Add LICENSE

## 🤝 Contributing
Issues and PRs are welcome. Fork the repo, create a branch, and open a pull request.

## 🙏 Credits
- Original author: [Hit Bheda](https://github.com/Hit-Bheda)
- Fork maintained by [Tirth Boghani](https://github.com/tirthboghani)

## 📄 License
Add the original project's license here (check the upstream repo).
