# es-python user guide

es-python is the EyalSec Python runtime. You run your existing Python app with `es-python` instead of `python`, unchanged, and it follows untrusted data through the running program. When that data reaches a SQL query, a shell command, a deserializer, a file path or a dynamic import, it reports the flow to your EyalSec dashboard, or blocks it if you ask it to. It runs on Linux, with Python 3.9 to 3.14.

This guide covers es-python from your first install to working through its findings.

## Start here {#start}

- [What is EyalSec?](10-start/10-what-is-eyalsec.md): the idea, in a few minutes.
- [How EyalSec works](10-start/20-how-it-works.md): untrusted data, sources, sinks and events, in plain words.
- [Quick start](10-start/30-quick-start.md): from a new account to your first event.

## Running es-python {#running}

- [Running es-python](80-es-python/10-running-es-python.md), [the `es-python` command](80-es-python/20-es-python-cli.md) and [packages](80-es-python/30-packages.md).
- [es-python in CI](80-es-python/50-ci.md) and [in containers](80-es-python/60-containers.md).

## Working with findings {#findings}

- [Events](50-events/10-events.md), [event detail](50-events/20-event-detail.md) and [triage](50-events/60-triage.md).
- [Rules](40-detection/40-rules.md) and [Report and Raise](40-detection/50-report-and-raise.md).
- The [API](90-api/10-api.md), for scripts and your own tools.

## Comparisons and evidence {#compare}

- [Python RASP comparison 2026](python-rasp-comparison-2026.md): Aikido Zen, Datadog App and API Protection, Contrast Protect, PyRASP and es-python, side by side.
- [Python security tools in 2026](best-python-security-tools-2026.md): one tool per job, with the command to start with.
- [Evidence you can check](evidence.md): Django's security releases credit EyalSec, with the links.

## Getting help {#help}

Questions about your account go to [support@eyalsec.com](mailto:support@eyalsec.com); see [Getting help](95-help/40-help.md). To have a plan sized for your team, [book a live demo](https://eyalsec.com/contact).

## Find EyalSec

[Website](https://eyalsec.com) · [Python security guides](https://eyalsec.com/docs/python-security-guides) · [Live attack demo](https://vp.eyalsec.com) · [YouTube](https://www.youtube.com/@EyalSec) · [LinkedIn](https://www.linkedin.com/company/eyalsec/) · [X](https://x.com/eyalsec) · [Bluesky](https://bsky.app/profile/eyalsec.com) · [DEV](https://dev.to/eyalsec) · [Medium](https://medium.com/@eyalsec_team) · [HackerOne](https://hackerone.com/eyalsec) · [PyPI](https://pypi.org/project/es-python/)
