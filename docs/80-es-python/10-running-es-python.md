# Running es-python

es-python is real-time protection (RASP and IAST) for Python: it runs your Django, Flask or FastAPI application, worker, script or test suite unchanged and reports or blocks SQL injection, command injection, insecure deserialization, path traversal and SSRF at the operation. This page shows how to run your programs under it once a machine is installed, where it lives on disk, how Python versions sit side by side, and what to do when the command is not found.

## What es-python is {#what-it-is}

es-python is the EyalSec Python runtime: a security-instrumented Python that you run your code with instead of your regular `python`. It behaves like the Python of the same version (same language, same standard library, same packages) and also watches for [untrusted data](../95-help/10-glossary.md#taint) reaching a risky operation, which it reports to your dashboard as an [event](../95-help/10-glossary.md#event).

You do not change your code. You only change the command that starts it.

## Run your code {#run}

Once the [installer](../30-machines/30-install.md) has finished, swap `python` for `es-python` wherever you start a program.

```bash
es-python app.py
es-python -m pytest
es-python -m flask run
es-python -c 'print("hello")'
```

Every option your regular Python accepts works the same way. EyalSec adds a few of its own, listed on [es-python command line](20-es-python-cli.md).

To use es-python inside a virtual environment, create the environment with es-python itself:

```bash
es-python -m venv .venv
. .venv/bin/activate
python app.py        # inside the venv, "python" is es-python
```

Nothing is reported unless at least one [source](../95-help/10-glossary.md#source) is on. A machine you add starts with **socket** and **file** on; every other source is off until you switch it on. Turn sources on in the [Configure](../40-detection/10-configure.md) modal, or for a single run with a [command-line flag](20-es-python-cli.md#flags).

## Settings from the dashboard {#settings}

Each time es-python starts, it asks EyalSec for this machine's current settings (sources, rules, what to send with each event) and waits up to about two seconds for the answer. While the program runs, it checks again about every 30 seconds.

What that means in practice:

| You change | It applies to |
|------------|---------------|
| A [rule](../40-detection/40-rules.md) (Show, Hide, Don't send, Raise) | the running program, within about 30 seconds |
| A [taint source](../40-detection/20-taint-sources.md) | the next program you start; a running program keeps the sources it started with |
| What is [sent with each event](../40-detection/30-event-context.md) | the next program you start |

If EyalSec cannot be reached at startup, es-python runs with the settings it received last time. See [When changes reach the machine](../40-detection/10-configure.md#when-it-applies) for the full picture.

## Where it is installed {#where-installed}

The installer puts everything in your home directory, so it needs no administrator rights and does not touch the Python that came with your system.

| Path | What it is |
|------|------------|
| `~/.local/bin/es-python` | the command you run |
| `~/.local/bin/es-python3.X` | the same, pinned to one Python version (for example `es-python3.13`) |
| `~/.local/bin/eyalsec` | a small [helper command](40-on-machine.md#helper) |
| `~/opt/eyalsec/` | the runtime for Python 3.13 |
| `~/opt/eyalsec3.X/` | the runtime for any other version (for example `~/opt/eyalsec3.12`) |
| `~/.eyalsec/` | the [on-machine manual and build records](40-on-machine.md) |

Your regular `python` and `python3` are left exactly as they were. To go back to normal Python, just run `python`.

## Python versions {#versions}

Each machine runs the Python version you picked when you [added it](../30-machines/20-add-machine.md#python-version), one of 3.9, 3.10, 3.11, 3.12, 3.13 and 3.14. es-python matches that version exactly, so a program that runs under your `python3.12` runs under an es-python 3.12.

You can install more than one version on the same computer, one machine each. They live side by side:

- `es-python3.12`, `es-python3.13`, and so on, always run that version.
- Plain `es-python` runs the version that was **installed most recently**.

Run `es-python -V` to see which version plain `es-python` is, and [`eyalsec info`](40-on-machine.md#info) to list every build installed for your user.

## PATH and "command not found" {#not-found}

The installer adds `~/.local/bin` to your `PATH` in your shell's startup file (`~/.bashrc`, `~/.zshrc`, or a fish `conf.d` file). A shell that was already open before the install does not read that file again, so it may not find `es-python` yet.

If you see `es-python: command not found`:

1. Open a new terminal, or run `exec $SHELL` in the current one.
2. Check the command exists: `ls ~/.local/bin/es-python`. If it does not, the install did not finish; see [Troubleshooting the install](../30-machines/30-install.md#troubleshooting).
3. Check `~/.local/bin` is on your `PATH`: `echo $PATH`. If it is not (for example, your shell reads a startup file the installer did not know about), add this line to that file:

   ```bash
   export PATH="$HOME/.local/bin:$PATH"
   ```

4. Programs started by cron, systemd or another service manager do not read your shell's startup files. Call es-python by its full path there, for example `/home/you/.local/bin/es-python app.py`.

Also make sure you are the same user that ran the installer: es-python is installed for that user only.

## Which machine is this? {#which-machine}

A computer can hold installs for more than one machine. To see which account and machine plain `es-python` reports to, run:

```bash
es-python --name
```

It prints the account name and the [machine name](../30-machines/10-machines.md) as they appear on the dashboard, then exits without running anything.

## Speed {#speed}

You set the speed by choosing sources. With few sources on, most programs run close to their regular speed; each extra source does more tracking, and **file** on a program that reads many files does the most. Measure your own workload before turning everything on in production.

## Reinstalling and updating {#update}

To take a newer build, reinstall the machine from the dashboard; see [Reinstall](../30-machines/50-manage-machines.md#reinstall). After a reinstall, restart any program that is still running under the old copy: it holds a credential that no longer works, and the machine row shows [old copy running](../30-machines/10-machines.md#old-copy) until it stops.
