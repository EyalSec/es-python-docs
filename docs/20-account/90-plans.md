# Plans and limits

This page explains what your EyalSec plan sets: how many machines you can add, how many events each list shows, and whether you can block actions with Raise. It also covers how to get more.

## What a plan sets {#includes}

Your plan is set for your account by EyalSec. Most of EyalSec works the same on every plan; a plan decides four things.

| Setting | What it controls |
|---|---|
| [Machine limit](#machine-limit) | How many machines you can add. |
| [Event quota](#event-quota) | How many events each events list shows per calendar month. |
| [Raise](#raise-gate) | Whether you can add rules that block actions, not only report them. |

There is no self-service upgrade button and no billing page in the dashboard. To change any of these, email [sales@eyalsec.com](mailto:sales@eyalsec.com); see [How to get more](#get-more).

## A new account has no plan yet {#no-plan}

An account you register yourself starts with no plan: it can sign in, but its machine limit and event quota are both zero. Every dashboard page shows a banner saying so, and adding a machine is refused with this message:

```
Your account has no active plan yet, so it cannot add machines.
Book a live demo or email sales@eyalsec.com to get set up.
```

Email [sales@eyalsec.com](mailto:sales@eyalsec.com) to [book a live demo](https://eyalsec.com/contact) and have your plan sized. An account created from an [invitation](10-register.md#invite) usually arrives with its plan already set.

## Machine limit {#machine-limit}

The machine limit is how many es-python machines you can have.

Every machine you have added counts, whether or not it is installed yet. The line above the list on the Machines page shows how many you are using, for example `3/5 machines`.

When you try to add a machine past the limit, it is refused with:

```
Machines in use: 5 of 5. Email sales@eyalsec.com to add more.
```

The number is your limit. Deleting a machine you no longer need frees its slot straight away; see [Delete a machine](../30-machines/50-manage-machines.md#delete). To raise the limit, contact sales.

## Event quota {#event-quota}

The event quota is how many events (rows in the list) each events list shows per calendar month. It is a display cap: it limits what you see in the list, not what EyalSec collects and not what you pay.

- **Rows, not repeats.** The quota counts event rows. A repeat of an event that is already shown only raises that row's [count](../50-events/10-events.md#count) and uses no quota. How finely events are split into rows is your [Unique event](../40-detection/60-unique-event.md) setting, so a finer setting fills the quota sooner.
- **Per month.** Each calendar month starts fresh, counted by when an event was first seen. The first events of a month are shown, up to the quota; events past that are kept but not shown. They stay hidden after the month ends, while the new month starts with fresh room.
- **Nothing is deleted.** Events past the quota are stored. If your quota is raised, they appear.

When you scroll to the end of a list, the footer reminds you of the quota, for example "Your plan shows the first 5,000 events in this view each month." A raise lifts the quota on every list at once.

### What you pay for {#billing}

Your bill is based on the machines you have and on detections. A detection is each time EyalSec reports untrusted data reaching a sink, including repeats that only raise an existing event's count. It is not based on how many rows your list shows.

So the event quota and how finely events are grouped (which you choose under [Unique event](../40-detection/60-unique-event.md)) change what you see, never what you pay. Events a **Don't send** rule drops are never sent, so they are not detections. Raise, where enabled, is priced on top. The public [pricing page](https://eyalsec.com/pricing) explains how machines and detections are priced.

## Raise {#raise-gate}

Raise lets a rule block a risky action instead of only reporting it: the program gets an error and the action does not run. It must be enabled on your account before you can add a Raise rule.

Until it is, adding a Raise rule is refused with:

```
Raise rules are not on your plan yet. Email sales@eyalsec.com to add them.
```

Email [sales@eyalsec.com](mailto:sales@eyalsec.com) to have it enabled. Reporting works on every account either way. How Raise works is on [Report and Raise](../40-detection/50-report-and-raise.md), and Raise rules on [Rules](../40-detection/40-rules.md#mode-raise).

## How to get more {#get-more}

To raise your machine limit or event quota, or enable Raise, email [sales@eyalsec.com](mailto:sales@eyalsec.com) and say what you need. EyalSec changes it for you.

## When changes take effect {#when-changes-apply}

Plan changes take effect on the dashboard at your next page load or request: a higher machine limit unlocks, Raise becomes available. You do not need to sign out or reinstall anything on your machines.

The agents on your machines are the one exception. When es-python is switched off for an account, its agents can keep sending events for up to a minute before they are refused. For any other question about your account, email [support@eyalsec.com](mailto:support@eyalsec.com); see [Getting help](../95-help/40-help.md).
