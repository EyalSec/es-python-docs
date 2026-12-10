# On the machine

es-python is RASP and IAST for Python, and its installer leaves more on your computer than the runtime: the on-machine manual, the build records, the eyalsec helper command, and a context file for AI coding assistants.

## The EyalSec home folder {#home}

Every es-python install creates `~/.eyalsec/` in your home directory. It holds documentation and records only; the runtime itself lives under `~/opt/` (see [Where it is installed](10-running-es-python.md#where-installed)).

| Path | What it is |
|------|------------|
| `~/.eyalsec/manual/` | a short manual for es-python, readable offline |
| `~/.eyalsec/AGENTS.md` | a context file for AI coding assistants |
| `~/.eyalsec/builds/<name>.json` | one record per installed build |

Each runtime also has a small settings file at `~/opt/eyalsec…/etc/eyalsec.conf`, which records the EyalSec address the machine reports to and the site-packages directories it [shares](30-packages.md#shared) with your regular Python. The installer writes it; you do not need to edit it.

## The eyalsec helper command {#helper}

The installer also puts a small `eyalsec` command in `~/.local/bin`. It works with the files in `~/.eyalsec/` and never changes your machine's settings.

| Command | What it does |
|---------|--------------|
| `eyalsec selftest` | send a harmless test event and check that your dashboard received it |
| `eyalsec info` | list every es-python build installed for your user |
| `eyalsec manual` | show where the on-machine manual is and list its pages |
| `eyalsec agents-init` | make the AI assistant context available in the current project |
| `eyalsec help` | list these commands |

### eyalsec selftest {#selftest}

`eyalsec selftest` checks the whole path from this machine to your dashboard in about a second. It runs a tiny test program with es-python that passes a harmless text value from an environment variable to `eval()`, waits up to 20 seconds for the dashboard to confirm it stored the event, and prints:

```
✓ Your dashboard received a test event: open https://eyalsec.com/scanner/events?view=python
```

On the Events page the result shows as a **Test event** row with Info severity. It is not a finding, it is left out of the dashboard's statistics, and your rules and sanitization settings never hide it. It does count as an event toward your monthly limit.

It uses the most recently installed build. To test another one, name its launcher or version: `eyalsec selftest --python es-python3.12`.

When no confirmation arrives it says so, exits with a non-zero status and lists the likely reasons:

- the machine cannot reach your EyalSec address (a firewall or proxy blocks it);
- the **env** source is switched **Off** for this machine or your account on the dashboard, which wins over the test (see [Taint sources](../40-detection/20-taint-sources.md#turn-on));
- your account's monthly event limit is used up;
- the machine was reinstalled or deleted on the dashboard, so this copy is no longer accepted. Run the install command from the Machines page again.

The test program runs from a temporary folder that is removed afterwards. Running it adds no source to your machine's settings: your own programs report only what the sources you switched on allow.

### eyalsec info {#info}

`eyalsec info` prints one block per installed build, read from `~/.eyalsec/builds/`. Each block shows the install folder name, the Python version, the launcher command (for example `es-python3.13`), where it is installed, the EyalSec server it reports to, the build string and when it was installed.

Use it to check which versions are on a computer, or which server a build talks to when you are [troubleshooting](../95-help/30-troubleshooting.md#no-events).

### eyalsec manual {#manual}

`eyalsec manual` prints the manual's location and lists its pages. The pages are plain Markdown files; open them with any text viewer, for example `less ~/.eyalsec/manual/10-using-es-python.md`. This online guide covers the same ground in more detail.

## AI coding assistants {#ai-assistants}

`~/.eyalsec/AGENTS.md` explains es-python to an AI coding assistant (Claude Code, Cursor, Codex and similar): what es-python is, that it should run your code with it, and how packages work. With it loaded, the assistant does not "fix" a problem by switching back to plain `python`.

To load it into a project, run this in the project's top folder:

```bash
cd ~/src/my-project
eyalsec agents-init
```

What it does depends on what the project already has:

- If the project has an `AGENTS.md` or `CLAUDE.md` file, it adds one line, `@/home/you/.eyalsec/AGENTS.md`, to the end of it. Running it again does nothing.
- Otherwise it creates `AGENTS.md` in the project as a link to `~/.eyalsec/AGENTS.md`, so it stays current when you reinstall.

`es-python -h` also prints these paths at the end of its help text.

## Uninstalling {#uninstall}

Uninstall from the dashboard, which gives you a one-line command to run on the computer; see [Uninstall](../30-machines/50-manage-machines.md#uninstall). The uninstall command removes:

- every es-python runtime under `~/opt/eyalsec*`, including other Python versions installed for other machines on the same computer,
- the `es-python*` and `eyalsec` commands in `~/.local/bin`,
- the whole `~/.eyalsec/` folder,
- the `PATH` line the installer added to `~/.bashrc`, `~/.zshrc` or fish's `conf.d`.

It does not touch your projects, your regular Python, or packages you installed into `~/.local` with pip; those are shared with your regular Python and stay usable by it.

### What is left behind {#leftovers}

Anything `eyalsec agents-init` added to a project stays there after an uninstall. The `AGENTS.md` link becomes a broken link, and the `@…/.eyalsec/AGENTS.md` line in an existing file points at a file that no longer exists. Remove them by hand if you no longer want them.

Virtual environments you created with es-python also stop working, because the runtime they point to is gone. Recreate them with your regular Python.

After uninstalling, open a new terminal (or run `hash -r`) so your shell stops looking for `es-python`.
