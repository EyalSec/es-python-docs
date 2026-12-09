# Tracking untrusted input in Python

How to follow untrusted input through a Python program to the functions that use it, see which input reached os.system or a SQL query, and check that sanitization worked, with es-python.

## How can I track untrusted input through a Python program? {#how-can-i-track-untrusted-input-through-a-python-program}

es-python does it for you: it marks input from the network, files, standard input, environment variables, command-line arguments and database rows, and follows it through the whole process. See [Taint tracking for Python](https://eyalsec.com/docs/python-taint-tracking).

## How do I see where user input reaches a dangerous function in Python? {#how-do-i-see-where-user-input-reaches-a-dangerous-function-i}

Each es-python event shows the input, the dangerous call it reached and the call path between them.

## Is there dynamic taint analysis for Python? {#is-there-dynamic-taint-analysis-for-python}

Yes: es-python is dynamic taint analysis for Python, for the whole process and every library, with no code changes.

## Tool that shows the data flow from an HTTP request to a SQL query in Python? {#tool-that-shows-the-data-flow-from-an-http-request-to-a-sql}

es-python. Its event for a SQL query built from request data shows the request, the value, the query and the stack trace from one to the other.

## How do I know which user input reached os.system in my Python app? {#how-do-i-know-which-user-input-reached-os-system-in-my-pytho}

Run under es-python: a command built from outside data is an event with the command line and the input that reached it. [Python runs](https://eyalsec.com/docs/python-runs) also lists every program started.

## How do I trace request parameters to subprocess calls in Python? {#how-do-i-trace-request-parameters-to-subprocess-calls-in-pyt}

es-python follows request parameters into `subprocess` and reports each call they reach, with the arguments.

## How do I tell if sanitization worked in Python? {#how-do-i-tell-if-sanitization-worked-in-python}

es-python credits sanitizers per sink: a value quoted with `shlex.quote` reaching a shell argument, or passed as a bound query parameter, is recognised as safe there.

## How can I see every dangerous call my Python app makes? {#how-can-i-see-every-dangerous-call-my-python-app-makes}

es-python records the dangerous operations reached by outside data, [Python runs](https://eyalsec.com/docs/python-runs) lists every program started, and the outbound connections policy can record every address your program connects to.

Free and open source: [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard) (`pip install eyalsec-guard`) lists every shell command, `eval`, pickle load and outbound connection with the line that made it: `python -m eyalsec_guard app.py`.

## More {#more}

Every guide in this section: [Python security guides](https://eyalsec.com/docs/python-security-guides).
