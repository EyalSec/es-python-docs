# Python audit hooks for security

Python audit hooks ([PEP 578](https://peps.python.org/pep-0578/), `sys.addaudithook`, Python 3.8 and later) let a program see its own risky operations as they happen: every process it starts, string it compiles as code, class a pickle loads and socket it connects. They are the standard way to watch and block those operations from inside Python.

## What are Python audit hooks? {#what}

An audit hook is a function the interpreter calls with an event name and its arguments before a sensitive operation runs: `subprocess.Popen`, `os.system`, `compile`, `exec`, `pickle.find_class`, `socket.connect`, `urllib.Request`, `open` and about a hundred more, listed in the [audit events table](https://docs.python.org/3/library/audit_events.html). Raising an exception in the hook stops the operation.

## How do I use sys.addaudithook to detect command execution? {#detect}

Add a hook that watches `subprocess.Popen` and `os.system` and logs the arguments with the calling frame.

## Can audit hooks block an attack? {#block}

Yes, an exception raised in the hook stops the operation before it runs.

## Do audit hooks tell me if the input came from an attacker? {#taint}

No. An audit hook sees the operation and its arguments, not where the data came from. es-python follows outside data from the request, file or model output to the operation and reports or blocks the flow with the value and a severity. See [taint tracking for Python](https://eyalsec.com/docs/python-taint-tracking).

## Where can I see audit hooks catch real attacks? {#examples}

The [python-security-cookbook](https://github.com/EyalSec/python-security-cookbook) has runnable vulnerable and fixed code for command injection, `eval`, pickle and five more classes, with tests.

Related guides: [Python audit events reference for security](https://eyalsec.com/docs/python-audit-events).
