# Troubleshooting

Find the symptom you are seeing and follow the steps under it, from the most common cause to the least.

## No events appear {#no-events}

If a machine is installed but its events list stays empty, the cause is almost always that no source is switched on, or that a rule is dropping or hiding the events. Check these in order.

1. **A source is on.** A machine reports only through [sources](10-glossary.md#source) that are on. A machine you add starts with **socket** and **file** on and every other source off, so a program that takes its input another way reports nothing. Open [Configure](../40-detection/10-configure.md) for the machine (or your global settings on the Filters page) and turn on at least one, such as **socket** for a web service.
2. **The program was restarted after the change.** Source changes apply to programs started afterwards, never to one already running; see [When it applies](../40-detection/10-configure.md#when-it-applies).
3. **You ran it with es-python.** A program started with plain `python` is not watched. Check how your service manager, container or test runner starts it; for pipelines and images see [Run es-python in CI](../80-es-python/50-ci.md) and [Use es-python in a container](../80-es-python/60-containers.md).
4. **The machine is installed.** Its status on the [Machines](../30-machines/10-machines.md#status) page should read **installed**. If it reads created, pending or failed, finish the [install](../30-machines/30-install.md).
5. **No rule is dropping the events.** Every account starts with two **Don't send** rules, with the patterns `re` and `write`. A rule pattern matches any part of an event's name, so these drop every event whose name contains `re` or `write` anywhere. Review them under [Default rules](../40-detection/40-rules.md#default-rules).
6. **Nothing is hiding them on the page.** Clear the events toolbar filters (whitelist, blacklist, time range, machine, severity), check the **Show** control is not set to suppressed only, and check the right product's list is open; see [Filtering](../50-events/30-filtering.md).
7. **The data really reached a risky operation.** An event means untrusted data from a source you switched on reached a sink. A program that only reads a file, with no **file** source, or never passes its input anywhere risky, produces nothing.
8. **Your plan is active and has room.** An account with [no plan yet](../20-account/10-register.md#no-plan) shows no events, and events past a month's [quota](../20-account/90-plans.md#event-quota) are stored but hidden unless the quota is raised; the next month starts with fresh room.
9. **The computer can reach EyalSec.** Run [`eyalsec info`](../80-es-python/40-on-machine.md#info) and check that the `server` address it shows, including its port, is reachable from the computer through any firewall or proxy.

If it shows **old copy running** or **clone**, see [those sections](#old-copy).

## The install stops {#install-fails}

The installer prints a red line saying why it stopped. Find it below, fix the cause, then generate a fresh install command and run that; see [Troubleshooting the install](../30-machines/30-install.md#troubleshooting) for more.

| Message says | What to do |
|--------------|------------|
| `this install command is no longer valid` (es-python) or `this install command was already used or has expired` | Each command works once and only for 10 minutes. Click **Install** on the machine's row again and run the new command. |
| `this host is ... but the build selected for this machine is ...` | The machine's operating system or architecture on the dashboard does not match this computer. Add a machine with the right values and delete the old one (see [Set the OS](../30-machines/50-manage-machines.md#set-os)), then install the new one. |
| `this host has glibc ..., but the build selected ... needs ...` | The chosen operating system is newer than this computer. Add a machine with the distro this computer actually runs. |
| `not enough free disk` | Free up the space it names, in both your temporary folder and `~/opt`. |
| `missing required tool: ...` | Install the tool it names (for example `curl` or `tar`) with your system's package manager. |
| `HOME ... is not writable` or `cannot create $HOME/opt` | Run the installer as the user who will run es-python, in a normal login shell. |
| `integrity check failed` | The download was damaged on the way. Generate a fresh command and try again. |
| `the machine limit ...` or `no active plan` when adding the machine | See [Adding a machine is refused](#machine-refused). |

A machine stuck in **pending** or **failed** can simply be installed again with a fresh command.

## "es-python: command not found" {#not-found}

The installer put `es-python` in `~/.local/bin` and added that folder to your `PATH`, but a terminal opened before the install does not see the change. Open a new terminal or run `exec $SHELL`. If that does not help, follow [PATH and "command not found"](../80-es-python/10-running-es-python.md#not-found), which also covers cron and systemd.

## Adding a machine is refused {#machine-refused}

The message tells you which limit you hit. "Your account has no active plan yet" means no plan is set up; see [No plan yet](../20-account/10-register.md#no-plan). "Machines in use: 5 of 5" means that product is at your plan's limit: delete one you no longer use, or email **sales@eyalsec.com** for more. See [Machine limit](../20-account/90-plans.md#machine-limit).

## A Raise rule is rejected {#raise-rejected}

"Raise rules are not on your plan yet." means blocking is not part of your plan. Every other rule mode works without it. Email **sales@eyalsec.com** to have Raise enabled; see [Raise](../20-account/90-plans.md#raise-gate).

## My program stopped with an EyalSec RuntimeError {#runtime-error}

A message such as `RuntimeError: EyalSec: untrusted data from ... reached sink ...` means a Raise rule (or the `--raise` flag) blocked a risky operation, as designed. The matching event on the dashboard shows exactly what was blocked. If it should not have been blocked, narrow or switch off the Raise rule in [Rules](../40-detection/40-rules.md#mode-raise), or catch the error in your code. See [Report and Raise](../40-detection/50-report-and-raise.md).

## A setting change did nothing {#setting-ignored}

Rules reach a running program within about 30 seconds. Source changes, and changes to what is sent with each event, apply only to programs started after the change, so restart the program. A setting on the machine itself also overrides the global one on the Filters page; see [Scope](../40-detection/10-configure.md#scope).

## The machine shows "old copy running" {#old-copy}

A program started under an earlier install of this machine is still running. Reinstalling issued a new credential, so that old program can no longer send events. Restart it (and any service that runs it) so it starts under the current install; the badge clears on its own once it stops. See [Old copy running](../30-machines/10-machines.md#old-copy).

## The "clone" badge {#clone}

The machine's install was seen from a second computer, or showed signs of tampering, and its events are refused until you [reinstall](../30-machines/50-manage-machines.md#reinstall) it. Each computer needs its own machine: add one instead of copying an install. If nothing was copied, treat it as a security finding, investigate the computer, and email **support@eyalsec.com** with the machine's name for help. See [Clone](../30-machines/10-machines.md#clone).

## The machine shows "newer build available" {#newer-build}

A newer EyalSec build exists for this machine. Nothing is broken; to take it, [reinstall](../30-machines/50-manage-machines.md#reinstall) the machine and restart your programs.

## A package behaves differently under es-python {#package-problem}

If a library that works with your regular Python fails under es-python, first check which copy imports with `es-python -m _eyalsec_bridge`; see [Bundled libraries](../80-es-python/30-packages.md#which-copy). If the problem is a version conflict with a bundled library, let your own copy of that library win with `ES2_PREFER_APP_LIBS`. If a package compiled for your regular Python is the problem, try `ES2_NO_SYSTEM_SITE=1` or a virtual environment. See [Packages and libraries](../80-es-python/30-packages.md).

## I cannot sign in {#locked-out}

A "sign-in is paused" message means your account or network had several missed sign-ins. Wait and try again, or reset your password; see [Sign in](../20-account/20-sign-in.md) and [Forgot password](../20-account/30-forgot-password.md). If you lost your two-factor device, use a [backup code](../20-account/60-two-factor.md#backup-codes). If none of that works, email **support@eyalsec.com**.

## Still stuck {#still-stuck}

See [Getting help](40-help.md) for how to reach us and what to include.
