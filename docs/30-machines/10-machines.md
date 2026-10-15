# Machines

What a machine is, how the Machines page lists your machines, what each status means and what the badges on a machine's row tell you.

## What a machine is {#what-is-a-machine}

A machine is one place where an EyalSec product runs and reports to your account: a laptop, a server, a container, a deployed service or a browser PC. Every event you see is attributed to the machine that reported it, so a machine's name is how you tell your hosts apart on the [Events](../50-events/10-events.md) page.

An es-python machine is a host that runs your Python code.

## The Machines page {#machines-page}

The Machines page is where you add machines, get their install commands and look after them afterwards. Open it from **Machines** in the left sidebar.

The page has four parts:

- **The toolbar** at the top, where you [add a machine](20-add-machine.md).
- **The count line** under the toolbar (see [the machine count](#count)).
- **The filter bar**, once you have two or more machines (see [filtering the list](#filter)).
- **One row per machine**, newest first. Each row shows the machine's name, an OS or product chip, a status pill, the date it was created, and its buttons: **Install**, **Configure** and the actions menu (the `⋮` button). What each button does is on [Managing machines](50-manage-machines.md).

The page refreshes the rows on its own every few seconds while it is open, so you can watch a machine change status during an install without reloading.

### The machine count {#count}

The line above the list counts your machines against your plan's [machine limit](../20-account/90-plans.md#machine-limit). It reads like `2/5 machines`.

### Filtering the list {#filter}

Once you have two or more machines, a filter bar appears above the list. Type in **Filter by name** to keep the machines whose name contains every word you typed, in any order and in any letter case. Pick a status to see only machines at that [status](#status). The filters combine, and the bar shows how many machines are on screen, such as `3 of 12 shown`.

**Clear** removes every filter. The filter is kept in the page address, so a reload or a bookmark brings back the same view.

A machine you are renaming or installing stays on screen until you finish, even if it stops matching.

### The OS chip {#os-chip}

The chip after the machine's name says what the machine runs. For an es-python machine it reads `OS:` followed by the target you picked, such as `ubuntu_24_04_x86_64`.

An es-python machine with no OS shows `OS: not set (click to set)` in amber. It can be installed once you [set its OS](50-manage-machines.md#set-os).

### Disabled rows {#disabled}

A row drawn faded belongs to a product that is not enabled on your account any more. The machine stays listed because the product may still be installed on that host, and you still need to reach the row to rename, delete or (for es-python) uninstall it.

A faded row has no **Install** button, and its events stay hidden until the product is enabled again. Hover over the row to see this explained. To have a product re-enabled, email sales@eyalsec.com.

## Status {#status}

The status pill on each row, labelled `STATUS:`, says how far the machine has got with its install. A new machine starts at **created** and moves to **installed** once the product is running and reporting.

For es-python the full path is:

```
created  >  pending install  >  installed
```

If the es-python installer stops on an error it cannot recover from, the status becomes **failed** instead of **installed**.

### created {#created}

**created** (gold) means the machine exists in your account but nothing has been installed on it yet. Every new machine starts here, and a machine goes back to **created** when you click **Install** again to reinstall it.

### pending install {#pending}

**pending install** (amber) means an install command has been run on the host and the install has started but not finished. It normally lasts as long as the download and setup take.

If an install is interrupted, the machine can stay at **pending install**. Click **Install** on the row for a fresh command and run it again; see [Troubleshooting the install](30-install.md#troubleshooting).


### installed {#installed}

**installed** (green, gently blinking) means the product is installed and the machine can report events. For es-python this is set only after the installer has checked that the runtime starts correctly on the host.

Being installed does not mean anything is being watched yet: every taint source starts switched off. Turn on the sources you want in [Configure](../40-detection/10-configure.md).

### failed {#failed}

**failed** means the es-python installer hit an error it could not recover from and stopped, for example a missing tool, not enough disk space, or a download that failed its integrity check. The installer prints the reason in the terminal where you ran it.

Fix the cause, then click **Install** on the row for a fresh command and run that. A copy of es-python that was already working on the host from an earlier install keeps working while you do. See [Troubleshooting the install](30-install.md#troubleshooting) for the common causes.

## Row badges {#badges}

Badges are the small labels on a machine's row next to the status pill or under the machine's name. Each one flags one fact about the machine, and most only appear when there is something to report.

### Build badge {#build-badge}

The build badge says whether an installed machine is running the newest EyalSec build for its target. **up to date** (green) means it is; **newer build available** (amber) means a newer build has been published since the machine was installed, and [reinstalling](50-manage-machines.md#reinstall) the machine picks it up.

Hover over the badge to see the build identifiers: the installed one, and the current one when they differ. The badge only appears on **installed** machines, and only when both builds are known, so some older installs show no build badge at all.

### Python badge {#python-badge}

The `PYTHON:` badge, under the machine's name on es-python rows, shows which Python version the machine was added with, for example `PYTHON: 3.13`. It is set when you [add the machine](20-add-machine.md#python-version) and decides which runtime the install command lays down.

### Socket-only badge {#socket-only}

The `MODE: socket-only` badge marks an older es-python machine that runs a slimmer runtime which watches network data only. On such a machine only the **socket** [taint source](../40-detection/20-taint-sources.md#socket) is live; the file, stdin, foreign and env sources have no effect.

Socket-only machines are no longer offered: every new es-python machine gets the full runtime. The badge remains only on machines created under the old option. To move one to the full runtime, add a new machine for that host and delete the old one.

### Old copy running {#old-copy}

**⚠ old copy running** (red) means an older copy of es-python, from a previous install of this machine, is still running on the host. Reinstalling a machine gives it a new credential and revokes the old one, so that old copy can no longer send events: whatever it detects is lost.

To clear it, stop the programs that are still running under the old install and start them again with `es-python`, so they use the latest install. See [Reinstall](50-manage-machines.md#reinstall).

### Clone {#clone}

**⚠ clone** (red) means the machine's runtime reported an identity that does not match what EyalSec expected, for example the same install appearing from a second computer (a copied disk image or container) or signs of tampering.

While the badge is shown, EyalSec refuses the machine's events. If you copied an installed machine on purpose, give each copy its own machine: add a new machine and install it on the copy. If you did not, treat it as a security finding and check the host. [Reinstalling](50-manage-machines.md#reinstall) the machine issues a fresh credential and clears the flag.
