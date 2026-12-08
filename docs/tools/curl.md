---
description: HTTP requests from the command line.
icon: globe
---

# cURL

## HTTP requests

{% tabs %}
{% tab title="Basics" %}
| Command | Description |
| --- | --- |
| `curl -h` | Help |
| `curl http://<TARGET>/` | GET request |
| `curl 'http://<TARGET>/search.php?q=x'` | GET with query parameters |
| `curl -s -O http://<TARGET>/<FILE>` | Download a file silently |
| `curl -v http://<TARGET>/` | Full request and response details |
| `curl -I https://<TARGET>/` | Headers only (HEAD request) |
| `curl -i https://<TARGET>/` | Response headers and body |
| `curl -k https://<TARGET>/` | Skip TLS certificate validation |
{% endtab %}

{% tab title="Headers & Auth" %}
| Command | Description |
| --- | --- |
| `curl https://<TARGET>/ -A 'Mozilla/5.0'` | Set the User-Agent |
| `curl -u <USER>:<PASS> http://<TARGET>/` | HTTP Basic authentication |
| `curl http://<USER>:<PASS>@<TARGET>/` | Basic authentication in the URL |
| `curl -H 'Authorization: Basic <BASE64>' http://<TARGET>/` | Set a custom header |
| `curl -b 'PHPSESSID=<ID>' http://<TARGET>/` | Send a cookie |
{% endtab %}

{% tab title="POST" %}
| Command | Description |
| --- | --- |
| `curl -X POST -d 'user=<USER>&pass=<PASS>' http://<TARGET>/` | Send form data |
| `curl -X POST -d '{"q":"x"}' -H 'Content-Type: application/json' http://<TARGET>/` | Send JSON |
{% endtab %}

{% tab title="API" %}
| Command | Description |
| --- | --- |
| `curl http://<TARGET>/api.php/city/london` | Read one item |
| `curl -s http://<TARGET>/api.php/city/ \| jq` | Read all items, pretty-printed |
| `curl -X POST http://<TARGET>/api.php/city/ -d '{"name":"x"}' -H 'Content-Type: application/json'` | Create |
| `curl -X PUT http://<TARGET>/api.php/city/london -d '{"name":"y"}' -H 'Content-Type: application/json'` | Update |
| `curl -X DELETE http://<TARGET>/api.php/city/y` | Delete |
{% endtab %}
{% endtabs %}

{% hint style="warning" %}
`-k` is fine against lab or self-signed certificates. Do not use it when certificate validation is part of what you are testing.
{% endhint %}
