# Install es-python on a machine

es-python is RASP and IAST for Python, installed on a Linux or Windows machine with one command from your dashboard. This page shows how to get a machine's install command, run it on the host, what it installs and where, and what to do when an install does not finish.

## Before you start {#before}

You need an es-python machine on the [Machines](10-machines.md) page and a terminal on the host itself. You do not need root or `sudo`: es-python installs into your home directory.

The host needs a downloader (`curl`, `wget` or `python3`), a way to unpack archives (`tar` and `gunzip`, or `python3`), a SHA-256 tool (`sha256sum`, `shasum`, `openssl` or `python3`), `mktemp`, and enough free disk space for the runtime. The installer checks all of these first and tells you exactly what is missing.


## Get the install command {#install-command}

The install command is a single line you paste into a terminal on the host. When you add a machine, an **Install EyalSec** panel opens under its row with the command already generated; later, click **Install** on the row to open it again. Click **Copy** to copy the command.

The command looks like this (always copy the real one from the panel):

```bash
curl -sSL -d "secret=abcd*****wxyz" https://eyalsec.com/install.sh | bash
```

It tells the server which C library and architecture the host has, so the server can pick a runtime build that will load there. It then downloads the installer into a private temporary file, runs it, deletes the file, and ends with the installer's own exit status. The host needs `curl` to run the command.

### What the command reports about the host {#host-report}

Along with the token, the command sends a few facts about the host: its processor (`uname -m`), its C library version (`ldd --version`), the `ID`, `VERSION_ID` and `ID_LIKE` lines of `/etc/os-release`, and the output of `python3 -V`. Nothing else is read. Any of them can be missing; the command still runs.

