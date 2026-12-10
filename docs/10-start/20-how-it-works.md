# How EyalSec works

es-python is RASP and IAST for Python, and this page explains the four ideas behind it and es-python: untrusted data, sources, sinks and events. It also covers the two things EyalSec can do when it finds one, report it or block it.

![How EyalSec watches untrusted data flow from a source, through your code, to a risky sink, and splits into Report or Report and Raise.](../img/concept-flow.svg)

## Untrusted data (taint) {#taint}

Untrusted data is any data your program got from the outside world, where someone else could have chosen what it says. EyalSec also calls it tainted data, or taint. A request body, a file an attacker could have written, and an environment variable are all examples.

EyalSec marks that data when it enters your program and keeps following it as the program copies it, joins it with other text, slices it or passes it to other functions. If a piece of untrusted data ends up inside a shell command, the command is tainted too, even though no single line of your code looks wrong.

Most real attacks work this way: data an attacker controls travels through code that trusts it, and ends up being run, opened or queried.

## Sources {#source}

A source is a place where untrusted data enters your program. Each source is a separate switch, so you decide what EyalSec treats as untrusted. A machine you add starts with network input (**socket**) and file reads (**file**) on, and every other source off.

For es-python the sources include:

- **Network sockets**: data your program receives over the network.
- **Files**: data read from files.
- **Standard input**: text typed in or piped to your program.
- **Environment variables** and **command-line arguments**.
- **Foreign files**: files on disk that another user could have changed, both data your program reads from them and Python code it loads from them.

What each source watches, and how to switch it on, is on [Taint sources](../40-detection/20-taint-sources.md). You switch sources on in the [Configure](../40-detection/10-configure.md) window.

## Sinks {#sink}

A sink is a risky action where untrusted data can do harm. Running a system command, evaluating code, opening a file path, sending a database query, loading a module and fetching a URL are all sinks.

A sink is not a bug on its own: programs run commands and open files all the time. It becomes a finding when the value reaching the sink contains untrusted data. The example below is safe with a fixed command and dangerous when part of the command came from a request:

```python
import os
name = request.args["name"]      # untrusted: it came from the network
os.system("convert " + name)     # sink: runs a shell command
```

Each kind of sink is a class of attack, and each class has its own page: [SQL injection](https://eyalsec.com/vulnerabilities/sql-injection), [command injection](https://eyalsec.com/vulnerabilities/command-injection), [code injection](https://eyalsec.com/vulnerabilities/code-injection), [insecure deserialization](https://eyalsec.com/vulnerabilities/insecure-deserialization), [path traversal](https://eyalsec.com/vulnerabilities/path-traversal) and [server-side request forgery (SSRF)](https://eyalsec.com/vulnerabilities/ssrf).

## Events {#event}

An event is what EyalSec records when untrusted data reaches a sink. It says which sink was reached, where in your code, what the value looked like, and where the untrusted part came from.

When the same thing happens again, EyalSec does not add a new row. It raises the **count** on the existing event, so a busy program gives you a short list of distinct problems rather than thousands of copies. What counts as "the same" is up to you; see [Unique event](../40-detection/60-unique-event.md).

Events appear on the [Events](../50-events/10-events.md) page, each with a [severity](../50-events/10-events.md#severity) so you can see what to look at first. Opening one shows the full detail; see [Event detail](../50-events/20-event-detail.md).

## Report, or report and raise {#report-or-raise}

When untrusted data reaches a sink, EyalSec can either record it and let the program carry on, or record it and stop the action before it runs. You choose, per machine and per kind of event.

- **Report** records the event on your dashboard. Your program keeps running exactly as it would without EyalSec. This is what happens by default once a source is on.
- **Report and Raise** records the event and blocks the action: the program gets an error at that line instead of running the command or query. An attack fails instead of only being logged.

Report and Raise has to be enabled on your account first. See [Report and Raise](../40-detection/50-report-and-raise.md) for how it works and how to switch it on, and [Plans](../20-account/90-plans.md#raise-gate) for getting it enabled.

## Putting it together {#together}

A typical setup follows the same path as the picture at the top of this page.

1. You install es-python on a machine and run your program through it.
2. You switch on the sources you care about, for example the network.
3. A request arrives and its data flows through your code into a shell command.
4. EyalSec sees untrusted data at the sink and sends an event to your dashboard (and blocks the command, if you chose Report and Raise).
5. You open the event, see where the data came from and which line used it, and fix the code or add a [rule](../40-detection/40-rules.md) if the flow is expected.

The [Quick start](30-quick-start.md) walks through these steps on a real machine.
