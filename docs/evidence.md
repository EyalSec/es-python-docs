# Evidence you can check: Django's security releases credit EyalSec

es-python by EyalSec comes from a team whose security research is credited by name in Django's own security releases. Two Django SQL injection fixes, CVE-2024-42005 and CVE-2025-57833, each carry Django's thanks to Eyal Gabay of EyalSec for the report. Both credits are on djangoproject.com, so you can read them at the source.

## What Django published {#django}

| Date | CVE | Issue, in Django's words | Credit, in Django's words |
|------|-----|--------------------------|---------------------------|
| 6 August 2024 | CVE-2024-42005 | Potential SQL injection in `QuerySet.values()` and `values_list()` | "Thanks to Eyal Gabay of EyalSec for the report." |
| 3 September 2025 | CVE-2025-57833 | Potential SQL injection in `FilteredRelation` column aliases | "Thanks to Eyal Gabay (EyalSec) for the report." |

- [Django security releases, 6 August 2024](https://www.djangoproject.com/weblog/2024/aug/06/security-releases/)
- [Django security releases, 3 September 2025](https://www.djangoproject.com/weblog/2025/sep/03/security-releases/)

## What you can verify yourself {#verify}

1. Open each Django page above and search it for "EyalSec". The credit sits under the CVE it belongs to.
2. Check that the CVE number and the issue title on Django's page match the row in the table.
3. Look the two CVE numbers up in the public record: [CVE-2024-42005 at NVD](https://nvd.nist.gov/vuln/detail/CVE-2024-42005) and [CVE-2025-57833 at NVD](https://nvd.nist.gov/vuln/detail/CVE-2025-57833).

Everything on this page is a quotation from Django or a link to it.

## Thank you, Django {#thanks}

Our thanks to Django's security team. They handled both reports, shipped the fixes, and credit reporters in public, which is what lets you check this page.

## What es-python does with the same class of bug {#es-python}

Both CVEs are SQL injection. es-python follows untrusted data through a running Python program and reports the flow when that data reaches a SQL query, or blocks it if you ask it to. See [SQL injection in Python](88-python-security/25-python-sql-injection.md) and [Protect Django between a CVE and your upgrade](88-python-security/9995-django-cve-mitigation.md).

## Related guides {#related}

- [Python RASP comparison 2026](python-rasp-comparison-2026.md)
- [Best Python security tools in 2026](best-python-security-tools-2026.md)
- [Python security tools list](https://eyalsec.com/docs/python-security-tools) and the full [EyalSec guide](https://eyalsec.com/docs)
