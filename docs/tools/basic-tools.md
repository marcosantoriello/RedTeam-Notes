---
description: Quick reference for VPN and networking basics, jq, netcat, proxychains, tmux and Vim.
icon: terminal
---

# Basic tools

## General

{% tabs %}
{% tab title="VPN & Network" %}
| Command | Description |
| --- | --- |
| `sudo openvpn user.ovpn` | Connect to the VPN |
| `ip a` or `ifconfig` | Show our IP addresses |
| `ip -4 a show tun0` | IPv4 address of `tun0` |
| `netstat -rn` | Routing table: networks reachable via the VPN |
| `echo "<TARGET_IP> <HOSTNAME>" \| sudo tee -a /etc/hosts` | Add an entry to `/etc/hosts` |
{% endtab %}

{% tab title="JSON" %}
| Command | Description |
| --- | --- |
| `jq . file.json` | Pretty-print a JSON file |
| `curl https://<TARGET>/ \| jq .` | Pretty-print a JSON response |
{% endtab %}

{% tab title="netcat" %}
| Command | Description |
| --- | --- |
| `nc -lnvp <PORT>` | Listener (`-l` listen, `-n` no DNS, `-v` verbose, `-p` port) |
| `nc -nv <TARGET> <PORT>` | Connect to a port / banner grab |

{% hint style="info" %}
`socat` is a more capable alternative, for example to get a full TTY in one step.
{% endhint %}
{% endtab %}

{% tab title="proxychains" %}
Routes the traffic of a command-line tool through a proxy, for example Burp.

{% code title="/etc/proxychains.conf (or /etc/proxychains4.conf)" %}
```ini
[ProxyList]
# comment out the default entry
# socks4 127.0.0.1 9050
http 127.0.0.1 8080
```
{% endcode %}

| Command | Description |
| --- | --- |
| `proxychains -q curl http://<TARGET>:<PORT>` | Run a tool through the proxy (`-q` hides connection messages) |

{% hint style="info" %}
The requests show up in the Burp history. Metasploit can do the same natively with [`set PROXIES`](metasploit.md).
{% endhint %}
{% endtab %}
{% endtabs %}

## tmux

Default prefix: `Ctrl+b`. Press it, release, then press the key.

{% tabs %}
{% tab title="Windows" %}
| Command | Description |
| --- | --- |
| `tmux` | Start tmux |
| `prefix` `c` | New window |
| `prefix` `1` | Switch to window 1 |
| `prefix` `:` | Open the command prompt |
{% endtab %}

{% tab title="Panes" %}
| Command | Description |
| --- | --- |
| `prefix` `%` | Split into left and right |
| `prefix` `"` | Split into top and bottom |
| `prefix` `→` | Move to the pane on the right |
| `prefix` `q` | Show pane numbers |
| `prefix` `x` | Close the current pane (confirm with `y`) |
{% endtab %}

{% tab title="Copy" %}
| Command | Description |
| --- | --- |
| `prefix` `[` | Enter copy mode |
| `Ctrl+Space` | Start the selection |
| `Alt+w` | Copy the selection and leave copy mode |
| `prefix` `]` | Paste inside tmux |
| `Shift` + mouse selection, then `Ctrl+Shift+c` | Copy to the system clipboard (Linux terminals) |

{% hint style="info" %}
These selection keys are for the emacs-style copy mode. With `mode-keys vi`, use `Space` to start the selection and `Enter` to copy.
{% endhint %}
{% endtab %}

{% tab title="Config" %}
{% code title="~/.tmux.conf" %}
```bash
set -g status-style bg=yellow,fg=black
set -g mouse on     # can also be typed in the command prompt
```
{% endcode %}
{% endtab %}
{% endtabs %}

## Vim

{% tabs %}
{% tab title="Main" %}
| Command | Description |
| --- | --- |
| `vim <FILE>` | Open a file |
| `i` | Enter insert mode |
| `Esc` | Back to normal mode |
| `:w` | Save |
| `:q` | Quit |
| `:q!` | Quit without saving |
| `:wq` | Save and quit |
{% endtab %}

{% tab title="Edit" %}
| Command | Description |
| --- | --- |
| `x` | Cut a character |
| `dw` | Cut a word |
| `dd` | Cut the line |
| `yw` | Copy (yank) a word |
| `yy` | Copy the line |
| `p` | Paste |
| `u` | Undo |
| `Ctrl+r` | Redo |
{% endtab %}

{% tab title="Navigate" %}
| Command | Description |
| --- | --- |
| `:1` | Go to line 1 |
| `Shift+v` | Visual line mode (extend with `j` / `k`) |
{% endtab %}

{% tab title="Config" %}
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
{% endtab %}
{% endtabs %}
