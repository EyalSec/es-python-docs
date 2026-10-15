# Getting help

How to reach EyalSec for support or for changes to your plan, and what to include so we can help quickly.

## Support {#support}

For questions, problems, or anything that is not working the way you expect, email **support@eyalsec.com**.

To report a security vulnerability in EyalSec itself, email **security@eyalsec.com**; the [security page](https://eyalsec.com/security#disclosure) explains how reports are handled.

Before you write, the [Troubleshooting](30-troubleshooting.md) page covers the most common problems, the [FAQ](20-faq.md) answers the usual questions, and the [Glossary](10-glossary.md) explains any term you are unsure of.

## Sales and your plan {#sales}

For a plan on a new account, more machines, a higher event quota, or Report and Raise, email **sales@eyalsec.com** or use [Book a live demo](https://eyalsec.com/contact) on the website. See [Plans](../20-account/90-plans.md) for what an account includes.

## What to include {#what-to-include}

A few details let us find the problem without a round of questions. Include what applies:

- your account's username (never your password, an API key, or an install command);
- the machine's name as shown on the [Machines](../30-machines/10-machines.md) page, and its product;
- roughly when it happened, and your time zone;
- what you did, what you expected, and what happened instead;
- the exact error message, copied as text;
- for an install problem, the installer's last lines, including the red line that says why it stopped;
- for an es-python problem, the output of `es-python -V` and [`eyalsec info`](../80-es-python/40-on-machine.md#info).

Before you paste output, check it for secrets such as passwords or tokens, and remove them.
