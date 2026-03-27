# Ubunterm

A headless server setup for Ubuntu and Debian, in the spirit of [Omarchy](https://omarchy.com) by DHH.

## Requirements

- Ubuntu or Debian installation
- Internet connection
- `sudo` privileges

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/sorenpeng/ubunterm/main/install.sh | bash
```

## What it sets up

- **Shell**: Bash with starship prompt, fzf, eza, zoxide
- **Terminal**: tmux (auto-starts on login)
- **Editors**: Neovim (LazyVim), opencode, claude-code
- **Dev tools**: mise (Ruby + Node), docker, github-cli, lazygit, lazydocker
- **Networking**: SSH, Tailscale
- **System**: btop, jq, tldr, man-db

## Utilities

- `ubunterm-ssh` - Add SSH public key and optionally disable password auth
- `ubunterm-theme` - Interactive Neovim theme selector (16 themes)
- `ubunterm-refresh` - Reinstall Ubunterm with latest defaults

## Interactive prompts

During installation you'll be asked to optionally set up:

- GitHub authentication
- Tailscale network
- SSH public keys
- Proxmox serial console (if detected)
