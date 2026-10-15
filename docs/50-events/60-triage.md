# Triage

Triage is working through your events: marking what you have looked at, writing down what you decided, and hiding what you do not need to see again. This page covers labels, notes and every action in the row menu.

## The row menu {#row-menu}

Every event has a menu of actions. Right-click the row to open it, or press the **⋮** button at the end of the event's label. It works the same on the events list and on the events listed inside the [Map](90-events-map.md#drill-down). Press Escape or click elsewhere to close it.

The menu starts with **Mark** (your labels, **New label...**, **Manage labels...**) and **Comment...**. It then has a **Rule** group, which turns the event into a rule in any of the four rule modes. Items that cannot act on the event you clicked are left out, so the menu can be shorter on some rows.

## Labels {#labels}

Labels are your own coloured tags for events, such as "triaged", "false positive" or "ticket filed". They are shared across all your lists, so one set of labels covers every machine.

To put a label on an event, open its row menu and click the label under **Mark**; a tick shows it is on. Click it again to take it off. An event can carry several labels, and they appear as coloured chips on the row. To see only events with a label, pick it in the **Label** filter on the toolbar (see [Filtering](30-filtering.md#label)).

### New label {#new-label}

**New label...** in the row menu creates a label and puts it on that event in one step. Give it a name (up to 48 characters) and pick a colour: Amber, Cyan, Red, Green, Blue, Slate, Violet or Pink. Label names must be unique.

### Manage labels {#manage-labels}

**Manage labels...** in the row menu lists your labels. Change a name or colour and it is saved as soon as you leave the field; the chips on every event update with it. **Delete** removes a label after you confirm, and takes it off every event that carried it. That cannot be undone.

## Notes {#notes}

A note is a short comment you keep on an event, for the next person to look at it (or for you, next month): why it was checked, what was decided, the ticket number. Each event has one note, and events with a note show a ✎ marker on the row.

Choose **Comment...** in the row menu to write or edit it (up to 4,096 characters). The box opens with the current note, so you are editing it rather than replacing it. Save an empty note to delete it.

## Rule {#rule}

On es-python rows, the **Rule** group turns the event you are looking at into a rule for events like it, in one of the four [rule modes](../40-detection/40-rules.md#rule-mode): **Show (UI)**, **Hide (UI)**, **Don't send (drop)** or **Raise (machine)**. Picking a mode opens a short dialog with two choices:

- **Match events with the same**: the rule always matches this event's sink and taint source. Tick **Taint chain**, **Stack trace**, **Detail line** or **Origin** to also require that field to equal this event's. The boxes start ticked the way your [Unique event](../40-detection/60-unique-event.md) setting for that machine is, so by default the rule matches exactly what the list counts as this one event.
- **Applies to**: **This machine** makes the rule for the machine that sent the event, the same as adding it in that machine's [Configure](../40-detection/10-configure.md) window. **All machines** adds it to **Sources & rules** on the es-python [Filters page](../60-filters/10-filters.md#global).

Either way you can edit or remove the rule where it was added. A rule that matches extra fields says so under its pattern.

- **Raise (machine)** appears only when Raise rules are enabled for your account (see [Report and Raise](../40-detection/50-report-and-raise.md#availability)). It matches the sink only, because the machine decides before it can compare a chain or trace.
- **Don't send (drop)** asks you to confirm first, because a dropped event is never stored. A Don't send rule with extra fields is applied when the event reaches EyalSec.
- Adding an all-machines rule that already exists, with no extra fields, adds nothing.


## A triage routine {#routine}

One way to work through a busy list:

1. Filter to **Critical** and **High** with the [Severity](30-filtering.md#severity) filter.
2. Open each event and read [What this means](20-event-detail.md#what-this-means).
3. Label it (for example "fixed", "accepted" or "false positive") and add a note saying why.
4. For findings that are expected and harmless, hide them: **Rule > Hide (UI)**.
5. Filter by label later to check what is still open, and save the view as a [saved search](70-saved-searches.md).
