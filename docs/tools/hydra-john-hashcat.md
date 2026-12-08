---
description: Online and offline password attacks.
icon: key
---

# Hydra, John & Hashcat

## Password attacks

{% tabs %}
{% tab title="Hydra (online)" %}
| Command | Description |
| --- | --- |
| `hydra -l <USER> -P <WORDLIST> <TARGET> <PROTOCOL>` | Brute force a live service with a known username |

{% hint style="warning" %}
Online attacks are noisy and can lock accounts: check the lockout policy before a long run.
{% endhint %}
{% endtab %}

{% tab title="John (offline)" %}
| Command | Description |
| --- | --- |
| `john <HASH_FILE> --wordlist=/usr/share/wordlists/rockyou.txt` | Dictionary attack on a hash file |
| `ssh2john id_rsa > id_rsa.hash` | Convert a password-protected SSH key |
| `john id_rsa.hash --wordlist=/usr/share/wordlists/rockyou.txt` | Crack the converted key |
{% endtab %}

{% tab title="Hashcat (offline)" %}
| Command | Description |
| --- | --- |
| `hashcat -a 0 -m 16500 <JWT> jwt.secrets.list` | Dictionary attack on a JWT HMAC secret |

{% hint style="info" %}
`-m` selects the hash mode. A wrong mode can finish without cracking anything: confirm the hash type first.
{% endhint %}
{% endtab %}
{% endtabs %}
