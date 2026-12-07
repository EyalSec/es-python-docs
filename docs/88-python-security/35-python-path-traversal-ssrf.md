# Path traversal and SSRF in Python

Path traversal lets an attacker read or write files outside the folder your code meant to use; server-side request forgery (SSRF) lets them make your server call addresses it should not, such as internal services or a cloud metadata endpoint. This page explains both in Python and how es-python finds and stops them.

## Path traversal {#path-traversal}

A path traversal happens when outside data becomes part of a file path.

```python
open(os.path.join(UPLOAD_DIR, request.args["name"]))   # name = "../../etc/passwd"
```

es-python follows the request value into the path and reports the file operation it reached (opening, listing, checking or removing a file) with the final path, the untrusted part and the call path. It also covers arbitrary file read and arbitrary file write, and Python files loaded from places another user could have changed. Fix it by resolving the path and checking it stays inside the intended folder, or by mapping names to files through an allow-list.

## SSRF {#ssrf}

SSRF happens when outside data chooses where your program connects.

```python
requests.get(request.args["url"])     # url = "http://169.254.169.254/latest/meta-data/"
```

es-python reports when a URL or host from untrusted data reaches an outbound connection, through `urllib`, `requests`, `urllib3`, `httpx` or `aiohttp`. Its [Outbound connections](https://eyalsec.com/docs/outbound-connections) policy also stops it: deny `@internal` and `@metadata`, and a connection steered there by untrusted input fails with a permission error inside your program, even when a public-looking name resolves to an internal address or the address is written in an unusual form such as `0x7f000001`. Set **Every connection** with **Report only** first to see every connection your program makes, then switch to **Block**.

## AI agents and SSRF {#agents}

An AI agent with a "fetch this URL" tool is an SSRF waiting for a prompt. The same outbound policy limits where an agent's tools can connect, whatever the model was told. See [Securing Python AI agents](https://eyalsec.com/docs/secure-python-ai-agents).
