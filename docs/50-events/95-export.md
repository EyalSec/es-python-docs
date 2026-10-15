# Exporting events

You can download your events as a CSV or JSON file through the EyalSec API. This page explains how, and how to export exactly what the events page shows.

## How to export {#how}

There is no export button on the Events page; exports go through the API. One request returns every event that matches your filters as a CSV or JSON file, including the detail you see when you open a row (origin, stack trace and so on). You need an [API key](../20-account/70-api-keys.md#generate).

```bash
curl -s -X POST 'https://eyalsec.com/api/events_export?format=csv' \
  -H "X-API-Key: es2_EXAMPLE_KEY" \
  -H "Content-Type: application/json" \
  -d '{"view":"python","severity":["critical","high"],"from":"2026-09-01"}' \
  -o findings.csv
```

Use `format=json` for JSON. An empty body (`-d '{}'`) exports everything your account can see.

## Choosing what to export {#filters}

The request takes the same filters as the events list, and they mean the same thing, so the file holds the rows the page would show you. The most useful ones:

| Field | Same as on the page |
|-------|---------------------|
| `view` | the list: `python` |
| `from`, `to` | the [time range](40-advanced-search.md#time-range) (as a date or timestamp) |
| `machine` | the [Machine](30-filtering.md#machine) filter (the machine's name) |
| `severity` | the [Severity](30-filtering.md#severity) filter, a list |
| `sources` | the es-python [Source](30-filtering.md#source) filter, a list |
| `tags` | the [Tag](30-filtering.md#tag) filter, a list |
| `bucket` | [Show](50-suppressed-events.md#show): `live`, `suppressed` or `all` |
| `advanced` | the [conditions](40-advanced-search.md#conditions), for example a single [run](80-runs.md) |
| `sort` | [Sort](30-filtering.md#sort): `newest` (the default) or `severity`, the order of the rows in the file |

Your plan's monthly event quota and your blocked events apply to the export exactly as they do on the page.

## What the file contains {#contents}

Each row is one event, with its id, time, severity, product, machine, sink, source, value, count, page or context, origin, repr created, stack trace, whether it is suppressed and why, and its impact tags.

An export stops at 50,000 rows and says so: a CSV ends with a row starting `TRUNCATED`, and JSON has `"truncated": true`. Narrow the time range or the filters and export the rest in parts. With `"sort": "severity"`, a file that stops at the cap holds the most severe events.

## Other ways to get events out {#other}

To read events page by page, or to fetch one event's full detail, use the events API. The field reference, the response format and more examples are on [Events API](../90-api/20-api-events.md).
