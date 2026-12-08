---
description: Host, port, service and OS scanning.
icon: network-wired
---

# Nmap

## Scanning

{% tabs %}
{% tab title="Hosts" %}
| Command | Description |
| --- | --- |
| `nmap <TARGET> -sn` | Host discovery only, no port scan |
| `nmap -iL hosts.lst -sn` | Host discovery from a list of IPs |
| `nmap <TARGET> -sn --disable-arp-ping -PE` | Force ICMP echo instead of ARP on the local segment |
{% endtab %}

{% tab title="Ports & Services" %}
| Command | Description |
| --- | --- |
| `nmap <TARGET> -p-` | All 65535 ports |
| `nmap <TARGET> -sV -sC` | Version detection and default scripts |
| `nmap <TARGET> -O` | OS detection |
| `nmap <TARGET> -A` | `-sV -sC -O --traceroute` combined |
| `nmap <TARGET> -p445 --script smb-os-discovery.nse` | Run a single script |
| `sudo nmap <TARGET> -v -T4 -sV -sC -p- -O -oN nmap_output.txt` | Full baseline, saved to file |
{% endtab %}

{% tab title="Debug" %}
| Command | Description |
| --- | --- |
| `nmap <TARGET> --reason` | Show why a host or port has its state |
| `nmap <TARGET> --packet-trace` | Show every packet sent and received |
{% endtab %}
{% endtabs %}

## Notes

* On a local segment `-sn` uses ARP by default, not ICMP.
* The TTL of the ping reply hints at the OS: about 128 for Windows, about 64 for Linux.
* Always save the output (`-oN` or `-oA`).

{% hint style="warning" %}
`-p-` with `-sV -sC -O` is slow on a slow link. Scan the top ports first, then run the full scan in the background.
{% endhint %}
