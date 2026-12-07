# Python deserialization and eval

Some Python calls turn data into running code: `pickle.loads`, unsafe YAML loading, `eval`, `exec`, and templates rendered from text a user supplied. When outside data reaches one of them, the attacker gets remote code execution. This page explains each and how es-python finds and blocks them.

## Unsafe deserialization {#deserialization}

`pickle` and `yaml.load` with an unsafe loader can run code while they rebuild an object. A pickle from a cookie, a cache, a queue message or an upload is enough.

```python
data = pickle.loads(base64.b64decode(request.cookies["session"]))   # runs attacker code
```

es-python reports when untrusted data reaches a deserializer, with where it came from and the call path, and in Report and Raise mode it stops the call before the object is built. Fix it by using JSON or another data-only format, `yaml.safe_load`, or by signing what you deserialize.

## eval, exec and code injection {#eval}

`eval`, `exec` and code loaded from outside data let an attacker run their own Python. es-python reports any of them reached by untrusted data and can stop them. It also reports Python code loaded from files that another user on the machine could have changed.

## Server-side template injection {#ssti}

Rendering a template whose text came from a user (rather than passing the user's text as a value) lets them run code through the template engine. es-python reports templates built from untrusted data.

## XML, YAML and other parsers {#parsers}

es-python covers the operations that turn text into actions across the libraries applications use, and groups them under **Code execution**, **Unsafe deserialization**, **Code injection** and **Template injection** on the dashboard so you can review or block a whole kind at once. See [Rules](https://eyalsec.com/docs/rules).

## Blocking it while you fix it {#block}

The ready-made [Block remote code execution](https://eyalsec.com/docs/rule-templates#block-network-rce) template stops commands, code evaluation and unsafe deserialization reached by network data. For services that act on a language model's answer, [Block LLM and AI agent abuse](https://eyalsec.com/docs/rule-templates#block-llm) also covers unsafe YAML loading and server-side templates.
