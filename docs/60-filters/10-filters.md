# Filters

The Filters page holds the standing settings for es-python: the taint sources and rules that apply to every machine, and what counts as a new event. This page walks through each part of it.

## The Filters page {#page}

Open it from **Filters** in the sidebar.

The page opens with a one-line description. Below that are these sections:

| Section | What it holds | Applies to |
|---------|---------------|------------|
| [Sources & rules](#global) | account-wide taint sources, event context and rules | your whole account |
| [Unique event](../40-detection/60-unique-event.md) | the fields that decide what counts as a new event | your whole account |
| [Web protection](#web-protection) | the request checks es-python runs in your web applications | every machine, unless a machine overrides it |

## Unique event {#unique-event}

**Unique event** decides when a new detection opens a new row in the events list and when it only adds to an existing row's count. It has its own page: see [Unique event](../40-detection/60-unique-event.md).

## Web protection {#web-protection}

**Web protection** (es-python) holds the request checks es-python runs in your web applications: how a client is identified, the rate limit, your blocked clients and auto-block, and the response checks. Settings here apply to every machine; a machine's Configure window can override them. See [Web protection](../40-detection/70-web-protection.md).

## Sources & rules for every machine {#global}

**Sources & rules** holds your global settings: the taint sources, event context and rules that apply to every machine, unless a machine has its own setting. They are the same controls as in a machine's [Configure window](../40-detection/10-configure.md), applied account-wide.

These settings belong to your whole account, not only to the product whose page you are on. The section heading names the product only to say which sources are listed.

It has the same parts as the Configure window:

- **Taint sources**, with **Set all sources**: which kinds of untrusted data every machine tracks. See [Taint sources](../40-detection/20-taint-sources.md) and [Unset](../40-detection/10-configure.md#unset).
- **Other** (es-python only): switches that sit with the taint sources but mark no data, such as **identity** and **handoff**. See [Other](../40-detection/10-configure.md#other).
- **Sent with each event** (es-python only): command line, environment variables and source code. See [Event context](../40-detection/30-event-context.md).
- **Suppressed events** (es-python only): whether events EyalSec proved safe are kept or discarded. See [Discard suppressed events](../50-events/50-suppressed-events.md#discard).
- **Rules**, with **Apply template…** and **Save as template…**: what happens to matching events on every machine. See [Rules](../40-detection/40-rules.md) and [Rule templates](20-rule-templates.md).

A machine's own taint setting overrides the global one; its own rules add to the global ones. See [Machine settings and account settings](../40-detection/10-configure.md#scope).

The first time this section loads, your global rules start with two **Don't send** rules. See [The rules every account starts with](../40-detection/40-rules.md#default-rules).
