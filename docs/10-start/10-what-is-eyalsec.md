# What is EyalSec?

EyalSec makes es-python, a secure Python runtime that runs your existing code unchanged, follows untrusted data through the running program, and reports or blocks it when it reaches a dangerous operation such as a SQL query, a shell command, deserialization or a file path. This page explains the idea and the three pieces you work with.

## The short version {#overview}

Because it checks the operation the program actually performs, with the data that really reached it, each finding is a flow that happened on real input, shown on the EyalSec dashboard with where the data came from and the stack trace. It covers third-party libraries such as Django the same way as your own code, and it can report a flow (Report mode) or also stop it at that operation (Report and Raise mode).

Untrusted data is data that came from outside your program, such as a network request or a file, so someone else could have chosen what it says. The two modes are explained on [Report and Raise](../40-detection/50-report-and-raise.md).

![How EyalSec watches untrusted data flow from a source, through your code, to a risky sink, and splits into Report or Report and Raise.](../img/concept-flow.svg)

Nothing in your code has to change. You run your program with `es-python` instead of `python` and it behaves exactly as before.

Two things make a finding worth your time:

- **It sees the real operation.** EyalSec looks at the command, query or file path your program actually uses, at the moment it uses it, not at a copy of the traffic on the way in. There is nothing in between for an attacker to encode around.
- **It is evidence, not a guess.** Every event is a flow that really happened on real input, with the path from where the data came in to where it was used.

The ideas behind this (untrusted data, sources, sinks and events) are explained in plain words in [How EyalSec works](20-how-it-works.md).

## The three pieces {#three-pieces}

You work with EyalSec through three parts that fit together: the agents on your machines, the web dashboard, and the API.

### Agents {#agents}

An agent is the EyalSec product that runs your code and watches it. es-python, for example, is the EyalSec Python runtime: you install it on each machine where your Python code runs, and it sends what it finds to your dashboard.

### The dashboard {#dashboard}

The dashboard is the website where you sign in, add machines, watch events arrive, cut noise with filters and change how each machine behaves. Start with the [Quick start](30-quick-start.md), or read about the [Dashboard page](../70-overview/10-dashboard.md).

### The API {#api}

The API is a JSON interface that does what the dashboard does, so you can automate EyalSec or pull events into your own tools. You call it with an [API key](../20-account/70-api-keys.md). See the [API overview](../90-api/10-api.md).

## Where to go next {#next}

If you are new, these pages take you from nothing to your first event.

1. [How EyalSec works](20-how-it-works.md): the four ideas you need.
2. [Quick start](30-quick-start.md): create an account, add a machine, see an event.
3. [Glossary](../95-help/10-glossary.md): every term in one place.

If you get stuck, see [Troubleshooting](../95-help/30-troubleshooting.md) or [Getting help](../95-help/40-help.md).
