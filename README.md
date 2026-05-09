# dotfiles

Personal dotfiles and small tools.

## proxy-switch

Proxy switcher for commuting between home (Clash) and office (Intel network).

### Usage

```bash
# Switch to Clash (home)
eval "$(proxy-switch --eval home)"

# Switch to Intel proxy (office)
eval "$(proxy-switch --eval intel)"

# Turn off proxy
eval "$(proxy-switch --eval off)"

# Persistent (new terminals only, no immediate effect)
proxy-switch home
proxy-switch intel
proxy-switch off

# Check status
proxy-switch status
```

### Features

- Shell environment (`~/.bashrc`, `~/.profile`)
- apt proxy (`/etc/apt/apt.conf.d/`)
- systemd user environment (GUI apps)
