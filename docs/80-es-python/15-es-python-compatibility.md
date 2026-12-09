# es-python compatibility

es-python supports Python 3.9, 3.10, 3.11, 3.12, 3.13 and 3.14 on Linux (x86_64 and aarch64) and on 64-bit Windows, and runs any Python framework, server, worker or script unchanged: Django, Flask, FastAPI and the rest need no agent, middleware or code change.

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

## Where data comes from {#sources}

es-python follows data from the network, files, standard input, environment variables, command-line arguments, database rows and files other users can change. Network input and files read are on from the start; the rest are switched on per machine. See [Taint sources](https://eyalsec.com/docs/taint-sources).

## Next steps {#next}

[Quick start](https://eyalsec.com/docs/quick-start) installs es-python on a machine, and [Python security guides](https://eyalsec.com/docs/python-security-guides) answer the common questions about protecting Python applications.
