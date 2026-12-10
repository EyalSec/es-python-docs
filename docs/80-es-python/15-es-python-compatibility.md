# es-python compatibility

es-python is RASP and IAST for Python 3.9, 3.10, 3.11, 3.12, 3.13 and 3.14 on Linux (x86_64 and aarch64) and on 64-bit Windows, and runs any Python framework, server, worker or script unchanged: Django, Flask, FastAPI and the rest need no agent, middleware or code change.

## Python versions {#python-versions}

| Python | Supported |
|--------|-----------|
| 3.14 | Yes |
| 3.13 | Yes |
| 3.12 | Yes |
| 3.11 | Yes |
| 3.10 | Yes |
| 3.9 | Yes |

Each machine can carry several versions side by side, and `es-python3.12`, `es-python3.13` and so on pick one. See [Running es-python](https://eyalsec.com/docs/running-es-python).

## Operating systems and CPUs {#platforms}

| Operating system | CPU |
|------------------|-----|
| Ubuntu 24.04, 22.04 and 20.04 LTS | x86_64, aarch64 |
| Debian 13, 12 and 11 | x86_64, aarch64 |
| RHEL, Rocky Linux and AlmaLinux 9 | x86_64, aarch64 |
| Amazon Linux 2023 | x86_64, aarch64 |
| Fedora (current release) | x86_64, aarch64 |
| Windows 8.1, 10 (1607 or later), 11, Server 2016 or later | 64-bit |

Other glibc-based Linux distributions, such as Linux Mint, use the build for the release they are based on. Docker images and Kubernetes pods are covered on [Containers](https://eyalsec.com/docs/containers), and GitHub Actions and other CI on [CI](https://eyalsec.com/docs/ci).

## Frameworks and servers {#frameworks}

es-python works below the framework, so every Python framework is covered the same way. You start the program with `es-python` where you would type `python`.

| Kind | Examples | How you start it |
|------|----------|------------------|
| Web frameworks | Django, Flask, FastAPI, Starlette, Tornado, aiohttp, Pyramid, Bottle | `es-python manage.py runserver`, `es-python -m flask run` |
| WSGI and ASGI servers | Gunicorn, uWSGI, Uvicorn, Hypercorn, Daphne | `es-python -m gunicorn app:app`, `es-python -m uvicorn main:app` |
| Workers and jobs | Celery, RQ, Dramatiq, cron scripts | `es-python -m celery -A proj worker` |
| Tests | pytest, unittest | `es-python -m pytest` |
| AI apps and agents | LangChain, LlamaIndex, MCP servers, custom agents | `es-python agent.py` |
| Scripts and CLIs | anything run with `python` | `es-python script.py` |

## Databases and drivers {#databases}

SQL injection is checked on the statement text each driver really sends, so a correctly parameterized query never fires.

| Database | Drivers and APIs |
|----------|------------------|
| PostgreSQL | psycopg2, psycopg 3, asyncpg |
| MySQL and MariaDB | mysqlclient, mariadb, mysql-connector, aiomysql |
| SQLite | sqlite3 |
| Oracle | oracledb |
| ORMs | Django `raw()` and `extra()`, SQLAlchemy `text()` |
| NoSQL and others | PyMongo, Redis `eval`, Neo4j Cypher, Cassandra, ClickHouse |

The common drivers come bundled with es-python and behave like their regular releases; see [Packages](https://eyalsec.com/docs/packages).

## What it detects {#detects}

| Class | Covered |
|-------|---------|
| SQL injection | every driver above |
| Command injection | `subprocess`, `os.system`, shell metacharacters, argument injection, `PATH` tampering, Paramiko `exec_command` |
| Code injection | `eval`, `exec`, `compile`, dynamic import |
| Insecure deserialization | `pickle`, `marshal`, PyYAML unsafe loaders, jsonpickle |
| Path traversal | file paths, null bytes, zip and tar extraction escapes |
| SSRF | the address the program really connects to, after redirects and DNS |
| Template injection | Jinja2, Django templates, Mako, Tornado |
| XML, XPath and LDAP | XXE, XPath injection, LDAP filter injection |
| Headers and logs | CRLF header injection, log forging |
| Crypto and secrets | unverified JWTs, weak hashes and KDFs, timing-unsafe comparison, predictable tokens, hardcoded credentials |

Each event names where the data came from, the value, the operation it reached and the call path. In Report and Raise mode the operation is stopped at that line. See [Report and Raise](https://eyalsec.com/docs/report-and-raise).

## Blocking matrix {#blocking-matrix}

es-python works below the framework, so each vulnerability class is reported and blocked the same way in Django, Flask and FastAPI and in plain scripts and workers. **Reported** is Report mode, which every machine starts in. **Blocked** means a [Raise rule](https://eyalsec.com/docs/rules#mode-raise) stops the operation at that line with a `RuntimeError`; the ready-made [Block attacks from the internet](https://eyalsec.com/docs/rule-templates#block-internet) template holds these rules.

| Vulnerability class | Django | Flask | FastAPI | Scripts and workers |
|---------------------|--------|-------|---------|---------------------|
| SQL injection | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise |
| NoSQL, Cypher and XPath injection | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise |
| LDAP injection | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise |
| Command injection: shell commands and injected arguments | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise |
| Code injection: `eval`, `exec` | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise |
| Insecure deserialization: unsafe YAML loaders, jsonpickle | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise |
| Template injection: Jinja2, Mako, Django, Tornado | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise |
| Path traversal, zip slip and tar slip | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise |
| SSRF to an internal address | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise |
| XXE and XML entity bombs | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise |
| Cross-site scripting through `mark_safe` or `Markup` | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise |
| A JWT accepted without checking its signature | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise |
| Catastrophic regular expressions, compression bombs, deeply nested JSON | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise | Reported, blocked with Raise |

A parameterized query is never blocked. [Rule templates](https://eyalsec.com/docs/rule-templates#block) lists what each ready-made template blocks and what it reports.

The request-level checks of [web protection](https://eyalsec.com/docs/web-protection) run inside the web frameworks:

| Request-level check | Django | Flask | FastAPI |
|---------------------|--------|-------|---------|
| Rate limit per client | Reported, or refused with 429 | Reported, or refused with 429 | Reported, or refused with 429 |
| Blocked clients | Refused with 403 | Refused with 403 | Refused with 403 |
| Ambiguous requests (request smuggling) | Reported, refused with a Raise rule | Reported, refused with a Raise rule | Reported, refused with a Raise rule |
| Reflected input, open redirect, forged host name | Reported | Reported | Reported |
| Card numbers in responses, missing security headers | Reported | Reported | Reported |

## Where data comes from {#sources}

es-python follows data from the network, files, standard input, environment variables, command-line arguments, database rows and files other users can change. Network input and files read are on from the start; the rest are switched on per machine. See [Taint sources](https://eyalsec.com/docs/taint-sources).

## Next steps {#next}

[Quick start](https://eyalsec.com/docs/quick-start) installs es-python on a machine, and [Python security guides](https://eyalsec.com/docs/python-security-guides) answer the common questions about protecting Python applications.
