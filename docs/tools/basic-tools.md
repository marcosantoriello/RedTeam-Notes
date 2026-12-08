---
description: Quick reference for VPN and networking basics, jq, tmux and Vim.
icon: terminal
---

# Basic tools

## VPN and networking

```bash
sudo openvpn user.ovpn      # connect to the VPN
ip a                        # show our IP addresses (or: ifconfig)
ip -4 a show tun0           # IPv4 address of tun0
netstat -rn                 # routing table: networks reachable via the VPN

# append a new IP / hostname entry to /etc/hosts
echo "<TARGET_IP> <HOSTNAME>" | sudo tee -a /etc/hosts
```

## JSON output

```bash
jq . file.json                    # pretty-print a JSON file
curl https://<TARGET>/ | jq .     # pretty-print a JSON response
```

## tmux

Start a session with `tmux`. The default prefix is `Ctrl+b`: press it, release, then press the key.

### Windows and panes

| Keys | Action |
| --- | --- |
| `prefix` `c` | New window |
| `prefix` `1` | Switch to window 1 |
| `prefix` `%` | Split pane into left and right |
| `prefix` `"` | Split pane into top and bottom |
| `prefix` `→` | Move to the pane on the right |
| `prefix` `q` | Show pane numbers |
| `prefix` `x` | Close the current pane (confirm with `y`) |
| `prefix` `:` | Open the command prompt |

### Copy and paste

| Keys | Action |
| --- | --- |
| `prefix` `[` | Enter copy mode |
| `Ctrl+Space` | Start the selection (in copy mode) |
| `Alt+w` | Copy the selection and leave copy mode |
| `prefix` `]` | Paste inside tmux |
| `Shift` + mouse selection, then `Ctrl+Shift+c` | Copy to the system clipboard (Linux terminals) |

{% hint style="info" %}
The selection keys above are for the emacs-style copy mode. With `mode-keys vi`, use `Space` to start the selection and `Enter` to copy.
{% endhint %}

### Configuration

{% code title="~/.tmux.conf" %}
```bash
set -g status-style bg=yellow,fg=black
set -g mouse on     # can also be typed in the command prompt
```
{% endcode %}

## Vim

Open a file with `vim <FILE>`.

### Modes, saving and quitting

| Keys | Action |
| --- | --- |
| `i` | Enter insert mode |
| `Esc` | Back to normal mode |
| `Shift+v` | Visual line mode (extend with `j` / `k`) |
| `:w` | Save |
| `:q` | Quit |
| `:q!` | Quit without saving |
| `:wq` | Save and quit |

### Editing and moving

| Keys | Action |
| --- | --- |
| `x` | Cut a character |
| `dw` | Cut a word |
| `dd` | Cut the line |
| `yw` | Copy (yank) a word |
| `yy` | Copy the line |
| `p` | Paste |
| `u` | Undo |
| `Ctrl+r` | Redo |
| `:1` | Go to line 1 |

### Configuration

{% code title="~/.vimrc" %}
```vim
set mouse=a
set number
set tabstop=4
set shiftwidth=4
set showcmd
set encoding=utf-8
syntax on
filetype on
```
{% endcode %}
