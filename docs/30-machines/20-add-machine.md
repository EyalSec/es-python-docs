# Add a machine

How to add a machine on the Machines page: naming the machine and choosing whether its build is detected on the host (the default) or picked by you.

## The add-machine toolbar {#toolbar}

You add a machine from the toolbar at the top of the [Machines](10-machines.md) page. Fill in the fields from left to right and click **Add machine**; the new machine appears at the top of the list with the status [created](10-machines.md#created).

The form asks for a **Name** and a **Python** choice, with **Distro** and **Arch** behind **Advanced: choose the build yourself**.

The toolbar is not shown at all if es-python is not enabled on your account.

## Product {#product}

The **Product** dropdown picks which EyalSec product this machine will run. It lists only the products enabled on your account, and the fields after it change to match your choice.

If your account has a single product, there is nothing to choose and the dropdown is not shown. If a product you expected is missing, it is not enabled for your account; email sales@eyalsec.com to add it.

## Name {#name}

The **Name** is how the machine is labelled everywhere in the dashboard, including on every event it reports. Use anything from 1 to 128 characters that helps you recognize it, for example `prod-web-1` or `my-laptop`.

You can [rename](50-manage-machines.md#rename) a machine at any time; its events stay attributed to it. Pressing Enter in the box is the same as clicking **Add machine**.

## The build is detected at install {#detected}

For es-python you do not need to know anything about the host in advance. Leave **Advanced** closed and **Python** on **Match this host (recommended)**, and the install command, when you run it on the host, reports the host's distribution, version, processor and Python version. The server then picks the build:

1. the build for that exact distribution and version, when there is one;
2. otherwise the newest build the host can run, judged by its C library (glibc) version, preferring the same family (for example an Ubuntu build for Linux Mint);
3. otherwise the install stops before downloading anything and says what it detected and which systems are supported.

For Python it uses the host's own `python3` version when a build exists for it, then Python 3.13, then the newest version available. The row shows **detected at install** until then, and the real target and version from the moment the install starts. When a host cannot be served, nothing is downloaded or installed and the command stays valid until it expires, so you can run it on a supported host instead.

## Advanced: choose the build yourself {#advanced}

Click **Advanced: choose the build yourself** to show **Distro** and **Arch** and pick the build yourself, for example to prepare a machine for a host you cannot reach yet. A machine added this way installs exactly the build you chose. Click it again to go back to detection.

## Distro {#distro}

**Distro** (es-python, under Advanced) is the Linux distribution of the host you will install on. EyalSec publishes a runtime matched to each distribution, so pick the one the host actually runs.

The list offers:

| Distro | Notes |
|--------|-------|
| Ubuntu 24.04 LTS | the first entry, selected by default |
| Ubuntu 22.04 LTS | |
| Ubuntu 20.04 LTS | |
| Debian 13 (trixie) | |
| Debian 12 (bookworm) | |
| Debian 11 (bullseye) | |
| RHEL / Rocky / Alma 9 | covers the RHEL 9 family |
| Amazon Linux 2023 | |
| Fedora (latest) | follows the current Fedora release |
| Arch Linux (rolling) | |

If your host runs a close relative of one of these (a derivative that declares the same family), pick that family. The installer checks the host before it installs and stops with a clear message if the build cannot run there.

## Arch {#arch}

**Arch** (es-python, under Advanced) is the host's processor architecture: `x86_64` for most servers, desktops and laptops, or `aarch64` for 64-bit ARM machines such as AWS Graviton instances or a Raspberry Pi running a 64-bit OS. Every distro in the list is offered for both.

Run `uname -m` on the host if you are not sure: it prints `x86_64` or `aarch64` (some systems print `amd64` or `arm64`, which mean the same things).

## Python {#python-version}

**Python** (es-python only) is the Python version the machine will run. The first option, **Match this host (recommended)**, uses the host's own Python version when a build exists for it, and Python 3.13 otherwise. The other options pin a version, shown as `Python 3.13`, `Python 3.12` and so on; the supported versions are 3.9, 3.10, 3.11, 3.12, 3.13 and 3.14.

With **Advanced** open, the list shows only the versions actually published for the distro and arch you picked, so it can change when you change either; your choice is kept if the new target has it too. A pinned version that turns out not to be available for the detected host stops the install with a message naming the versions that are.

Pick a version when your code is written for one. You can install several versions on one host by adding one machine per version; each gets its own command name (see [Where it installs](30-install.md#what-it-installs)). The version is shown on the row as the [Python badge](10-machines.md#python-badge), as **match host** until the install decides it.

## Add machine {#add-machine-button}

Clicking **Add machine** creates the machine. The new row appears with status **created** and its install panel opens right under it with the command already generated, so you can copy it straight away (see [Install es-python](30-install.md#install-command)).

## Sources watched from the start {#recommended-sources}

A new es-python machine watches network input (**socket**) and file reads (**file**), the two ways most programs take data from outside, so it reports from its first run. Every other source starts off. Change any of them in the machine's [Configure](../40-detection/10-configure.md) window.

If you have already set **socket** or **file** for all your machines on the [Filters](../60-filters/10-filters.md) page, a new machine follows that setting and is not given its own.

## Machine limits {#limits}

How many machines you can add is set by your plan. The [count line](10-machines.md#count) on the Machines page shows how many you have used.

When a product is at its limit, **Add machine** is refused with:

```
Machines in use: 5 of 5. Email sales@eyalsec.com to add more.
```

An account that has no plan yet cannot add machines at all, and sees *"Your account has no active plan yet, so it cannot add machines. Book a live demo or email sales@eyalsec.com to get set up."* See [Plans](../20-account/90-plans.md#machine-limit) and [No plan yet](../20-account/10-register.md#no-plan).

Deleting a machine frees its slot. Reinstalling one does not use a new slot.

## Other messages {#messages}

A few other refusals can appear in a pop-up when you click **Add machine**. Each names the problem:

| Message | What to do |
|---------|------------|
| Please name the machine. | type a name |
| Please pick a Distro and an Arch | with **Advanced** open, wait for the lists to load or reload the page; or close **Advanced** to have the build detected |
| python_version 3.X is not available for ... | pick another version; the list was out of date |
| this view is not enabled on your account; ask an administrator to enable it | es-python was switched off for your account; contact sales@eyalsec.com |
