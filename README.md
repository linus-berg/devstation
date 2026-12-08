# Workstation Playbook

This Ansible playbook automates the configuration of a modern, efficient, and aesthetically pleasing development workstation on Fedora Linux. It is designed for a **Sway** tiling window manager environment with a focus on dark mode, orange/amber accents, and developer productivity.

## Table of Contents
- [Overview](#overview)
- [Requirements](#requirements)
- [Roles](#roles)
- [Usage](#usage)
- [Key Bindings](#key-bindings)
- [Variables](#variables)
- [Development](#development)

## Overview
The playbook installs a comprehensive set of development tools, configures a Wayland-native desktop environment, and sets up advanced terminal and IDE workflows.

### Key Features:
- **Tiling Window Manager:** Sway with Waybar, Wmenu, idle locking and screenshot bindings.
- **Modern Terminal:** Foot with JetBrainsMono Nerd Font.
- **Shell:** zsh as the login shell, with history, completion, fzf key bindings and direnv.
- **Advanced IDE:** Neovim configured via LazyVim, with everything it needs to build parsers and install language servers.
- **Containerization:** Native Podman and Distrobox support.
- **Notification Styling:** Mako with custom dark/orange theme at the bottom-right.
- **Software Management:** JetBrains Toolbox and Flatpak (Flathub) integration.

## Requirements
- **Operating System:** Fedora Linux (with the upstream Sway config that `dnf install sway` pulls in on non-Sway-spin installs).
- **User:** A local user account with `sudo` privileges. Run the playbook as that user, not as root; it uses `sudo` itself where needed.
- **Dependencies:** Ansible (`sudo dnf install ansible`) and the `community.general` collection (included in the `ansible` package; with only `ansible-core`, run `ansible-galaxy collection install -r requirements.yml`).

## Roles

### 1. **`common`**
The foundation of the workstation.
- Installs the `@development-tools` group and essential CLI tools (`git`, `curl`, `jq`, `htop`, `tree`, `zsh`, `ripgrep`, `fzf`, `fd-find`, `bat`, `git-delta`, `direnv`, `gh`).
- Makes zsh your login shell and manages a block in `.zshrc` with history, completion, `$PATH` (local and Flatpak binaries), fzf key bindings and the direnv hook.
- Configures git to use delta as its pager.
- Installs **Podman**, **Podman-Compose**, and **Distrobox** for container management.

### 2. **`fonts`**
Ensures all icons and symbols render correctly.
- Installs `jetbrains-mono-fonts-all`, `google-noto-sans-symbols2-fonts`, Font Awesome 6 (free and brands) and `terminus-fonts`.
- Installs **JetBrainsMono Nerd Font** from the upstream release (checksum-verified), used by foot, LazyVim and Waybar.
- Rebuilds the font cache when fonts change.

### 3. **`neovim`**
A high-performance text editor.
- Installs the latest Neovim.
- Installs what LazyVim needs: `gcc`, `make`, `tree-sitter-cli`, Node.js/npm, and `lazygit` (from the `atim/lazygit` COPR).
- Sets up **LazyVim** for a full IDE-like experience (only if `~/.config/nvim/init.lua` doesn't exist yet).
- Configures a `vim="nvim"` alias in `.zshrc`.

### 4. **`sway`**
The window manager configuration.
- Sets the modifier key (`$mod`) in `/etc/sway/config`.
- Manages modular configuration files in `/etc/sway/config.d/` (font, bar, mouse, colors, commands, keyboard, idle, wallpaper).
- Configures a dark/orange color scheme for window borders and UI elements.
- Locks the screen with swaylock after 5 minutes idle and turns displays off after 10.
- Binds screenshot keys (grimshot).
- Switches to a software cursor in virtual machines, where the hardware cursor is often invisible.

### 5. **`foot`**
The terminal emulator.
- Sets the font to `JetBrainsMono Nerd Font` at size `12`.
- Maintains a clean, minimalist terminal experience.

### 6. **`mako`**
The notification daemon.
- Configures notifications to appear at the **bottom-right** of the screen.
- Features a dark theme with a `2px` orange border to match the system aesthetic.

### 7. **`waybar`**
The status bar.
- Replaces the default swaybar with a modern, modular bar, styled to match the dark/amber theme.
- **Features:** Workspace icons, an integrated taskbar for running applications, window titles, system tray, and live monitoring for CPU (with temperature), Memory, Network, and Battery.

### 8. **`jetbrains_toolbox`**
JetBrains application manager.
- Installs the JetBrains Toolbox App from the official tarball (checksum-verified) into `/opt/jetbrains-toolbox`, with a `jetbrains-toolbox` launcher in `/usr/local/bin`.
- Change `jetbrains_toolbox_version` to upgrade; otherwise re-runs don't download anything.
- Adds Toolbox's IDE launcher scripts to `$PATH` in zsh.

### 9. **`flatpak`**
GUI application management.
- Enables the **Flathub** remote.
- Installs a default set of Flatpak applications (Spotify, Discord).

## Usage

1.  **Configure Variables:**
    Override any of the [variables](#variables) in `group_vars/all.yml`.

2.  **Preview the changes (optional):**
    ```bash
    ansible-playbook workstation.yml --check --diff --ask-become-pass
    ```

3.  **Run the Playbook:**
    ```bash
    ansible-playbook workstation.yml --ask-become-pass
    ```
    Leave out `--ask-become-pass` if you have passwordless sudo. To run only some roles, use their tags, e.g. `--tags sway,waybar`.

4.  **Log out and back in** after the first run, so zsh becomes your shell and swayidle starts. Later config changes are reloaded automatically when you run the playbook from inside Sway.

## Key Bindings

| Keys | Action |
| :--- | :--- |
| `Mod+Shift+c` | Reload the Sway configuration |
| `Print` | Screenshot of the current output |
| `Shift+Print` | Screenshot of a selected area |
| `Alt+Print` | Screenshot of the focused window |

Screenshots are saved to `$XDG_SCREENSHOTS_DIR` (or `~/Pictures`) and copied to the clipboard.

## Variables

Defaults live in each role's `defaults/main.yml`; override them in `group_vars/all.yml`. The most useful ones:

| Variable | Description |
| :--- | :--- |
| `workstation_user` / `workstation_home` | The user to configure and their home directory (default: whoever runs the playbook). |
| `common_packages` | DNF packages installed by the `common` role. |
| `common_git_config` | Global git settings, e.g. delta as pager. Add `user.name`/`user.email` here. |
| `sway_mod_key` | Modifier for the Sway key bindings: `Mod4` (Super/Windows, the default) or `Mod1` (Alt). |
| `sway_kb_layout`, `sway_kb_options` | Keyboard layouts and XKB options. |
| `sway_caps_lock_rebind` | Turn Caps Lock into an extra Control key. |
| `sway_idle_lock_timeout`, `sway_idle_display_off_timeout` | Seconds of idle before locking and before turning displays off. |
| `sway_wallpaper_path`, `sway_wallpaper_mode` | Wallpaper image and how it's scaled. |
| `sway_software_cursor` | Draw the mouse cursor in software, for virtual GPUs that don't show the hardware cursor (default: on in VMs, off on bare metal). Applies at the next login. |
| `fonts_nerd_font_version` | Nerd Fonts release to install. |
| `jetbrains_toolbox_version` | The specific version of JetBrains Toolbox to install. |
| `flatpak_packages` | A list of Flatpak app IDs to install. |

## Development

Lint with [ansible-lint](https://ansible.readthedocs.io/projects/lint/), for example as a pre-commit hook:

```bash
pre-commit install
pre-commit run --all-files
```

---
*Created by Gemini CLI*
