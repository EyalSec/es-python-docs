# Unique event

The Unique event setting decides when a new detection opens a new row in your events list and when it only adds to the count of an existing one. This page explains each field you can choose, how to set it for one machine, and what it cannot change after the fact.

## What counts as a new event {#what}

When a detection matches an event you already have, EyalSec adds one to that event's count instead of adding a row. The Unique event setting is the list of fields that decide whether two detections match. It is on the [Filters](../60-filters/10-filters.md) page, under **Unique event**.

Fewer fields means fewer, busier rows: the same problem reported a thousand times is one row with a count of 1000. More fields means more rows, each more specific. See [grouping and count](../50-events/10-events.md#count) for how rows and counts appear in the list.

Grouping does not change what you pay: billing counts every detection, however it is grouped. It does change how fast you use your [event quota](../20-account/90-plans.md#event-quota), which counts rows, so more fields means more rows and the quota fills sooner.

## The fields {#fields}

Three fields are always used and cannot be switched off: **Your account**, **Product** and **Sink** (the operation the data reached). They are shown ticked and greyed out, marked **always**. On top of them you can tick any of the five optional fields below. Each tick saves as soon as you make it.

| Field | Two detections are different events when they differ in |
|-------|----------------------------------------------------------|
| [Taint chain](#taint-chain) | the path the data took to reach the sink |
| [Detail line](#detail-line) | the page URL or origin token the detection carries |
| [Stack trace](#stack-trace) | the call path that reached the sink |
| [Machine](#machine) | the machine that reported it |
| [Origin](#origin) | the detail of where the data came from |

The default is **Taint chain** plus **Detail line**. It is what every account uses until someone changes it.

### Taint chain {#taint-chain}

**Taint chain** separates detections where the same sink was reached by a different chain of assignments: the same operation fed by different data paths becomes separate events. It is on by default.

Switch it off to group every detection at a sink into one row regardless of how the data got there.

### Detail line {#detail-line}

**Detail line** separates detections by the extra detail line each one carries, such as the origin token of an es-python event. It is on by default.

Switch it off if one operation reached from many pages or inputs should be a single row.

### Stack trace {#stack-trace}

**Stack trace** separates detections by the call path that reached the sink. One sink reached from twenty different call paths becomes twenty events instead of one. It is off by default.

Turn it on when you need to fix every caller separately. Without it, a row shows the [stack trace](../50-events/20-event-detail.md#stack-trace) of its most recent detection only.

### Machine {#machine}

**Machine** keeps your machines apart. Without it, the same detection on two of your machines is one row, and its count covers both. It is off by default.

Turn it on when you want a separate row per machine, for example to see which hosts still show a problem after a fix has been rolled out to some of them.

### Origin {#origin}

**Origin** separates detections by the detail of where the untrusted data came from (the event's [origin](../50-events/20-event-detail.md#origin) block, such as the file or network peer). It is off by default.

Without it, a row keeps the origin of its most recent detection only.

## Applies to: one machine or the whole account {#applies-to}

**Applies to** chooses which setting you are looking at. **All machines (account default)** is the setting for every machine of this product; picking a machine shows that machine's own setting. A machine with its own setting uses it instead of the account default.

- The same control is in each machine's [Configure](10-configure.md) window, set to that machine.
- The list shows the machines of the product whose Filters page you are on.
- A machine with no setting of its own shows **following the account default** next to the picker.
- There is no Save button. A change is stored the moment you tick or untick a field, and the page confirms with *"Saved"*.
- The events page's [Rule dialog](../50-events/60-triage.md#rule) starts its match boxes from this setting.

## Reset to default {#reset}

**Reset to default** removes the setting of the scope you are looking at, so it goes back to inheriting. For a machine, that means following the account default again; for the account default, it means the built-in default (Taint chain plus Detail line).

The button appears only when the scope has a setting of its own.

## What it cannot change {#caveats}

The setting applies to detections recorded from the moment you change it. It does not regroup events that are already stored, in either direction.

Turning a field on later does not recover the past. When detections merge into one row, only the most recent one's stack trace and origin are kept, so the others were never stored and nothing can split them apart afterwards. If you think you will want a field, turn it on early.

After you change the setting, a detection that used to merge into an existing row may open a new row instead, because rows written under the old setting and the new one are kept apart. Your older rows stay as they were.
