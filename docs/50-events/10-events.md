# Events

The Events page lists everything EyalSec has detected on your machines. The list opens with the most severe events first. This page explains how the lists are organised, what each column means and how repeats are counted.

## What an event is {#what}

An event is one finding: untrusted data reached a risky operation in a program EyalSec watches. Each row names the operation (the [sink](../10-start/20-how-it-works.md#sink)), where the data came from (the [source](../10-start/20-how-it-works.md#source)), how serious it is and how many times it has happened.

Nothing on this page changes what is stored. Filters, the Map layout and the Show control only change what you see. To stop recording something, or to hide it for good, use [rules](../40-detection/40-rules.md) and the [Filters page](../60-filters/10-filters.md).

## The count in the sidebar {#count}

The number beside **Events** in the sidebar is how many events the list can show you right now. It already has your plan's monthly event quota and the current **Show** setting applied, so it never promises rows the list cannot display.

The count does not follow the toolbar filters (machine, severity, time and so on): it is the size of the whole list. It refreshes about once a minute while the page is open.

## Reading the table {#table}

The es-python list opens with the most severe events first (critical, then high, medium, low and info, newest first within each). Change it with [Sort](30-filtering.md#sort). The table loads 100 rows at a time and fetches more as you scroll, so you can keep scrolling without paging. When you reach the end, the last row says **end of results**, and if your plan limits the list it also says how many events your plan shows.

Click a row to open it in place (see [Event detail](20-event-detail.md)). Right-click it, or press its **⋮** button, for the [row menu](60-triage.md#row-menu). On a narrow screen each row turns into a card with the column names beside each value.

Very long values (a minified script URL, say) are shortened to their start and end with a **[+N chars]** marker in the middle. Click the marker to show the whole value.

### Time {#time}

When the event last happened, in your time zone (the zone is shown in the column header and set in [Settings](../20-account/40-settings.md#time-zone)). A repeat of an event moves it back to the top of the list with the new time.

### Severity {#severity}

How serious the finding is: **Critical**, **High**, **Medium**, **Low** or **Info**. EyalSec works it out on the server from two things: how easily an attacker can control the source (a network request is worse than a file only you can write) and how much damage the sink can do (running a command is worse than writing a log line).

The severity also colours the row's left edge. Some findings have their severity lowered by one level because the data passed through a sanitizer that only protects it in some situations; findings that were fully made safe are hidden instead (see [Suppressed events](50-suppressed-events.md)).

### Machine {#machine-column}

The machine that reported the event, by the name it has on the [Machines page](../30-machines/10-machines.md).

By default, the same finding on two of your machines is one row, and this column shows the machine that reported it most recently. To keep each machine's findings apart, turn on **Machine** in [Unique event](../40-detection/60-unique-event.md#machine).

### Event {#event-column}

On es-python the Event column reads as a sentence: where the data came from, and what the program did with it. For example:

> Data from a network connection reached a system command
>
> `socket → os system`

The smaller line underneath holds the same facts in technical terms: the [taint source](../40-detection/20-taint-sources.md) (`socket`), an arrow, and the sink label (`os system`). The source name is the one the [Configure](../40-detection/10-configure.md) window and a rule's Source field use, so you can copy it straight into a rule. When an event has no recorded source the sentence starts with "Untrusted data", and the smaller line shows the sink label alone. A few operations have no sentence yet; those rows show the sink label on its own, as before.

The sentence is worked out from the sink label alone. The opened row can say a little more, because it also reads the call path: see [What happened](20-event-detail.md#where). It never names the line of code on the collapsed row; open the row for the call path, or turn on [Source code](../40-detection/30-event-context.md#source-code) to see the lines themselves.

Next to the sentence are small markers:

| Marker | Meaning |
|--------|---------|
| Coloured pills (`sqli`, `xss`, `command injection`, ...) | The [impact tags](#impact-tags): the class of vulnerability |
| A number | The [count](#repeats): how many times this event has happened |
| **Suppressed** | The event was proven safe (only shown when Show includes suppressed events) |
| Coloured chips | Your own [labels](60-triage.md#labels) |
| ✎ | You wrote a [note](60-triage.md#notes) on this event |
| **⋮** | Opens the [row menu](60-triage.md#row-menu) |

Hover the sink label to see its full text. Open the row to see the program call behind it (the Python function, such as `os.system()`). The **What do these terms mean?** link in the column heading opens the [glossary](../95-help/10-glossary.md).

### File {#file-column}

On es-python, the file the program wrote to, for events that are a file write. It is a dash for every other event. The full destination, and whether other users can read it, is in the event detail.

## Repeats and the count {#repeats}

EyalSec does not store one row per occurrence, which would flood the list. Identical findings are grouped into one row, and the number on the row counts how many times it happened. A high count means something keeps hitting that code path.

By default two findings are the same event when they reach the same sink, carry the same chain of steps from the source, and have the same detail line (for example the same file path or regular expression). You can make this finer or coarser for your account and per machine with [Unique event](../40-detection/60-unique-event.md).

When the list is narrowed to a single [run](80-runs.md), the number shows that run's own occurrences instead of the all-time total. Hover it to see which of the two you are looking at.

## Impact tags {#impact-tags}

Every event carries one to three impact tags, the coloured pills beside the sink: the vulnerability class of the flow, such as `sqli`, `xss`, `command injection` or `path traversal`. They answer "what does an attacker get from this?", which the sink name alone does not.

A tag's colour is the severity of that class in general, not of this event. A command-injection tag stays red on an event graded Low because its source is trusted. On a suppressed event the tags lose their colour. To show one class only, use the **Tag** filter (see [Filtering](30-filtering.md#tag)).

## The event tally {#tally}

Under the toolbar, a short line says how many events this list holds, for example **1,234/5,000 events in this view this month**. The second number is your plan's limit for this list. See [Plans](../20-account/90-plans.md#event-quota).

## Live updates {#live}

The list reloads itself every two seconds, so new events appear without refreshing the page. The **Live · 2s** button in the toolbar shows this. Click it to pause (it then reads **Paused**) and click again to resume.

To keep the list still while you read, the automatic reload waits while you have a row open, a menu open, the pointer over the list, or have scrolled down past the first screen. It catches up as soon as you are done. It also pauses while a slow search is still working through your history.

## Where to go next {#next}

- [Event detail](20-event-detail.md): everything inside an opened row.
- [Filtering](30-filtering.md) and [Advanced search](40-advanced-search.md): narrowing the list.
- [Triage](60-triage.md): labels, notes and the row menu.
- [Events map](90-events-map.md): es-python events drawn as a graph.
