# Python RASP comparison 2026: Aikido Zen, Datadog App and API Protection, Contrast Protect, PyRASP and es-python

es-python by EyalSec is runtime application self-protection (RASP) for Python: you start your app with `es-python` instead of `python`, and it reports or blocks untrusted data that reaches a SQL query, shell command, deserializer, file path or outbound request. This page puts it side by side with Aikido Zen, Datadog App and API Protection, Contrast Protect and PyRASP, with every fact about the other four taken from their own documentation. es-python runs Python 3.9 to 3.14 and covers web apps, workers, scripts and AI agents with the same start command.

**Short answer:** we compared five runtime application self-protection (RASP) products that document Python support in 2026: es-python (EyalSec), Aikido Zen, Datadog App and API Protection, Contrast Protect and PyRASP. All five cover Django, Flask and FastAPI, and all five can block. They differ in three ways: how you add them (a start command, a wrapper command, or lines in your code), which Python versions they support, and what they check. es-python, Datadog and Contrast start from the command line with no code change; Aikido Zen and PyRASP are added in the application. es-python runs Python 3.9 to 3.14 and covers any Python process, web or not.

We are EyalSec and we make es-python, so read this as a vendor's comparison. Every fact about another product comes from that product's own documentation, package page or repository, checked on 22 December 2026 and linked at the end.

## Python RASP tools: frameworks, versions, install and blocking

