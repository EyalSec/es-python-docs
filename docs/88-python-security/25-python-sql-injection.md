# SQL injection in Python

SQL injection happens when text from outside your program becomes part of a SQL statement and changes what the statement does. This page explains how it shows up in Django, Flask, FastAPI and plain DB-API code, how to find it, how to prove whether one is exploitable, and how es-python reports and blocks it while your application runs.

## How SQL injection happens in Python {#how}

The safe form passes values as parameters; the unsafe form builds the statement as text.

```python
# safe: the driver sends the value separately from the statement
cur.execute("SELECT * FROM users WHERE name = %s", (name,))

# unsafe: the value becomes part of the statement
cur.execute(f"SELECT * FROM users WHERE name = '{name}'")
```

ORMs protect most queries, but `raw()`, `extra()`, `RawSQL`, `text()`, string-built `ORDER BY` columns, and JSON or key lookups built from request data are where real Django, SQLAlchemy and Flask applications go wrong. Flaws also live inside frameworks: es-python surfaced the flows behind two SQL injection flaws in Django itself, CVE-2024-42005 and CVE-2025-57833, which Django's security team fixed.

## Finding SQL injection {#find}

Code review and static analysis tools such as Bandit and Semgrep are good at pointing to lines that look risky. es-python adds the answer to the question they leave open: did outside data actually reach this query, and could it change it?

Run your application, your test suite or a scanner against it under es-python. Whenever untrusted data reaches a query, you get an event with the full statement, the part that came from outside, where it came from (for example the HTTP request) and the call path. This works the same in Django, Flask, FastAPI, Starlette, Tornado, Pyramid, aiohttp, Sanic, Celery workers and plain scripts, and through every common database driver.

## Proving whether it is exploitable {#prove}

Each event answers **Can it be exploited?**:

- **Proven safe** when every value on that path reaches the query as a parameter or is encoded so no input can change the statement;
- **Changed by this request** when the value in this request changed the structure of the statement, which is a confirmed SQL injection;
- **Treat as exploitable** when no proof covers every input on that path.

A parameterized query is recognised as safe and set aside, so the list you work from is the list of real problems. See [Event detail](https://eyalsec.com/docs/event-detail#exploitable).

## Stopping SQL injection at runtime {#stop}

While you fix the code, you can stop the attack. Add a Raise rule for the query operation, or press **Block this operation** on the event, and es-python stops that query before it reaches the database: your program gets a `RuntimeError` instead of running the attacker's statement. Everything else keeps running. See [Report and Raise](https://eyalsec.com/docs/report-and-raise).

## Fixing it {#fix}

Pass values as parameters, use the ORM's query API instead of raw text, and allow-list identifiers such as column names for `ORDER BY`. Then run the same request again under es-python: the event's answer moves to **Proven safe**.
