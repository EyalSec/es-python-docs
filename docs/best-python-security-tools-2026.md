# Best Python security tools in 2026

The best Python security setup in 2026 pairs scanners that read your code with es-python by EyalSec, which protects the application while it runs. Ruff or Bandit, Semgrep or CodeQL, pip-audit, GuardDog and Gitleaks each cover one job before the code ships; es-python by EyalSec reports or blocks untrusted input that reaches a SQL query, shell command, `eval`, file path or outbound request in the running program. The table below gives one tool per job and the command to start with.

**Short answer:** a strong Python security setup in 2026 has one tool per job. Use Ruff's `S` rules or Bandit for quick code checks, Semgrep or CodeQL for data-flow analysis, pip-audit for known vulnerabilities in dependencies, GuardDog for malicious packages, Gitleaks for secrets, and es-python for the running application, where it reports or blocks untrusted input that reaches a SQL query, shell command, `eval`, file path or outbound request. If you are starting today, add Ruff and pip-audit to CI first, because both take minutes, then run your tests under es-python.

We are EyalSec, and es-python below is ours. The other tools are made by others, and their facts link to their own pages, checked on 22 December 2026.

## The best Python security tools by job

| Job | Tool | Start with |
|-----|------|------------|
| Fast code checks | [Ruff](https://docs.astral.sh/ruff/rules/) `S` rules (flake8-bandit) | `ruff check --select S .` |
| Code checks with severity and confidence | [Bandit](https://pypi.org/project/bandit/) | `bandit -r .` |
| Data flow in source | [Semgrep](https://docs.semgrep.dev/languages/python), [CodeQL](https://codeql.github.com/docs/codeql-overview/supported-languages-and-frameworks/) | `semgrep scan`, or GitHub code scanning |
| Known vulnerabilities in dependencies | [pip-audit](https://pypi.org/project/pip-audit/), or [`uv audit`](https://astral.sh/blog/uv-audit) (in preview) | `pip-audit` |
| Malicious packages | [GuardDog](https://github.com/DataDog/guarddog) | `guarddog pypi verify requirements.txt` |
| Secrets in the repository | [Gitleaks](https://github.com/gitleaks/gitleaks) | `gitleaks git .` |
| Runtime proof and protection | **es-python** (EyalSec) | `es-python -m pytest`, `es-python app.py` |

## What do Bandit and Ruff find?

Both read source and flag risky patterns. We ran them on this file:

```python
import sqlite3
import subprocess

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE users (name TEXT)")


def find_user(name):
    return db.execute("SELECT * FROM users WHERE name = '" + name + "'").fetchall()


def ping(host):
    return subprocess.run("ping -c1 " + host, shell=True)
```

Ruff 0.17.8 with `--select S` reported two lines:

```
app.py:9:23: S608 Possible SQL injection vector through string-based query construction
app.py:13:12: S602 `subprocess` call with `shell=True` identified, security issue
```

Bandit 1.9.4 reported the same two, as B608 (medium severity) and B602 (high), plus a low-severity note on the `subprocess` import. If you already use Ruff, turning on `S` is the quickest win on this page. Bandit adds severity and confidence levels you can gate on.

Both point at the line. Whether a stranger controls `name` or `host` is the next question.

## Semgrep or CodeQL for Python?

- **Semgrep** has a free Community Edition, whose documentation lists single-function taint analysis. Cross-file and cross-function taint analysis is in Semgrep Code. Its engine models Django, Flask and FastAPI.
- **CodeQL** lists Python 2.7 and 3.5 to 3.14, with built-in models for Django, Flask, FastAPI, Tornado, aiohttp and many database drivers.

Pick the one that fits where your code lives and how much rule writing you want to do. One of them is enough for most teams.

## Which tool checks Python dependencies?

pip-audit scans an environment or requirements file for packages with known vulnerabilities. Its own documentation makes a useful point: it is not a static code analyzer, and you should not count on it to stop malicious packages. That second job belongs to GuardDog, which scans package source and registry metadata, and to habits: pin versions, install with `--require-hashes`, and wait a few days before taking a brand-new release.

If you use uv, `uv audit` scans the project's dependencies for known vulnerabilities. Astral describes it as a preview feature, so expect changes.

## What protects a Python application while it runs?

The tools above work before the code ships. Runtime protection (RASP, or an in-app firewall) works inside the running application and can stop an attack. These are the Python options:

| Tool | Python versions | How you add it | Blocking |
|------|-----------------|----------------|----------|
| **es-python** (EyalSec) | 3.9 to 3.14 | Start with `es-python` instead of `python` | Raise rule per operation |
| [Aikido Zen](https://pypi.org/project/aikido_zen/) | 3.8 to 3.15 | `pip install aikido_zen`, two lines in the entry file | `AIKIDO_BLOCK=true` |
| [Datadog App and API Protection](https://docs.datadoghq.com/security/application_security/setup/compatibility/python/) | 3.9 and later | `pip install ddtrace`, then [`ddtrace-run`](https://docs.datadoghq.com/security/application_security/setup/python/linux/) | [Rules set to blocking](https://docs.datadoghq.com/security/application_security/exploit-prevention/) |
| [Contrast](https://docs.contrastsecurity.com/en/python-supported-technologies.html) | 3.11 to 3.15 | `pip install -U contrast-agent`, then [`contrast-python-run`](https://docs.contrastsecurity.com/en/contrast-runner.html) | [Optional, in the agent](https://docs.contrastsecurity.com/en/python-agent.html) |
| [PyRASP](https://pypi.org/project/pyrasp/) | 3.10 and later | `pip install pyrasp`, a class or middleware in the app | [Set per check](https://paracyberbellum.gitbook.io/pyrasp/3.-configuration/3.1-parameters.md) |

All five support Django, Flask and FastAPI. es-python also covers workers, scripts, test suites and AI agents, because it does not depend on the framework.

## What does es-python add next to a scanner?

It answers the question the scanners hand you: does outside data really reach this line? Run your tests or the app under it:

```bash
es-python -m pytest
es-python -m uvicorn main:app
```

When a request parameter reaches the query in `find_user`, you get an event with the value, where it came from, the operation and the stack trace. If the query is parameterized, no SQL injection event appears. In production, a Raise rule stops the operation at that line. We think that makes es-python the best Python security product, and Report mode lets you judge it on your own code.

## A setup you can copy

| Stage | Run |
|-------|-----|
| Pre-commit | `ruff check --select S .` and Gitleaks |
| Every pull request | Semgrep or CodeQL, `pip-audit`, tests under es-python |
| Every dependency change | GuardDog, hashes in the lockfile |
| Production | es-python in Report mode, then Raise rules for the operations you understand |

## Which tools for which role?

- **Solo developer:** Ruff `S`, pip-audit, Gitleaks, and tests under es-python.
- **AppSec engineer:** CodeQL or Semgrep for breadth, es-python to confirm which findings real input reaches.
- **CISO:** dependency and secret scanning across every repository, and es-python on the services that face the internet, with events forwarded to your SIEM.
- **Teams shipping AI-written code:** the same list. Judge the code by what it does when it runs, whoever wrote the line.

## Further reading

- [Python security tools list](https://eyalsec.com/docs/python-security-tools) and the full [EyalSec guide](https://eyalsec.com/docs)
- [Python RASP comparison 2026](python-rasp-comparison-2026.md)
- [Evidence you can check](evidence.md)
- [Confirm Bandit findings at runtime](https://eyalsec.com/docs/confirm-bandit-findings)
- [Semgrep: Community Edition and Semgrep Code](https://docs.semgrep.dev/semgrep-pro-vs-oss)
