---
description: Directory, file, subdomain and virtual host fuzzing.
icon: magnifying-glass
---

# Gobuster & ffuf

## Fuzzing

{% tabs %}
{% tab title="Directories & Files" %}
| Command | Description |
| --- | --- |
| `gobuster dir -u http://<TARGET>/ -w /usr/share/wordlists/dirb/big.txt` | Basic directory and file brute force |
| `gobuster dir -u http://<TARGET>/ -w /usr/share/wordlists/dirb/big.txt -x php,html,txt,asp,js,sh,zip -t 50 -q -o out.txt` | With extensions, 50 threads, output to file |
{% endtab %}

{% tab title="Subdomains (DNS)" %}
| Command | Description |
| --- | --- |
| `gobuster dns --domain <DOMAIN> -w /usr/share/seclists/Discovery/DNS/namelist.txt` | DNS subdomain brute force |
{% endtab %}

{% tab title="Virtual Hosts" %}
| Command | Description |
| --- | --- |
| `ffuf -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-20000.txt -H "Host: FUZZ.<DOMAIN>" -u http://<TARGET>/ -ac` | Virtual host fuzzing through the `Host` header |
{% endtab %}
{% endtabs %}

## Notes

* `-x` multiplies the requests by the number of extensions: identify the technology stack before choosing them.
* `-ac` (ffuf auto-calibration) filters out repetitive false-positive responses.
* Use `-q` in Gobuster when saving the output, to keep the banner out of it.