| | es-python (EyalSec) | Aikido Zen | Datadog App and API Protection | Contrast (Python agent) | PyRASP |
|---|---|---|---|---|---|
| **Python versions** | 3.9 to 3.14 | 3.8 to 3.15 | 3.9 and later (`ddtrace` 4.x) | 3.11 to 3.15 | 3.10 and later |
| **Django, Flask, FastAPI** | Yes | Yes | Yes | Yes | Yes |
| **Other frameworks listed** | Starlette, Tornado, aiohttp, Pyramid, Bottle, and any other, because it does not depend on the framework | Starlette, Quart, Odoo | Tornado, aiohttp | Starlette, Quart, aiohttp, Pyramid, Bottle, Django REST Framework | aiohttp, generic WSGI and ASGI |
| **Outside a web app** | Celery, RQ and Dramatiq workers, scripts, CLIs, tests, AI agents | Not covered in the pages we checked | AWS Lambda is on its compatibility page | Not covered in the pages we checked | Azure and Google Cloud functions, MCP servers |
| **Install** | One-line installer from the dashboard ([Quick start](https://eyalsec.com/docs/quick-start)) | `pip install aikido_zen` | `pip install ddtrace` | `pip install -U contrast-agent` | `pip install pyrasp` |
| **Turn it on** | Start with `es-python` instead of `python` | Two lines at the top of the entry file | `DD_APPSEC_ENABLED=true` and `ddtrace-run` | A configuration file and `contrast-python-run` | A class or middleware in the app, with a configuration file |
| **Starts in** | Report mode | Detect and report | Blocking is set per rule | Blocking is optional | Set per check |
| **How you block** | A Raise rule per operation | `AIKIDO_BLOCK=true` | Set the In-App WAF and Exploit Prevention rules to blocking | Protect | Check value `1` (block) or `2` (block and blacklist the address) |
| **License** | Commercial | AGPL or commercial | Commercial platform | Commercial platform | CC BY-NC-SA 4.0 |

## What does each Python RASP check?

- **es-python** follows outside data through your code and its libraries, and checks it at the operation that uses it: SQL, NoSQL, command and code injection, insecure deserialization, path traversal, SSRF, template injection, XXE, LDAP and header injection.
- **Aikido Zen** lists SQL and NoSQL injection, command injection, path traversal, SSRF and attack wave detection.
- **Datadog** pairs HTTP request monitoring and blocking with Exploit Prevention, which lists SQL injection, command injection, SSRF and local file inclusion for Python.
- **Contrast** says its agent "finds vulnerabilities, detects and optionally blocks attacks", and lists Assess, Protect, Observe and CVE Shield.
- **PyRASP** says it uses no signatures and relies on "decoys, thresholds, system and application internals as well as machine learning". Its checks include SQL injection, XSS, command injection, path, flood and brute force.

## How do you install each one on a Django or Flask app?

**es-python.** Run the one-line installer from your dashboard (see the [Quick start](https://eyalsec.com/docs/quick-start)), then change the start command:

```bash
es-python manage.py runserver
es-python -m gunicorn project.wsgi
es-python -m uvicorn main:app
```

**Aikido Zen.** Add this above every other import in `manage.py` or `app.py`, and set `AIKIDO_TOKEN`:

```python
import aikido_zen
aikido_zen.protect()
```

**Datadog.** Set the service variables and wrap the start command:

```bash
export DD_APPSEC_ENABLED=true
export DD_SERVICE=<YOUR_SERVICE_NAME>
export DD_ENV=<YOUR_ENVIRONMENT>
ddtrace-run python app.py
```

**Contrast.** Configure the agent, then use its runner:

```bash
contrast-python-run -- python manage.py runserver
```

**PyRASP.** In Flask, create it after your routes are declared. In Django, add `pyrasp.djangorasp.DjangoRASP` to `MIDDLEWARE`.

```python
from pyrasp.flaskrasp import FlaskRASP
FlaskRASP(app, conf='rasp.json')
```

## Which question should decide it?

1. **What do you run?** List your Python minor versions, frameworks and servers, and cross out what the table rules out. A Python 3.9 service and a Python 3.13 service can have different shortlists.
2. **Is it all web traffic?** Queue workers, cron scripts and agents handle outside data too. es-python covers them with the same start command.
3. **Can you change the code?** If the app belongs to another team, a start command is easier to agree on than a new import.
4. **Can you watch first?** Run on real traffic without blocking, read what it reports, then block one operation at a time.
5. **What does a finding show?** Ask to see the value, where it came from, the operation it reached and the stack trace.

## How do you test a Python RASP fairly?

Use one service and matched pairs: a string-built SQL query and its parameterized twin, `subprocess` with `shell=True` and with an argument list, a file path with and without a base-directory check. Send the same requests to each tool. Record which unsafe cases it reported, which safe ones it left alone, what the response looked like when it blocked, and the latency on your own traffic.

In es-python, a parameterized query does not fire, because the check runs on the statement the driver sends. A blocked operation raises a `RuntimeError` at that line, so one request gets an error and the service keeps running.

## Where es-python fits

We build es-python to be the best Python security product, and this is the case for it: one start command for web apps, workers and scripts, the data followed all the way to the operation, and evidence on each event. Report mode changes nothing in your program, so you can check that on your own service first.

## Sources, checked 22 December 2026

- Aikido Zen: [aikido_zen on PyPI](https://pypi.org/project/aikido_zen/) (1.3.0), [firewall-python on GitHub](https://github.com/AikidoSec/firewall-python) and its [Django](https://github.com/AikidoSec/firewall-python/blob/main/docs/django.md) and [Flask](https://github.com/AikidoSec/firewall-python/blob/main/docs/flask.md) guides
- Datadog: [Python compatibility](https://docs.datadoghq.com/security/application_security/setup/compatibility/python/), [Linux setup](https://docs.datadoghq.com/security/application_security/setup/python/linux/), [Exploit Prevention](https://docs.datadoghq.com/security/application_security/exploit-prevention/)
- Contrast: [Python agent](https://docs.contrastsecurity.com/en/python-agent.html), [supported technologies](https://docs.contrastsecurity.com/en/python-supported-technologies.html), [install with PyPI](https://docs.contrastsecurity.com/en/install-python-with-pypi.html), [Contrast Runner](https://docs.contrastsecurity.com/en/contrast-runner.html)
- PyRASP: [pyrasp on PyPI](https://pypi.org/project/pyrasp/) (0.10.2), [Flask setup](https://paracyberbellum.gitbook.io/pyrasp/2.-run/2.1-flask.md), [Django setup](https://paracyberbellum.gitbook.io/pyrasp/2.-run/2.3-django.md), [parameters](https://paracyberbellum.gitbook.io/pyrasp/3.-configuration/3.1-parameters.md)
- es-python: [compatibility](https://eyalsec.com/docs/es-python-compatibility), [Report and Raise](https://eyalsec.com/docs/report-and-raise)

Is something here out of date? Write to [support@eyalsec.com](mailto:support@eyalsec.com) and we will correct it.

## Related guides

- [Best Python security tools in 2026](best-python-security-tools-2026.md)
- [Evidence you can check](evidence.md)
- [Python security tools list](https://eyalsec.com/docs/python-security-tools) and the full [EyalSec guide](https://eyalsec.com/docs)
