# tmux Cheatsheet

## Installation & Setup

```bash
# macOS
brew install tmux

# Ubuntu/Debian
sudo apt install tmux

# Copy config
cp .tmux.conf ~/.tmux.conf
```

## Concepts

**Session > Window > Pane**
- Session: a collection of windows (like a project workspace)
- Window: a full-screen view within a session (like a tab)
- Pane: a split within a window

## Your Bindings (Prefix = `Ctrl-b`)

| Action | Key |
|--------|-----|
| New window | `Ctrl-b c` |
| Rename window | `Ctrl-b ,` |
| Next window | `Ctrl-b n` |
| Previous window | `Ctrl-b p` |
| Jump to window N | `Ctrl-b 0-9` |
| Detach | `Ctrl-b d` |
| Kill window | `Ctrl-b &` |

## Panes

| Action | Key |
|--------|-----|
| Split top/bottom | `Ctrl-b "` |
| Split left/right | `Ctrl-b %` |
| Navigate | `Ctrl-b ↑/↓/←/→` |
| Cycle panes | `Ctrl-b o` |
| Show pane numbers | `Ctrl-b q` (then press number) |
| Resize | `Ctrl-b Ctrl-↑/↓/←/→` |
| Kill pane | `Ctrl-b x` |

**Visual:** Active pane has a green border, inactive panes have grey borders.

**2x2 grid setup:**
```
Ctrl-b "    # split top/bottom
Ctrl-b %    # split bottom left/right
Ctrl-b ↑    # go to top
Ctrl-b %    # split top left/right
```

## Session Commands (terminal)

```bash
tmux new -s name        # new session with name
tmux ls                 # list sessions
tmux attach -t name     # attach to session
tmux kill-session -t name  # kill session
```

## Scrolling & Copy Mode

| Action | Key |
|--------|-----|
| Enter copy mode | `Ctrl-b [` |
| Scroll up/down | Arrow keys or `Page Up/Down` |
| Half-page scroll | `Ctrl-u` / `Ctrl-d` |
| Search | `/` then type pattern |
| Start selection | `Space` |
| Copy selection | `Enter` (or `y` with tmux-yank) |
| Exit copy mode | `q` or `Escape` |
| Paste | `Ctrl-b ]` |

**Mouse:** With `set -g mouse on`, scroll wheel works. Hold `Option` + drag to copy directly to system clipboard.

## Plugin: tmux-yank

- Copies to macOS clipboard automatically
- Install TPM: `git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm`
- Inside tmux: `Ctrl-b I` to install plugins

## Next Steps (optional)

- Custom pane splits (`|` for vertical, `-` for horizontal)
- Vim-style navigation (`h/j/k/l` between panes)
