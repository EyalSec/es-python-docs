# README badges

es-python is RASP and IAST for Python, and two badges let a project's README show readers that it runs, or is tested, under es-python. This page has copy-paste snippets for Markdown, HTML and shields.io.

## Which badge fits {#which}

Pick the one that describes what your project actually does today.

![protected by es-python](../img/protected-by-es-python.svg)

**Protected by es-python**: your service runs under es-python where it is deployed, so es-python follows untrusted input to the queries, commands and file paths it reaches, and reports each flow or stops it, depending on your [settings](../40-detection/50-report-and-raise.md).

![tested with es-python](../img/tested-with-es-python.svg)

**Tested with es-python**: your test suite runs under es-python, for example in [CI](50-ci.md), so a flow your tests exercise is reported before the code ships.

A badge is a statement to your readers. If the project stops running under es-python, take the badge down with it.

## Markdown {#markdown}

Paste one of these into `README.md`. Each badge links to a page on eyalsec.com, so a reader who wonders what it means can find out in one click.

```markdown
[![Protected by es-python](https://eyalsec.com/static/badges/protected-by-es-python.svg)](https://eyalsec.com/)
```

```markdown
[![Tested with es-python](https://eyalsec.com/static/badges/tested-with-es-python.svg)](https://eyalsec.com/docs/ci)
```

## HTML {#html}

For a README written in HTML, a docs site or a project page:

```html
<a href="https://eyalsec.com/"><img src="https://eyalsec.com/static/badges/protected-by-es-python.svg" alt="Protected by es-python" height="20"></a>
```

```html
<a href="https://eyalsec.com/docs/ci"><img src="https://eyalsec.com/static/badges/tested-with-es-python.svg" alt="Tested with es-python" height="20"></a>
```

## shields.io {#shields}

If your README already uses [shields.io](https://shields.io) badges, the same two badges are available as shields.io endpoint files, so they match the style of the badges next to them. Add `&style=flat-square`, `&style=for-the-badge` or any other shields.io option to the URL.

```markdown
[![Protected by es-python](https://img.shields.io/endpoint?url=https%3A%2F%2Feyalsec.com%2Fstatic%2Fbadges%2Fprotected-by-es-python.json)](https://eyalsec.com/)
```

```markdown
[![Tested with es-python](https://img.shields.io/endpoint?url=https%3A%2F%2Feyalsec.com%2Fstatic%2Fbadges%2Ftested-with-es-python.json)](https://eyalsec.com/docs/ci)
```

The endpoint files themselves are at `https://eyalsec.com/static/badges/protected-by-es-python.json` and `https://eyalsec.com/static/badges/tested-with-es-python.json`.
