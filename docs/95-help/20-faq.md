# FAQ

es-python is RASP and IAST for Python, made by EyalSec, and this page gives short answers to your questions about it, each with a link to the page that has the details.

## About EyalSec {#about}

Questions about what EyalSec is, what it finds, how it compares and how you buy it.

### What is EyalSec? {#what-is}

EyalSec makes es-python, a secure Python runtime that runs your code unchanged and reports or blocks untrusted data reaching a dangerous operation. See [What is EyalSec?](../10-start/10-what-is-eyalsec.md).

### What vulnerabilities does EyalSec detect? {#vulnerabilities}

EyalSec detects attacker data reaching a dangerous operation: SQL injection, command injection, code injection, deserialization, path traversal and SSRF. Not flaws without a data flow. See [How EyalSec works](../10-start/20-how-it-works.md) and the [vulnerability classes](https://eyalsec.com/vulnerabilities).

### Does EyalSec cover third-party dependencies? {#dependencies}

Yes: EyalSec checks the dangerous operation itself, so a flaw inside Django or any installed library is covered like your own code, CVE or not.

### What does an EyalSec event tell me? {#what-an-event-means}

An EyalSec event is a confirmed flow: untrusted data reached a dangerous operation, with the value, source and path. Parameterized queries never fire. See [Suppressed events](../50-events/50-suppressed-events.md) and [Rules](../40-detection/40-rules.md) for hiding flows you expect.

### How is EyalSec different from a WAF, SAST, SCA or RASP? {#compared}

EyalSec checks the operation your program performs, with the data that reached it. WAF, SAST, SCA and RASP see the request, source or packages.

### How is EyalSec priced? {#pricing}

EyalSec is priced by usage: a monthly rate per machine plus a rate per detection. There is no free tier and no trial. See the [pricing calculator](https://eyalsec.com/pricing) and [Plans and limits](../20-account/90-plans.md).

### How do I get started with EyalSec? {#start}

Book a live demo: EyalSec runs es-python on your own code with you, then sets up your account and gives you a one-line install command. [Book a live demo](https://eyalsec.com/contact), then follow the [Quick start](../10-start/30-quick-start.md).

## Getting started {#getting-started}

Questions about setting up and what EyalSec needs from you.

### Do I need to change my code to use EyalSec? {#change-code}

No: you start your application with es-python instead of python, and your code and packages run unchanged. Your regular python stays installed. See [Running es-python](../80-es-python/10-running-es-python.md).

### I registered, but the dashboard says I have no active plan. What now? {#no-plan}

Registering and verifying your email gives you a working sign-in, not a plan. Until a plan is set up you cannot add machines and your events lists stay empty. Email **sales@eyalsec.com** to book a live demo and have your plan set up; it applies the moment it is set, with nothing to reinstall. See [No plan yet](../20-account/10-register.md#no-plan).

### I installed es-python. Why is nothing reported? {#nothing-reported}

Usually because no [source](10-glossary.md#source) that your program uses is on. A machine you add watches **socket** and **file** from the start and every other source is off, and a machine whose sources were switched off reports nothing. Turn on the sources you want in the [Configure](../40-detection/10-configure.md) modal, then restart your program. If you still see nothing, work through [No events](30-troubleshooting.md#no-events).

### Which Python versions and frameworks does es-python support? {#python-versions}

es-python supports Python 3.9, 3.10, 3.11, 3.12, 3.13 and 3.14 on Linux (x86_64 and aarch64), with any framework, including Django, Flask and FastAPI. You pick the version when you [add the machine](../30-machines/20-add-machine.md#python-version), and several versions can be installed side by side; see [Python versions](../80-es-python/10-running-es-python.md#versions).

### Can I keep using my packages and virtual environments? {#packages}

Yes. es-python uses the packages you installed for your regular Python of the same version, and `es-python -m venv` creates virtual environments as usual. See [Packages and libraries](../80-es-python/30-packages.md).

### Can I put more than one machine on one computer? {#several-machines}

Yes, as long as each uses a different Python version: each installs its own `es-python3.X` command. Plain `es-python` runs the one installed last; see [Python versions](../80-es-python/10-running-es-python.md#versions).

## Using EyalSec {#using}

Questions about day-to-day behavior.

### How fast does es-python run? {#speed}

You choose what it watches: with no sources on, es-python runs at regular Python speed. Measure it on your own application. See [Speed](../80-es-python/10-running-es-python.md#speed) and [sources](10-glossary.md#source).

### What is the difference between Report and Report and Raise? {#modes}

Report records each event and lets the program keep running; Report and Raise also stops the operation with a Python RuntimeError. See [Report and Raise](../40-detection/50-report-and-raise.md).

### Will Report and Raise break my app? {#raise-break}

Only at the moment untrusted data actually reaches a risky operation. Normal traffic is unaffected; when it steps in, it raises an ordinary Python `RuntimeError`, which your code can catch like any other. A common path is to start with [Report](../40-detection/50-report-and-raise.md#report) and switch on Raise once you have reviewed what it detects; see [Report and Raise](../40-detection/50-report-and-raise.md).

### Why can't I create a Raise rule? {#raise-rule}

Raise (blocking) is enabled per plan. Without it, saving a Raise rule shows "Raise rules are not on your plan yet. Email sales@eyalsec.com to add them." Every other rule mode works on every account. Email **sales@eyalsec.com** to have it enabled; see [Raise](../20-account/90-plans.md#raise-gate).

### Does EyalSec send my source code anywhere? {#what-is-sent}

Not by default: your source code stays on the machine. Events carry the operation, the untrusted value, its origin and the stack trace. See [Sent with each event](../40-detection/30-event-context.md) and [Masking](../40-detection/30-event-context.md#masking).

### Why does one row say 250? {#count}

Repeats of the same event are counted on one row instead of filling the list, and the number is that [count](../50-events/10-events.md#count). You choose what makes two events "the same" with [Unique event](../40-detection/60-unique-event.md).

### Can I see what one run of my program did? {#one-run}

Yes. es-python tags each event with the run (one start of a program) that produced it. Pick the run on the events page to see only its events; see [Runs](../50-events/80-runs.md).

### Do dropped or hidden events use up my quota? {#quota}

Events dropped by a **Don't send** rule are never sent, so they are not stored and do not count. Hidden events (a Hide rule or a filter) are still stored. See [Event quota](../20-account/90-plans.md#event-quota) and [Rules](../40-detection/40-rules.md#mode-drop).

## Machines and updates {#machines}

Questions about keeping machines current.

### How do I update a machine to a newer build? {#update}

When a machine shows **newer build available**, reinstall it: click **Install** on its row and run the new command on the computer. The machine keeps its identity and all its events. Then restart programs that are still running the old copy; see [Reinstall](../30-machines/50-manage-machines.md#reinstall).

### How do I go back to normal Python? {#normal-python}

Run `python` as you always did. EyalSec installs alongside your Python and never replaces it. To remove EyalSec entirely, see [Uninstall](../30-machines/50-manage-machines.md#uninstall).

### Can I use AI coding assistants with es-python? {#ai}

Yes. Run `eyalsec agents-init` in a project to give Claude Code, Cursor, Codex and similar tools a short description of es-python, so they run your code with it; see [AI coding assistants](../80-es-python/40-on-machine.md#ai-assistants).

## Account {#account}

Questions about signing in and automation.

### I lost my two-factor device. How do I sign in? {#lost-2fa}

Use one of the **backup codes** you saved when you set up two-factor authentication: choose **Use a backup code instead** on the sign-in screen. Each works once. If you turned on email codes, you can have a code emailed instead. Then set up your authenticator again and make new backup codes; see [Backup codes](../20-account/60-two-factor.md#backup-codes). If you have neither, email **support@eyalsec.com**.

### How do I use the API? {#api}

Generate an [API key](../20-account/70-api-keys.md#generate) in Settings, then send it in the `X-API-Key` header of each request:

```bash
curl -H "X-API-Key: es2_EXAMPLEONLYnotarealkey" https://eyalsec.com/api/get_all_machines/
```

A full-access key can do what your account can; a read-only key can only read. See [API](../90-api/10-api.md).
