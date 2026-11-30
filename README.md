# Awesome Omarchy [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome resources, tools, themes, and guides for Omarchy - DHH's Arch Linux distribution featuring the Hyprland tiling window manager.

Omarchy is an Arch-based Linux distribution created by David Heinemeier Hansson (DHH), creator of Ruby on Rails. It features the Hyprland tiling window manager and provides a pre-configured, developer-focused environment with essential tools like Neovim, Chromium, Alacritty, and more. Designed for keyboard-driven workflows and streamlined productivity.

## Contents

- [Getting Started](#getting-started)
- [Official Resources](#official-resources)
- [Articles & Reviews](#articles--reviews)
- [Themes & Customization](#themes--customization)
- [Tools & Packages](#tools--packages)
- [Tips and Tricks](#tips-and-tricks)
- [Community & Support](#community--support)
- [Contributing](#contributing)

## Getting Started

### Prerequisites

Before installing Omarchy, ensure you have:
- A computer with at least 4GB RAM (8GB+ recommended)
- 20GB+ of free disk space
- USB drive (4GB+) for bootable installation media
- Stable internet connection
- Basic familiarity with command-line interfaces

**Note:** Omarchy is designed for users comfortable with keyboard-driven interfaces and manual configurations. If you're new to Linux or prefer a conventional desktop environment, consider exploring alternatives like Omakub first.

### Installation Steps

#### 1. Download the Arch Linux ISO

Download the latest Arch Linux ISO from the [official Arch Linux website](https://archlinux.org/download/).

#### 2. Create a Bootable USB

Use a tool like [balenaEtcher](https://www.balena.io/etcher/) (available for Mac, Windows, and Linux) to write the ISO to your USB drive.

#### 3. Prepare Your System

- Restart your computer and enter BIOS/UEFI settings (usually by pressing F2, F12, DEL, or ESC during boot)
- **Disable Secure Boot** - this is required for the installation
- Set the boot order to prioritize USB devices
- Save and exit BIOS

#### 4. Boot from USB

Insert the USB drive and boot from it. You should see the Arch Linux boot menu.

#### 5. Connect to the Internet

**For Wi-Fi:**
```bash
iwctl
station wlan0 scan
station wlan0 get-networks
station wlan0 connect <your_network_name>
# Enter password when prompted
exit
```

**For Ethernet:**
Connection should be automatic once the cable is plugged in.

Verify connection:
```bash
ping -c 3 archlinux.org
```

#### 6. Run the Arch Installer

Execute the guided installer:
```bash
archinstall
```

Follow the prompts and select these recommended options:
- **Mirrors and Repositories:** Select your country/region
- **Disk Configuration:** Use the default partitioning layout
- **File System:** Btrfs with compression (recommended)
- **Disk Encryption:** LUKS encryption (optional but recommended)
- **Hostname:** Choose a name for your computer
- **Root Password:** Set a secure password
- **User Account:** Create a user account with superuser privileges
- **Profile:** Select "Desktop" → "Hyprland"
- **Audio:** Pipewire (recommended)
- **Network Configuration:** NetworkManager

#### 7. Install Omarchy

After the base Arch installation completes, follow the [official Omarchy installation guide](https://manuals.omamix.org/2/the-omarchy-manual/50/getting-started) to configure Omarchy-specific components.

#### 8. Post-Installation

After first boot, run the post-installation check:
```bash
~/.local/share/omarchy/bin/ohmarchy-post-install-check
```

This validates your installation and ensures all components are properly configured.

## Official Resources

- [Omarchy Official Website](https://omarchy.org) - Main website and downloads
- [Omarchy Manual](https://manuals.omamix.org/2/the-omarchy-manual/50/getting-started) - Comprehensive documentation
- [Omarchy GitHub Repository](https://github.com/basecamp/omarchy) - Source code and issue tracking
- [Arch Linux Wiki](https://wiki.archlinux.org/) - Essential reference for Arch-based systems

## Articles & Reviews

- [All-in on Omarchy at 37signals](https://world.hey.com/dhh/all-in-on-omarchy-at-37signals-68162450) - DHH's announcement of 37signals' adoption
- [What Is Omarchy Linux, and Why Is 37signals Moving to It?](https://thenewstack.io/what-is-omarchy-linux-and-why-is-37signals-moving-to-it/) - The New Stack analysis
- [Omarchy 2.0 Launches with Full ISO Distribution](https://biggo.com/news/202508261933_Omarchy_2.0_Launches_with_ISO_Distribution) - BigGo News coverage
- [Omarchy 2.0: A Linux OS Built for Developers and Creators in 2025](https://www.geeky-gadgets.com/omarchy-2-os-developer-focused-linux-distribution/) - Geeky Gadgets review
- [Omarchy: DHH's Arch Linux Distro Blends Innovation and Ethical Concerns](https://www.webpronews.com/omarchy-dhhs-arch-linux-distro-blends-innovation-and-ethical-concerns/) - WebProNews analysis
- [Omarchy 2.0 - The Arch-Based, Hyprland, Non-Woke Distro](https://lunduke.locals.com/post/7223141/omarchy-2-0-the-arch-based-hyprland-non-woke-distro) - Lunduke coverage

## Themes & Customization

- [Omarchy Themes](https://omarchythemes.com/) - Curated collection of 112+ official and community themes for Omarchy with filtering options
- [Hyprland Wiki](https://wiki.hyprland.org/) - Official Hyprland documentation for customization
- [Hyprland Themes Collection](https://github.com/hyprland-community/awesome-hyprland) - Community themes and configurations

## Tools & Packages

### Pre-installed Tools

Omarchy comes with these essential tools out of the box:
- **Neovim** - Modal text editor
- **Alacritty** - GPU-accelerated terminal emulator
- **Chromium** - Web browser
- **Spotify** - Music streaming
- **Typora** - Markdown editor
- **LibreOffice** - Office suite
- **Zoom** - Video conferencing

### Recommended AUR Packages

- `yay` - AUR helper for easy package management
- `omarchy-chromium-bin` - Omarchy-optimized browser
- Additional packages available through standard Arch repositories and AUR

### Community Tools

- [SealRun](https://github.com/RobGanon/bsv-ai-security) - Verifies an AI run before it starts and proves it afterwards: checks the exact code bytes against a signed manifest, refuses to launch on tampering, and keeps a hash-chained journal with optional BSV anchoring. Linux-only, stdlib-only Python, research preview.
## Tips and Tricks

### Essential Keyboard Shortcuts

Omarchy uses Hyprland's tiling window manager with keyboard-driven navigation:

- `SUPER + Return` - Open terminal
- `SUPER + Q` - Close focused window
- `SUPER + M` - Exit/logout
- `SUPER + V` - Toggle floating mode
- `SUPER + J/K` - Move focus between windows
- `SUPER + 1-9` - Switch to workspace 1-9
- `SUPER + SHIFT + 1-9` - Move window to workspace 1-9
- `SUPER + Mouse` - Move/resize windows
- `SUPER + CTRL + SPACE` - Cycle through backgrounds

### Theme Management

Switch between built-in themes:
```bash
ohmarchy-theme-next
```

Themes are stored in `~/.config/hypr/themes/` and can be customized by editing the configuration files.

### Package Management

**Update system:**
```bash
sudo pacman -Syu
```

**Install packages:**
```bash
sudo pacman -S <package_name>
```

**Search for packages:**
```bash
pacman -Ss <search_term>
```

**Install AUR packages (with yay):**
```bash
yay -S <package_name>
```

### Configuration Files

Key configuration locations:
- Hyprland config: `~/.config/hypr/hyprland.conf`
- Waybar config: `~/.config/waybar/`
- Alacritty config: `~/.config/alacritty/alacritty.yml`
- Neovim config: `~/.config/nvim/`

### System Maintenance

**Clean package cache:**
```bash
sudo pacman -Sc
```

**Remove orphaned packages:**
```bash
sudo pacman -Rns $(pacman -Qtdq)
```

**Check system logs:**
```bash
journalctl -p 3 -xb
```

### Performance Optimization

- Use `htop` or `btop` to monitor system resources
- Disable unnecessary startup services with `systemctl`
- Utilize Btrfs compression for better disk performance
- Keep your system updated regularly for performance improvements

### Troubleshooting

**If Hyprland won't start:**
- Check logs: `cat ~/.local/share/hyprland/hyprland.log`
- Verify graphics drivers are installed correctly
- Ensure Wayland support is enabled

**Network issues:**
- Restart NetworkManager: `sudo systemctl restart NetworkManager`
- Check connection status: `nmcli device status`

**Audio problems:**
- Restart Pipewire: `systemctl --user restart pipewire`
- Check audio devices: `pactl list sinks`

## Community & Support

- [Omarchy Discord Server](https://discord.gg/omarchy) - Community chat and support
- [GitHub Discussions](https://github.com/basecamp/omarchy/discussions) - Technical discussions and Q&A
- [Arch Linux Forums](https://bbs.archlinux.org/) - General Arch Linux support
- [r/archlinux](https://www.reddit.com/r/archlinux/) - Reddit community

## Contributing

Contributions are welcome! To add resources to this list:

1. Fork this repository
2. Add your resource in the appropriate section
3. Ensure links are valid and resources are high-quality
4. Follow the existing formatting style
5. Submit a pull request with a clear description

### Criteria for Inclusion

- Resources must be relevant to Omarchy or its core components (Arch Linux, Hyprland)
- Links must be to high-quality, maintained resources
- No duplicate or redundant entries
- Prefer official sources and well-established community resources
- Articles should provide substantial value or unique perspectives

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**Note:** Omarchy is an independent project. This awesome list is community-maintained and not officially affiliated with the Omarchy project or 37signals.
