# Event detail

Clicking an event opens it in place and shows the full story: what happened, why it matters, what to do, and the evidence behind it. This page goes through every block you can see there.

## Opening an event {#open}

Click a row to open it; click it again to close it. Only one row is open at a time, so opening another closes the first. The detail loads when you open the row, so it can show **Loading...** for a moment.

Blocks only appear when the event has something to put in them. An event from an older agent, or from a machine with some reporting turned off, simply shows fewer blocks. The sections below follow the order you see on an event.

On es-python each block is headed in plain words first, with the technical term beside it in smaller type: **Value when it was used** with `repr found`, for example. Both name the same thing, so use whichever you know. The link at the foot of the opened row, **What do these terms mean?**, opens the [glossary](../95-help/10-glossary.md).

## What this means {#what-this-means}

The first block explains the event in plain words, under a **Severity** badge that matches the row. It has three parts: **What happened**, **Why this is risky** and **What to do**. Read it first; everything below it is the evidence.

### What happened, and the sink label {#where}

**What happened** is one sentence naming where the data came from and what the program did with it. On es-python it starts with the Python call that ran, so you can search your code for it, for example "`os.system()`: Data that came in over the network was used to run a command on the operating system."

The short label on the row (for example `os system`) is the event's sink label. When several calls share one check (for example `path traversal`), the sentence lists all of them, because the event does not say which one ran.

### The flow picture {#flow}

Under the sentence, a small diagram shows the flow: a **Source** circle (where the data came from, with the file name when it was a file), an arrow for the **Tainted value**, and a **Sink** circle naming the call. If the value passed through a sanitizing call on the way, the arrow says "via" and names it. The arrow and sink take the event's severity colour.

### Why this is risky: the impact sentence {#impact}

**Why this is risky** says who could exploit the flow and what they would gain. On es-python it is one sentence of the form "An attacker *who can reach this source* may use *this kind of flaw* to *do this*", for example "An attacker who can send data to this program over the network may use this command injection to run operating-system commands on the machine, as the user this program runs as."

When the source is trusted (a file only its owner can write, the program's own command line, a fuzzing harness), the sentence says so and explains why the event is rated low or Info. When the value provably did not get through (for example it reached the database as a query parameter), it says what the attacker **cannot** do.

### What to do {#fix}

**What to do** is the concrete next step: the safe API to use, the check to add, or "Nothing to change" when the flow is harmless. For a file that other users can write, it tells you to tighten the file's permissions as well as fix the code.

### Findings that are not a flow {#posture}


## Was it made safe? {#made-safe}

The **Was it made safe?** block (es-python, technical term `sanitization`) answers whether your program cleaned the value before using it, in one of four ways:

| Answer | Meaning |
|--------|---------|
| **Yes** | EyalSec showed the value could not cause harm where it was used. The event is [suppressed](50-suppressed-events.md): hidden from **Live only**, still stored. |
| **Only partly** | The value was cleaned, but in a way that is safe only in some situations, so the event stays visible. Its severity may be lowered by one level. |
| **No** | Nothing made the value safe before it was used, or it was cleaned and then the original was put back. |
| **Not checked** | EyalSec has no safety rule for this kind of operation (a regular expression, for example), or the event was recorded before EyalSec checked for it. |

Under the answer, in smaller type, is the exact reason EyalSec recorded, such as "Not an injection: the tainted value contains no PATH metacharacter."

## Command line {#command-line}

The **Command line** block (es-python) shows how the program that produced the event was started, for example `es-python app.py --port 8080`, with how many of the event's occurrences came from it and when it last did. One event collects every program that reached the same finding, so the heading can read **Command lines (3 runs)** and list several.

It appears only when the machine sends command lines (see [Sent with each event](../40-detection/30-event-context.md#command-line)). Values that look like passwords, tokens or keys are replaced with `[masked]`.

Each entry has up to two buttons:

- **Only this run** narrows the list to the one program invocation it came from. It is missing for events from agents that do not report run ids.
- **All runs of this command** narrows the list to every invocation with exactly this command line.

Both work by setting a condition in [Advanced search](40-advanced-search.md#conditions); see [Runs](80-runs.md).

### Environment {#environment}

When the machine also sends its environment, each command line has an **Environment (N variables)** section underneath. Click it to expand the program's environment variables. Values that look like secrets are shown as `[masked]`. See [Sent with each event](../40-detection/30-event-context.md#environment).

## Web request {#web-request}

The **Web request** block (es-python) shows the web request the event happened in: the client address, the method, the path with its query string, and the host, with how many of the event's occurrences came from it. When the connection came from a proxy, the proxy's address is shown after **via**. One event collects every request that reached it, so the heading can read **Web requests (3 clients or paths)**.

It appears only for events reported while a web request was being served, with **Request on each event** on (see [Web protection](../40-detection/70-web-protection.md#request-context)). Query values whose names look like secrets are shown as `[masked]`.

**Block this client** adds the address to your account's blocked clients. Your applications refuse it once **Blocked clients** is switched on; see [Blocked clients](../40-detection/70-web-protection.md#blocked-clients).

## Code where the data came in, and where it was used {#source-code}

The **Code where the data came in** block (es-python, technical term `source code`) is a short listing of your program's own source around the line where the untrusted data first entered, and **Code where it was used** (`sink code`) is the same around the line that used it. Each names the file and line above the listing, and the line itself is highlighted.

Both appear only when the machine is set to send code (see [Sent with each event](../40-detection/30-event-context.md#source-code)), and never for events reported before that was turned on.

## Value when the data came in, and when it was used {#repr}

These two blocks show the untrusted value itself, as text. **Value when it was used** (technical term `repr found`) is the value as it was when it reached the risky operation, and **Value when the data came in** (`repr created`) is the value as it was when it entered your program and EyalSec started following it. Comparing the two shows how the program changed the data on the way. "Repr" is short for representation: the value written out as text.


## Written to {#written-to}

For an event that is a file write (es-python), the **Written to** block shows the destination path and a badge saying whether other users on the machine can read it: **Readable by other users**, **Owner only** or **Readability not recorded**. **Destination file details** expands the file's metadata. This is what the severity of a write is based on.

## File, Regex or Detail {#detail}

Some events carry one more line that pins them down: the file path for a [file operation](https://eyalsec.com/vulnerabilities/path-traversal) (**File**), the regular expression for a [regex operation](https://eyalsec.com/vulnerabilities/redos) (**Regex**), or another detail (**Detail**). It is also part of what makes two events [different events](10-events.md#repeats).

## Call path {#stack-trace}

The **Call path** (technical term `stack trace`) is the chain of function calls that were running when the event happened, innermost call last, with file names and line numbers. It tells you which code path led to the sink. On a repeated event it is the trace of the most recent occurrence, unless [Unique event](../40-detection/60-unique-event.md#stack-trace) keeps each trace as its own event.

## Where it came from {#origin}

The **Where it came from** block (technical term `origin`) describes where the untrusted data came from. For a file it shows the file's type, permissions, whether other users can write it, size, owner and last modification time; **More details** expands the rest of the file's metadata (inode, links, device and so on), and **Show raw** shows the origin exactly as the agent sent it. For network data it shows the connection.

Whether other users can write the file matters: data from a file only its owner can write is rated low, while the same flow from a file anyone can write can be serious.

## Acting on an event {#act}

To label an event, write a note, or turn it into a rule that hides it, use the [row menu](60-triage.md#row-menu). To see only events like this one, see [Filtering](30-filtering.md).
