# Python false positives and proof

Most of a security team's time goes to deciding which findings matter. This page explains how to confirm a Bandit or Semgrep finding, check whether a dependency CVE is reachable, and prioritise Python findings with evidence instead of guesses, using es-python.

## Why static findings need confirming {#why}

Static analysis tools such as Bandit, Semgrep, CodeQL and SonarQube read your code and flag lines that could be dangerous. They are valuable because they see code before it runs. What they cannot know is whether outside data actually reaches the line in your deployed application, and whether it can change what the line does. That is the question es-python answers.

## Confirming a finding {#confirm}

Run the code path the finding points to under es-python: your test suite, a scanner, or normal traffic. If untrusted data reaches that operation, es-python records an event with the value, the source and the stack trace. If it does not, nothing is recorded for that path.

Each event also answers **Can it be exploited?**:

| Answer | What it means |
|--------|---------------|
| Changed by this request | the input changed the structure of the query or command: confirmed |
| Treat as exploitable | no proof covers every input on this path: plan a fix |
| Proven safe | every input on this path is encoded so it cannot change the operation |
| The program's own data | the value came from the program itself, not from outside |

Use the [Exploitability](https://eyalsec.com/docs/filtering#exploitability) filter to list the confirmed ones first. Rule by rule: [Confirm a Bandit finding at runtime](https://eyalsec.com/docs/confirm-bandit-findings) and [Confirm Semgrep and CodeQL findings at runtime](https://eyalsec.com/docs/confirm-semgrep-codeql-findings).

## Is this CVE reachable in my application? {#cve}

A dependency scanner tells you a vulnerable package version is installed. es-python shows whether untrusted data reaches the vulnerable operation in that package while your application runs, because it watches library code the same way as yours. A flow into the vulnerable call is evidence the CVE matters for you; you can block that operation with a Raise rule until you upgrade.

## Fewer findings to read {#fewer}

Values your code made safe, such as parameterized queries, are recognised and set aside. Repeats fold into one event with a count. Severity puts injection into a command or query from the network at the top. The result is a short list where each line is a flow that really happened. See [Severity](https://eyalsec.com/docs/events#severity) and [Suppressed events](https://eyalsec.com/docs/suppressed-events).
