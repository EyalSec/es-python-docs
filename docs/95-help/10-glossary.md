# Glossary

Short definitions of every term you meet in the EyalSec dashboard and this guide, in alphabetical order, each with a link to the page that explains it fully.

## A to C {#a-c}

The terms from A to C.

### Activity log {#activity-log}

A record of actions on your account, with the time, action, target, IP address, how you were signed in, and the outcome; see [Activity log](../70-overview/20-activity-log.md).

### Advanced search {#advanced-search}

The panel on the events page for a precise time range, a scope, and field-by-field conditions, beyond the quick filters in the toolbar. See [Advanced search](../50-events/40-advanced-search.md).

### Agent {#agent}

The part of EyalSec that runs on your computer or server, watches your program, and sends events to the dashboard. Each [product](#product) is an agent for one language or platform, for example es-python for Python programs.

### API key {#api-key}

A token, starting with `es2_`, that lets a script use the EyalSec API on your behalf without a browser sign-in. It is shown only once when you generate it, can be read-only, and can be revoked at any time; see [API keys](../20-account/70-api-keys.md).

### Backup code {#backup-code}

A one-time code, shown when you set up two-factor authentication, that you can type instead of your authenticator app's code if you lose the device. See [Backup codes](../20-account/60-two-factor.md#backup-codes).

### Blacklist and whitelist {#whitelist-blacklist}

The two text filters on the events toolbar. A whitelist shows only the events that match its pattern; a blacklist hides the ones that match. See [Filtering events](../50-events/30-filtering.md#whitelist).

### Build version {#build-version}

A label identifying exactly which EyalSec build a machine is running. The Machines page compares it with the newest build and shows **up to date** or **newer build available**; reinstalling takes the newer one. See [Build badge](../30-machines/10-machines.md#build-badge).

### Call path {#call-path}

The plain name for the [stack trace](#stack-trace): the chain of function calls that led to the risky operation. An opened es-python event shows it under **Call path**; see [Call path](../50-events/20-event-detail.md#stack-trace).

### Clone warning {#clone}

A **clone** badge on a machine means its install was seen from a second computer, or showed signs of tampering. The machine's events are refused until you reinstall it; see [Machine badges](../30-machines/10-machines.md#clone).

### Command line {#command-line}

The command that started the program that produced an event, for example `es-python app.py --port 8080`. It is sent with each event by default, with secret-looking values masked; see [Sent with each event](../40-detection/30-event-context.md#command-line).

### Conditional {#conditional}

A [sanitization](#sanitized) result meaning the value was cleaned, but in a way that is safe only in some situations. For example, text escaped for one part of a web page can still be dangerous in another part, or a value is cleaned and then handed to another program that may undo the cleaning. EyalSec cannot prove it safe, so the event stays visible and may be rated one level lower. An opened es-python event shows it as **Only partly** under **Was it made safe?**; see [Was it made safe?](../50-events/20-event-detail.md#made-safe).

### Configure {#configure}

The modal, opened from a machine's row or the Filters page, where you choose which sources a machine watches, what is sent with each event, and its rules. See [Configure](../40-detection/10-configure.md).

### Count {#count}

The number on an event row saying how many times that same event happened. Repeats of an event are counted on one row instead of filling the list; what counts as "the same" is set by [Unique event](#unique-event). See [Events](../50-events/10-events.md#count).

### CVE {#cve}

Short for Common Vulnerabilities and Exposures, the public naming scheme for known security flaws (for example `CVE-2021-44228`).

## D to M {#d-m}

The terms from D to M.

### Dashboard {#dashboard}

The EyalSec website you sign in to. It also names its first page, which summarizes your machines and recent events; see [Dashboard](../70-overview/10-dashboard.md).

### Data flow {#data-flow}

The block in an event's detail that shows how the untrusted value was built up on its way to the [sink](#sink). See [Event detail](../50-events/20-event-detail.md#repr).

### Default rules {#default-rules}

The two **Don't send** rules every account starts with (`re` and `write`). These broad rules drop matching events at the machine until you change or delete them; see [Default rules](../40-detection/40-rules.md#default-rules).

### Drop {#drop}

The **Don't send** [mode](#mode) of a rule: the machine does not send matching events at all. A dropped event is never stored, cannot be recovered, does not count against your quota and is not billed. See [Don't send](../40-detection/40-rules.md#mode-drop).

### es-python {#es-python}

es-python is the EyalSec Python runtime: you run your programs with es-python instead of python, and it reports untrusted data reaching a sink. You start a program with es-python app.py in place of python app.py; see [Running es-python](../80-es-python/10-running-es-python.md).

### Event {#event}

An event is EyalSec's record that untrusted data reached a sink, with the operation, the line of code, the value and its origin. It is one finding: data from a [source](#source) reached a [sink](#sink) in your program. Events appear on the events page; see [How it works](../10-start/20-how-it-works.md#event) and [Events](../50-events/10-events.md).

### Events list {#events-list}

The es-python events page. See [Events](../50-events/10-events.md).

### Foreign code {#foreign-code}

Python code loaded from a file that another user on the computer can change. Loading it is a risk because that user could change what your program does. The source that reports it is shown as **Files other users can change**, with the technical name `foreign`. The same source also marks data your program reads from such a file. On the events list a code load reads "Data from a file other users can change was run as code". See [foreign](../40-detection/20-taint-sources.md#foreign).

### Handoff {#handoff}

A switch, shown as **Follow into the browser** (`handoff`), that lets a monitored web service record which parts of a response came from the visitor's own input, so a flow can be followed from the server into the page. It marks no data, so no event is ever attributed to it and no rule can target it. A **handoff sink** is an operation that passes data to another program which may decode it first (a shell command, for example), which is why cleaning a value before such a sink is only ever [conditional](#conditional). See [handoff](../40-detection/20-taint-sources.md#handoff).

### Global {#global}

Settings that apply to every machine of a product in your account, set on the Filters page. A machine's own setting overrides the global one; see [Scope](../40-detection/10-configure.md#scope).

### Impact tag {#impact-tag}

A short colored tag on an event, such as `sqli` or `xss`, naming the kind of attack the finding could allow; the color is that tag's severity. You can filter the events list by tag; see [Filtering](../50-events/30-filtering.md#tag).

### Install command {#install-command}

The one-line command the dashboard gives you to run on a computer, which installs the agent and links it to that machine. It works once and expires; see [Install](../30-machines/30-install.md#install-command).

### Label {#label}

A name and color you create and attach to events to sort them, such as "fixed" or "needs review". Labels work across all your events lists; see [Labels](../50-events/60-triage.md#labels).

### Machine {#machine}

One place where an EyalSec product runs and reports to your account, registered on the dashboard: usually a computer, server or container, and for some products a service, project or browser PC. Events are recorded per machine; see [Machines](../30-machines/10-machines.md).

### Machine limit {#machine-limit}

How many machines your plan lets you have. See [Machine limit](../20-account/90-plans.md#machine-limit).

### Map {#map}

A layout of the es-python events list that draws your events as a graph from sources through files to sinks, instead of a table. See [Events map](../50-events/90-events-map.md).

### Masking {#masking}

Replacing values that look like secrets (passwords, tokens, keys, URL passwords) with `[masked]` before an event is sent. See [Masking](../40-detection/30-event-context.md#masking).

### Mode {#mode}

What a [rule](#rule) does with the events it matches: **Show** or **Hide** (only change what you see), **Don't send** ([drop](#drop)) or **Raise** (block). See [Rules](../40-detection/40-rules.md#rule-mode).

## N to R {#n-r}

The terms from N to R.

### Neutralized {#neutralized}

The strongest [sanitization](#sanitized) result: EyalSec showed the value could not change what the risky operation does, for example because it contains none of the characters that operation treats as special, or because it was escaped by a function known to be safe for exactly that use. Only a neutralized event is [suppressed](#suppressed). An opened es-python event shows it as **Yes** under **Was it made safe?**.

### No plan yet {#no-plan}

The state of a newly registered account before EyalSec sets up a plan: you can sign in, but you cannot add machines or see events. Contact sales to get set up; see [No plan yet](../20-account/10-register.md#no-plan).

### Note {#note}

Text you write and attach to one event, for example what you found when you looked into it. See [Notes](../50-events/60-triage.md#notes).

### Old copy running {#old-copy}

A warning on a machine meaning a program from an earlier install of that machine is still running. It can no longer send events; restart it under the current install. See [Machine badges](../30-machines/10-machines.md#old-copy).

### Origin {#origin}

Where the untrusted data in an event came from, in more detail than the [source](#source): for example which connection or file it was read from, and for a file, who can change it. An opened es-python event shows it under **Where it came from**; see [Where it came from](../50-events/20-event-detail.md#origin).

### Plan {#plan}

What your account includes: which products, how many machines, how many events per month, and whether Raise is allowed. Plans are set up by EyalSec sales; see [Plans](../20-account/90-plans.md).

### Product {#product}

An EyalSec agent. This guide covers es-python, which watches Python programs.

### Public ID {#public-id}

A machine's shareable identifier, used by the dashboard and the API to refer to it. It reveals nothing secret, unlike the machine's [token](#token). See [Machines](../30-machines/10-machines.md).

### Quota {#quota}

The number of events (rows) each events list shows per calendar month on your plan. Repeats of an event already shown do not use it. Events past the quota are still recorded but stay hidden unless the quota is raised, and each new month starts with fresh room; see [Event quota](../20-account/90-plans.md#event-quota).

### Raise {#raise}

Blocking: instead of only reporting, the agent stops the risky operation, in es-python by raising a `RuntimeError` at that spot. It is the [rule](#rule) mode that puts a machine in [Report and Raise](#report-and-raise) for the operations it matches, and it must be enabled on your plan; see [Report and Raise](../40-detection/50-report-and-raise.md#raise).

### Report {#report}

Report mode records each flow of untrusted data into a sink as an event on the dashboard and lets the program keep running. It is the default for every machine; see [Report](../40-detection/50-report-and-raise.md#report).

### Report and Raise {#report-and-raise}

Report and Raise mode records the event and also stops the operation, raising a Python RuntimeError instead of running it. You turn it on with a [Raise](#raise) rule; see [Report and Raise](../40-detection/50-report-and-raise.md#raise).

### Repr {#repr}

Short for representation: the untrusted value itself, written out as text. An opened es-python event shows it twice, as **Value when the data came in** (`repr created`, how it looked when it entered the program) and **Value when it was used** (`repr found`, how it looked when it reached the [sink](#sink)). Comparing the two shows what your program did to it on the way. Some lists also show it in a **Value** column, and the whitelist and blacklist filters match against it; see [Event detail](../50-events/20-event-detail.md#repr).

### Row menu {#row-menu}

The menu you open by right-clicking an event, or with its **⋮** button, to label it, add a note, or block similar events. See [Row menu](../50-events/60-triage.md#row-menu).

### Rule {#rule}

A setting that decides what happens to events matching a pattern: show them, hide them, stop them being sent, or block the action. Rules can be global or per machine; see [Rules](../40-detection/40-rules.md).

### Rule template {#rule-template}

A saved set of rules you can apply to a machine or your global settings in one step. EyalSec provides some and you can make your own; see [Rule templates](../60-filters/20-rule-templates.md).

### Run {#run}

One start of a program, from launch to exit. es-python tags each event with its run, so you can pick a run on the events page and see only what that invocation did; see [Runs](../50-events/80-runs.md).

## S to Z {#s-z}

The terms from S to Z.

### Sanitized {#sanitized}

Data that your program made safe before using it, for example by escaping it or by passing it to a database as a parameter. EyalSec checks this for each event and reaches one of three results:

- **Neutralized**: the value provably could not cause harm where it was used. The event is [suppressed](#suppressed).
- **Conditional**: it was cleaned, but the cleaning holds only in some situations. The event stays visible.
- **Unknown**: nothing showed that it was made safe. This is the default, and the event is unchanged.

An opened es-python event shows the result in plain words under **Was it made safe?** (technical term `sanitization`). See [Was it made safe?](../50-events/20-event-detail.md#made-safe) and [Suppressed events](../50-events/50-suppressed-events.md).

### Saved search {#saved-search}

A set of events filters you saved under a name so you can load it again later. See [Saved searches](../50-events/70-saved-searches.md).

### Severity {#severity}

How serious an event is: **critical**, **high**, **medium**, **low** or **info**. EyalSec works it out from what the event shows, and you can filter by it; see [Severity](../50-events/10-events.md#severity).

### Sink {#sink}

A sink is a dangerous operation where untrusted data can do harm, such as running a shell command, sending a database query or evaluating code. The event's sink label (for example os system) says which operation it was. On the es-python events list it is the end of the row's sentence ("... reached a system command"), with the label itself in the smaller line underneath; see [How it works](../10-start/20-how-it-works.md#sink).

### Socket-only {#socket-only}

A badge on some older es-python machines that can watch only network data. New machines are never socket-only; see [Machine badges](../30-machines/10-machines.md#socket-only).

### Source {#source}

A source is a place where untrusted data enters a program, such as a network socket, a file, standard input or an environment variable. In the dashboard they are named in plain words with the technical key beside them: Network input (socket), Files read (file), Standard input (stdin) and so on. A machine you add starts with Network input and Files read on and every other source off. On the es-python events list the source is the start of the row's sentence ("Data from a network connection ..."); see [How it works](../10-start/20-how-it-works.md#source) and [Taint sources](../40-detection/20-taint-sources.md#names).

### Stack trace {#stack-trace}

The chain of function calls that led to the risky operation, so you can find the line in your code. An opened es-python event shows it as **Call path**. See [Call path](../50-events/20-event-detail.md#stack-trace).

### Status {#status}

Where a machine is in its setup: **created** (registered, not installed), **pending** (install started), **installed** (working) or **failed**. See [Status](../30-machines/10-machines.md#status).

### Suppressed {#suppressed}

An event hidden from the normal list because EyalSec found the data was made safe before it was used. Suppressed events are still stored; the **Show** control on the events page reveals them. See [Suppressed events](../50-events/50-suppressed-events.md#show).

### Taint {#taint}

EyalSec's word for [untrusted data](#untrusted-data): data that came from outside your program, such as network input or a file someone else can write. Data that carries it is called **tainted**, and a **taint source** is where it enters (see [source](#source)). EyalSec follows it through your program, including copies and pieces of it, to see whether it reaches a [sink](#sink); see [How it works](../10-start/20-how-it-works.md#taint).

### Taint tracking {#taint-tracking}

Taint tracking is a runtime technique that marks data from untrusted sources and follows it through every transformation until it reaches a dangerous operation. It is what es-python does while your program runs; see [How it works](../10-start/20-how-it-works.md#taint).

### Token {#token}

A machine's private credential, which its agent uses to prove which machine it is. It is never shown in the dashboard. Treat it like a password.

### Two-factor authentication {#two-factor}

A second step at sign-in, where you type a code from an authenticator app (or an emailed code, or a backup code) after your password. See [Two-factor authentication](../20-account/60-two-factor.md).

### Unique event {#unique-event}

The setting that decides when a new detection is "the same" as an earlier one and only raises its [count](#count), and when it opens a new row. See [Unique event](../40-detection/60-unique-event.md).

### Unset {#unset}

A source or setting left without an explicit choice on a machine, so it follows the global setting (or the agent's own default). See [Unset](../40-detection/10-configure.md#unset).

### Untrusted data {#untrusted-data}

Untrusted data, also called tainted data or taint, is any data a program received from outside, such as a network request or a file. It enters through a [source](#source); see [How it works](../10-start/20-how-it-works.md#taint).
