# 🚀 tmux Setup Guide for Mac M1

Complete tmux configuration and tutorial for productivity on macOS.

---

## 📋 Table of Contents

- [Installation](#-installation)
- [Configuration](#-configuration)
- [Quick Start](#-quick-start)
- [Commands Cheatsheet](#-commands-cheatsheet)
- [Keyboard Shortcuts](#-keyboard-shortcuts)
- [Productivity Workflows](#-productivity-workflows)
- [Troubleshooting](#-troubleshooting)

---

## 🔧 Installation

### Install tmux via Homebrew

```bash
brew install tmux
```

### Verify Installation

```bash
tmux -V
```

---

## ⚙️ Configuration

### 1. Create Configuration File

```bash
nano ~/.tmux.conf
```

### 2. Add Configuration

Copy and paste this optimized config:

```bash
# tmux Configuration for Mac M1
# Based on geohot's config with enhancements

# ---- PREFIX KEY ----
unbind C-b
set -g prefix `
bind-key ` last-window
bind-key e send-prefix

# ---- SPLIT PANES ----
bind-key | split-window -h
bind-key - split-window -v
bind-key v split-window -h
bind-key s split-window -v

# ---- PANE NAVIGATION ----
bind-key h select-pane -L
bind-key j select-pane -D
bind-key k select-pane -U
bind-key l select-pane -R

# ---- MOUSE SUPPORT ----
set -g mouse on

# ---- RELOAD CONFIG ----
bind-key r source-file ~/.tmux.conf \; display-message "Config reloaded!"

# ---- STATUS BAR ----
set -g status-position bottom
set -g status-bg colour234
set -g status-fg colour137
set -g status-left ''
set -g status-right '#[fg=colour233,bg=colour241,bold] %d/%m #[fg=colour233,bg=colour245,bold] %H:%M:%S '
set -g status-right-length 50
set -g status-left-length 20

# ---- WINDOW STATUS ----
setw -g window-status-current-format ' #I#[fg=colour250]:#[fg=colour255]#W#[fg=colour50]#F '
setw -g window-status-format ' #I#[fg=colour237]:#[fg=colour250]#W#[fg=colour244]#F '

# ---- COPY MODE ----
setw -g mode-keys vi
bind-key -T copy-mode-vi v send-keys -X begin-selection
bind-key -T copy-mode-vi y send-keys -X copy-selection-and-cancel

# ---- COLORS ----
set -g default-terminal "screen-256color"
set -g pane-border-style fg=colour238
set -g pane-active-border-style fg=colour51

# ---- HISTORY ----
set-option -g history-limit 5000
```

### 3. Save and Exit

- Press `Ctrl+X`
- Press `Y` (yes to save)
- Press `Enter` (confirm filename)

---

## 🎯 Quick Start

### Start tmux

```bash
tmux
```

### Create Your First Layout

```bash
# Split vertical (side-by-side)
` v

# Split horizontal (top/bottom)
` s

# Navigate between panes
` h  # left
` j  # down
` k  # up
` l  # right
```

### Exit tmux

```bash
exit
# or
Ctrl+D
```

---

## 📚 Commands Cheatsheet

> **Note:** Prefix key is `` ` `` (backtick, located top-left of keyboard, above Tab)

### Session Management

| Command | Description |
|---------|-------------|
| `tmux` | Start new session |
| `tmux new -s dev` | Start session named "dev" |
| `tmux ls` | List all sessions |
| `tmux attach -t dev` | Attach to session "dev" |
| `tmux kill-session -t dev` | Kill session "dev" |
| `` ` d`` | Detach from current session |
| `` ` s`` | List sessions (interactive) |
| `` ` $`` | Rename current session |

### Window Management

| Command | Description |
|---------|-------------|
| `` ` c`` | Create new window |
| `` ` ,`` | Rename current window |
| `` ` n`` | Next window |
| `` ` p`` | Previous window |
| `` ` 0-9`` | Jump to window number |
| `` ` w`` | List all windows |
| `` ` &`` | Kill current window |

### Pane Management

#### Creating Panes

| Command | Description |
|---------|-------------|
| `` ` v`` | Split vertical (recommended) |
| `` ` s`` | Split horizontal (recommended) |
| `` ` \|`` | Split vertical (alternative) |
| `` ` -`` | Split horizontal (alternative) |

#### Navigating Panes

| Command | Description |
|---------|-------------|
| `` ` h`` | Move to left pane |
| `` ` j`` | Move to pane below |
| `` ` k`` | Move to pane above |
| `` ` l`` | Move to right pane |
| `` ` o`` | Cycle through panes |
| `` ` ;`` | Toggle last active pane |

#### Pane Actions

| Command | Description |
|---------|-------------|
| `` ` z`` | Toggle pane zoom (fullscreen) |
| `` ` x`` | Kill current pane |
| `` ` !`` | Convert pane to window |
| `` ` Space`` | Cycle through layouts |
| **Mouse** | Click & drag borders to resize |

### Copy Mode

| Command | Description |
|---------|-------------|
| `` ` [`` | Enter copy mode |
| `h j k l` | Move cursor (Vi keys) |
| `v` | Start selection |
| `y` | Copy selection |
| `` ` ]`` | Paste |
| `q` | Exit copy mode |

### System

| Command | Description |
|---------|-------------|
| `` ` r`` | Reload config |
| `` ` ?`` | Show all keybindings |
| `` ` :`` | Enter command mode |
| `` ` t`` | Show clock |

---

## ⌨️ Keyboard Shortcuts

### MacBook Air Key Locations

```
┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬─────┐
│`~ │ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │ 7 │ 8 │ 9 │ 0 │-_ │=+ │ Del │
├───┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬───┤
│ Tab │ Q │ W │ E │ R │ T │ Y │ U │ I │ O │ P │ [ │ ] │\| │
├─────┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴───┤
│ Caps │ A │ S │ D │ F │ G │ H │ J │ K │ L │ ; │ ' │Return│
└──────┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴──────┘
```

- **Prefix `` ` ``**: Top-left, above Tab key
- **Horizontal split `-`**: Top row, right of `0`
- **Vertical split `|`**: Shift + `\` (right of `]`)

---

## 💼 Productivity Workflows

### 1. Three-Pane Coding Setup

```bash
tmux new -s dev

# Create layout:
` v    # Split vertical
` j    # Move down
` s    # Split horizontal
```

**Result:**
```
┌─────────────┬─────────────┐
│             │             │
│   Editor    │  Terminal   │
│   (vim)     │  (tests)    │
│             │             │
├─────────────┼─────────────┤
│             │             │
│   Logs      │   Monitor   │
│             │   (htop)    │
└─────────────┴─────────────┘
```

### 2. Full-Stack Development

```bash
tmux new -s fullstack

# Window 0: Frontend
` c
` ,
# Type: "frontend"
` v

# Window 1: Backend
` c
` ,
# Type: "backend"
` v

# Window 2: Database
` c
` ,
# Type: "database"
```

### 3. System Monitoring

```bash
tmux new -s monitor

# Top-left: htop
htop

# Top-right: Network
` v
sudo iftop

# Bottom: Logs
` j
` s
tail -f /var/log/system.log
```

---

## 🛠️ Troubleshooting

### tmux immediately exits with `[exited]`

**Cause:** Syntax error in `.tmux.conf`

**Solution:**
```bash
# Start tmux without config
tmux -f /dev/null

# Check config for errors
cat ~/.tmux.conf
```

### Colors look wrong

**Solution:** Add to `~/.zshrc`:
```bash
export TERM=tmux-256color
```

Then reload:
```bash
source ~/.zshrc
```

### Mouse not working

**Check:** Ensure this line is in `.tmux.conf`:
```bash
set -g mouse on
```

Then reload:
```bash
` r
```

### "no server running" error

**Solution:**
```bash
# Kill all tmux processes
pkill -9 tmux

# Remove socket files
rm -rf /tmp/tmux-*

# Start fresh
tmux
```

### Nested tmux warning

**Issue:** Running `tmux` inside tmux

**Solution:**
```bash
# Exit the nested session
exit

# Or detach
` d
```

### Can't copy to system clipboard

**Mac Solution:**
```bash
# In copy mode, after selecting text:
# Press y to copy to tmux buffer
# Then use pbpaste to access system clipboard

pbpaste
```

---

## 📦 Recommended Tools

Install these for enhanced productivity:

```bash
# System monitoring
brew install htop
brew install glances

# Disk usage
brew install ncdu

# Directory tree
brew install tree

# Better top
brew install btop
```

---

## 🎓 Learning Resources

### Essential Commands to Memorize

```bash
# Start
tmux

# Split
` v    # vertical
` s    # horizontal

# Navigate
` h/j/k/l

# Detach
` d

# Reattach
tmux attach
```

### Practice Workflow

1. Start tmux: `tmux`
2. Create 3 panes: `` ` v`` → `` ` s``
3. Run different commands in each
4. Detach: `` ` d``
5. Reattach: `tmux attach`
6. Navigate: `` ` h/j/k/l``

---

## 🔥 Pro Tips

1. **Session Persistence**: Detach (`` ` d``) keeps everything running
2. **Mouse Mode**: Click to select, drag to resize
3. **Zoom Panes**: `` ` z`` for temporary fullscreen
4. **Quick Rename**: `` ` ,`` for windows, `` ` $`` for sessions
5. **Kill Stuck Process**: `` ` x`` kills pane, not entire tmux
6. **Auto-Layouts**: `` ` Space`` cycles through preset layouts
7. **Command Mode**: `` ` :`` for advanced commands

---

## 📄 License

This configuration is based on [geohot's tmux config](https://github.com/geohot/configuration/blob/master/.tmux.conf) with enhancements for Mac M1.

---

## 🤝 Contributing

Feel free to fork and customize this configuration for your needs!

---

**Happy tmuxing! 🚀**
