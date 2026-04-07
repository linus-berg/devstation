# Workstation Playbook

This Ansible playbook automates the configuration of a modern, efficient, and aesthetically pleasing development workstation on Fedora Linux. It is designed for a **Sway** tiling window manager environment with a focus on dark mode, orange/amber accents, and developer productivity.

## Table of Contents
- [Overview](#overview)
- [Requirements](#requirements)
- [Roles](#roles)
- [Usage](#usage)
- [Variables](#variables)

## Overview
The playbook installs a comprehensive set of development tools, configures a Wayland-native desktop environment, and sets up advanced terminal and IDE workflows.

### Key Features:
- **Tiling Window Manager:** Sway with Waybar and Wmenu.
- **Modern Terminal:** Foot with a minimalist configuration.
- **Advanced IDE:** Neovim configured via LazyVim.
- **Containerization:** Native Podman and Distrobox support.
- **Notification Styling:** Mako with custom dark/orange theme at the bottom-right.
- **Software Management:** JetBrains Toolbox and Flatpak (Flathub) integration.

## Requirements
- **Operating System:** Fedora Linux.
- **User:** A local user account with `sudo` privileges (default: `linusberg`).
- **Dependencies:** Ansible installed on the local machine.

## Roles

### 1. **`common`**
The foundation of the workstation.
- Installs the `@Development Tools` group and essential CLI tools (`git`, `curl`, `jq`, `htop`, `tree`, `zsh`, `ripgrep`, `fzf`, `fd-find`, `bat`, `git-delta`, `direnv`, `gh`).
- Configures the user's `$PATH` in `.zshrc` to include local and Flatpak binaries.
- Installs **Podman**, **Podman-Compose**, and **Distrobox** for container management.

### 2. **`fonts`**
Ensures all icons and symbols render correctly.
- Installs `jetbrains-mono-fonts-all`, `google-noto-sans-symbols2-fonts`, and `fontawesome-fonts`.
- Updates the system font cache.

### 3. **`neovim`**
A high-performance text editor.
- Installs the latest Neovim.
- Sets up **LazyVim** for a full IDE-like experience.
- Configures a `vim="nvim"` alias in `.zshrc`.

### 4. **`sway`**
The window manager configuration.
- Manages modular configuration files in `/etc/sway/config.d/` (font, bar, mouse, colors, commands, keyboard).
- Configures a dark/orange color scheme for window borders and UI elements.

### 5. **`foot`**
The terminal emulator.
- Sets the font to `monospace` at size `12`.
- Maintains a clean, minimalist terminal experience.

### 6. **`mako`**
The notification daemon.
- Configures notifications to appear at the **bottom-right** of the screen.
- Features a dark theme with a `2px` orange border to match the system aesthetic.

### 7. **`waybar`**
The status bar.
- Replaces the default swaybar with a modern, modular bar.
- **Features:** Workspace icons, an integrated taskbar for running applications, window titles, system tray, and live monitoring for CPU (with temperature), Memory, Network, and Battery.

### 8. **`jetbrains_toolbox`**
JetBrains application manager.
- Installs the JetBrains Toolbox App from an official tarball.
- Allows for easy version management via Ansible variables.

### 9. **`flatpak`**
GUI application management.
- Enables the **Flathub** remote.
- Installs a default set of Flatpak applications (IntelliJ, Spotify, Discord, etc.).

## Usage

1.  **Configure Variables:**
    Update `group_vars/all.yml` with your specific hardware details (e.g., disk name, network interfaces) and preferred tool versions.

2.  **Run the Playbook:**
    ```bash
    ansible-playbook -i inventory/workstation.yml workstation.yml --ask-become-pass
    ```

3.  **Reload Sway:**
    Press `Mod+Shift+R` to apply the new configurations.

## Variables

Key variables can be customized in `group_vars/all.yml`:

| Variable | Description |
| :--- | :--- |
| `workstation_user` | The local username to configure. |
| `conky_disk` | The primary disk for I/O monitoring (e.g., `nvme0n1`). |
| `conky_wlan_interface` | The wireless interface name. |
| `conky_lan_interface` | The ethernet interface name. |
| `jetbrains_toolbox_version` | The specific version of JetBrains Toolbox to install. |
| `flatpak_packages` | A list of Flatpak app IDs to install. |

---
*Created by Gemini CLI*
