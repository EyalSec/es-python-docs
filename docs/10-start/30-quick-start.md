# Quick start

es-python is RASP and IAST for Python, and this page takes you from no account to your first event with it, in about ten minutes. Each step is short and links to the page that explains it in full.

## Before you start {#before}

You need a Linux machine where you can open a terminal (a laptop, a server or a container all work) and an email address you can read.

## 1. Create your account {#create-account}

Go to the **Register** page, pick a username, enter your email address and a password, accept the terms, and click **Create Account**. EyalSec emails you a verification link; clicking it activates your account and signs you in.

You can also use **Continue with Google** on the sign-in page, if it is shown there. Details are on [Create an account](../20-account/10-register.md).

## 2. Get a plan {#get-a-plan}

A new account can sign in but cannot add machines or show events until a plan is set up for it, and a banner at the top of the dashboard says so. Email [sales@eyalsec.com](mailto:sales@eyalsec.com) to [book a live demo](https://eyalsec.com/contact) and have your plan sized.

Your limits apply as soon as the plan is set; you do not need to sign out or reinstall anything. See [Plans and limits](../20-account/90-plans.md).

## 3. Add a machine {#add-machine}

A machine is a host where your code runs under EyalSec. On the **Machines** page, type a **Name** and click **Add machine**. Leave **Python** on **Match this host (recommended)**: the install command reads the host's distribution, processor and Python version when it runs there, and picks the matching build itself.

The machine appears with the status **created**, and its install panel opens right under it. To pin the build yourself, open **Advanced: choose the build yourself**; every field is explained on [Add a machine](../30-machines/20-add-machine.md).

![The Machines page: each machine shows a status pill, an OS chip, a build badge, and an install panel with the one-line install command.](../img/machines.svg)

## 4. Install es-python {#install}

The install panel already holds the command. Confirm you are authorized to monitor that machine (the box is ticked for you), click **Copy**, then paste the command into a terminal on the machine itself and run it. To get the panel again later, click **Install** on the machine's row.

The command contains a one-time token. The panel shows when it stops working (10 minutes after it was issued) and replaces it with a fresh one by itself while the panel is open. When the installer finishes, the machine's status turns **installed** and its row shows the build that was chosen; run `exec $SHELL` (or open a new terminal) and the `es-python` command works. See [Install es-python](../30-machines/30-install.md).

## 5. Check the sources you want watched {#switch-on-sources}

A source is where untrusted data enters your program. A machine you add watches network input (**socket**) and file reads (**file**) from the start, so most services report right away; every other source is off until you switch it on. Click **Configure** on the machine's row to change any of them.

If you set a source for all your machines on the [Filters](../60-filters/10-filters.md) page, new machines follow that setting instead. Changes apply to programs you start after the change. What each source does is on [Taint sources](../40-detection/20-taint-sources.md); the Configure window is on [Configure a machine](../40-detection/10-configure.md).

## 6. Run your program {#run}

Wherever you would type `python`, type `es-python` instead. Your program runs exactly as before, and EyalSec watches it.

```bash
es-python your_script.py
```

More ways to run it, and what to do if the command is not found, are on [Running es-python](../80-es-python/10-running-es-python.md).

## Check it works: eyalsec selftest {#selftest}

On the machine, run:

```bash
eyalsec selftest
```

It sends a harmless test event and, within a few seconds, prints `✓ Your dashboard received a test event` with a link to it. If it does not, it lists the likely reasons. See [eyalsec selftest](../80-es-python/40-on-machine.md#selftest).

## 7. Watch events arrive {#watch-events}

Open the **Events** page on the dashboard. Each time untrusted data reaches a risky action, a row appears; if the same thing happens again, its count goes up instead of adding a row. Click a row to see where the data came from and which line of code used it.

![The Events page: a filterable table of detections, with one row expanded to show where, repr, origin, and trace.](../img/events.svg)

If nothing shows up after a few seconds, check that you ran the program with `es-python`, that at least one source is on (a new machine has **socket** and **file** on), and that the machine reads **installed**. See [No events](../95-help/30-troubleshooting.md#no-events) and [Events](../50-events/10-events.md).

## 8. Optional: block instead of only reporting {#raise}

So far EyalSec only records what it sees. When you are ready to stop risky actions, add a rule with the **Raise** mode for that machine; the program then gets an error instead of running the action. Raise rules must be enabled on your account first.

See [Report and Raise](../40-detection/50-report-and-raise.md) and [Rules](../40-detection/40-rules.md#mode-raise).

## Next steps {#next}

With events coming in, these pages help you get the most from them.

- [Filtering events](../50-events/30-filtering.md) and [Triage](../50-events/60-triage.md) to work through the list.
- [Ready-made templates](../60-filters/20-rule-templates.md#ready-made) to block privilege escalation, network code execution, backend, frontend, CI, LLM or container attacks, block the OWASP Top 10, start with low noise, or watch regulated data, in one step.
- [Rules](../40-detection/40-rules.md) to hide flows you expect, or to block the dangerous ones.
- [Two-factor authentication](../20-account/60-two-factor.md) to protect your account.