For a machine added with the build left to detection, these facts decide which build and Python version are installed (see [The build is detected at install](20-add-machine.md#detected)), and the machine's row shows the result as soon as the install starts. For a machine whose build you chose, they are only used to serve a compatible build when the host's C library is older than the chosen one needs.

### The one-time token {#one-time-token}

The `secret=` value in the command is a one-time install token. It works once, and it expires **10 minutes** after it was issued. The panel shows the time it stops working, and while the panel stays open it replaces the command with a fresh one shortly before then; if you click **Copy** on a command that has expired, it is replaced first and then copied. Once the install has started on the host, the panel stops replacing it. If you need to run the install again later, click **Install** on the row for a fresh command.

The panel shows the token partly masked (`abcd*****wxyz`) so a screenshot of the page does not leak it. The **Copy** button always copies the complete command.

### The privacy notice {#privacy-notice}

The panel starts with a privacy notice: es-python may capture values from your program's memory, including secrets and personal data, when untrusted data reaches a monitored operation. Only run it on systems and data you are authorized to monitor.

### Authorization {#authorization}

The tick box in the panel is your statement that you own or are authorized to monitor this machine, that you will not use es-python to surveil third parties, and that you are not located in or a national of an embargoed destination and not on a denied-party list. It is ticked by default, and the install command is only issued while it is ticked.

If you untick it, the command is withdrawn and the box reads *"Confirm authorization above to generate the install command..."*. Ticking it again generates a new command. Each command you generate is recorded in your [activity log](../70-overview/20-activity-log.md) as *"Attested authorized use; generated install token"*.

## Run the installer {#run-installer}

Paste the command into a terminal on the host and press Enter. It first prints *"preparing your build on the server (this can take up to a minute)..."* while the server prepares the runtime for this machine, then lists each step with a green tick as it completes.

The main steps are: checking that the host matches the selected build, checking the environment, checking required tools and free disk space, downloading the runtime, verifying its integrity, extracting it, installing the `es-python` launcher and the `eyalsec` helper, adding `~/.local/bin` to your `PATH`, and finally verifying that the runtime starts on this host. How the download and the install token are protected is described on the [security page](https://eyalsec.com/security).

On the dashboard, the machine's status moves from [created](10-machines.md#created) to [pending install](10-machines.md#pending) as soon as the install starts, and to [installed](10-machines.md#installed) once the final check passes. You do not need to reload the page.

When it finishes, the installer prints:

```
  Done. Run exec $SHELL (or open a new terminal), then try: es-python
```

### Why exec $SHELL {#piped}

The command pipes the installer to `bash`, so it runs in a child shell, and a child shell cannot change your current terminal's `PATH`. The installer adds `~/.local/bin` to your shell's startup files, so run `exec $SHELL` or open a new terminal and `es-python` is there.

### Running it with sudo {#sudo}

You do not need `sudo`, and it is better not to use it. If you do run the command with `sudo`, es-python is installed into the home directory of the user who ran `sudo`, not into root's. In a root-only shell (a container or a single-user server), it installs into root's home.

## What it installs {#what-it-installs}

The installer puts everything under your home directory and changes nothing system-wide. For the default version, Python 3.13, it installs:

| Path | What it is |
|------|------------|
| `~/opt/eyalsec/` | the es-python runtime |
| `~/.local/bin/es-python3.13` | the launcher for this version |
| `~/.local/bin/es-python` | the plain `es-python` command |
| `~/.local/bin/eyalsec` | the `eyalsec` helper command (see [On the machine](../80-es-python/40-on-machine.md)) |
| `~/.eyalsec/` | the on-machine manual, notes for AI assistants, and a record of each installed build |

Other Python versions install side by side: Python 3.12, for example, goes into `~/opt/eyalsec3.12/` with the launcher `es-python3.12`. The plain `es-python` command always points at the version installed most recently, and every version stays reachable by its own `es-python3.X` name.

The installer also adds `~/.local/bin` to your `PATH` for new shells: in `~/.bashrc`, and also in `~/.zshrc` and fish's configuration if you use those shells. Each line is marked `# es-python PATH` so it is easy to find, and a reinstall does not add it twice.

A new machine already watches network input (**socket**) and file reads (**file**); change those or switch on others in [Configure](../40-detection/10-configure.md) (see [Sources watched from the start](20-add-machine.md#recommended-sources)). Then run your code with `es-python` instead of `python`. See [Running es-python](../80-es-python/10-running-es-python.md).

## Retries and reinstalling {#retries}

The runtime download is large, so the installer retries on its own and resumes an interrupted download where it stopped. If an install still does not finish, click **Install** on the row for a fresh command and run that; the old command's token is already spent.

Clicking **Install** on a machine that is already installed is how you reinstall or update it. It puts the machine back to **created** and issues a new command; the machine keeps its name, settings and events. See [Reinstall](50-manage-machines.md#reinstall).

## Troubleshooting the install {#troubleshooting}

When the install cannot go ahead, the installer prints a red `✗` line saying why, and usually what to do. The machine then shows [failed](10-machines.md#failed) or stays at [pending install](10-machines.md#pending). After fixing the cause, click **Install** for a fresh command.

The messages you are most likely to see:

| Message | What it means and what to do |
|---------|-------------------------------|
| this install command is no longer valid | its one-time token was already used, or it is more than 10 minutes old. Click **Install** for a fresh command. |
| this machine is already installed | a command can only install a machine once. Click **Install** on the row; that resets the machine and issues a new command. |
| an install for this machine is already in progress | another install of this machine is still running. Wait for it, or click **Install** again to start over. |
| this machine has no OS type set, so there is no build to serve | [set the machine's OS](50-manage-machines.md#set-os), then click **Install**. |
| this host is aarch64 but the build selected for this machine is x86_64 | the **Arch** chosen under Advanced does not match the host. Add a machine with the build left to detection, or with the right Arch (see [Set the OS](50-manage-machines.md#set-os)). |
| this host has glibc 2.31, but the build selected for this machine needs 2.35 or newer | the **Distro** picked under Advanced is newer than the host. Add a machine with the build left to detection, or with the distro the host really runs. |
| there is no es-python build for this CPU architecture | the host's processor (named in the message) is not `x86_64` or `aarch64`. Install on a supported host. |
| this host's C library (glibc 2.X) is older than every es-python build | the host's release is older than every supported one; the message lists what is supported. Install on a newer release. |
| this host's C library could not be identified, and its OS is not one es-python has a build for | the host is not a glibc-based Linux (Alpine, for example, uses musl). Install on a supported distribution. |
| this machine is set to Python 3.X, which is not available for this host's build | the version picked when adding the machine has no build for this host. The message lists the versions that do; add the machine with Python set to **Match this host**. |
| missing required tool: ... | install the named tool with your package manager and run a fresh command. |
| not enough free disk; need ~N MiB free ... | free up space in the temporary directory and in `~/opt`. |
| integrity check failed (the download is corrupt or truncated) | usually a network problem. Run a fresh command. |
| the install service is busy right now | retry in about 30 seconds; the same command is still valid. |
| no build is available yet for this machine's OS | there is no runtime published for that target and version yet. Contact support@eyalsec.com. |
| es-python is not enabled on this account | the product was switched off for your account. Contact sales@eyalsec.com. |
| curl: command not found | install `curl` with your package manager (for example `sudo apt-get install -y curl ca-certificates`) and paste the command again. |

If the terminal shows `es-python: command not found` after a successful install, you are in a terminal that was open before the install: run `exec $SHELL` or open a new one. More help is in [Troubleshooting](../95-help/30-troubleshooting.md#install-fails).
