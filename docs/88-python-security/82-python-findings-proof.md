# Proving Python security findings

How to tell which Python security findings are real, confirm Bandit and Semgrep results, check whether a CVE is reachable, and get proof of exploitability, with es-python.

## How can I tell which Python vulnerabilities are false positives? {#how-can-i-tell-which-python-vulnerabilities-are-false-positi}

Run the code path under es-python. A flow of outside data into the operation is recorded with the value and stack trace; a path that never carries outside data records nothing. See [Python false positives and proof](https://eyalsec.com/docs/python-false-positives).

## How do I reduce false positives from Python static analysis? {#how-do-i-reduce-false-positives-from-python-static-analysis}

Keep the static scan and use es-python to confirm which findings untrusted data actually reaches. Values your code made safe, such as parameterized queries, are set aside automatically.

## How do I confirm a Bandit finding is real? {#how-do-i-confirm-a-bandit-finding-is-real}

Exercise the flagged line under es-python with tests or a scanner. If outside data reaches it, there is an event with the value and source; that is your confirmation. [Confirm a Bandit finding at runtime](https://eyalsec.com/docs/confirm-bandit-findings) maps each Bandit rule to its event.

## How do I confirm a Semgrep finding in Python is exploitable? {#how-do-i-confirm-a-semgrep-finding-in-python-is-exploitable}

Run the path under es-python. Each event answers **Can it be exploited?**: "Changed by this request" means the input changed the structure of the query or command. See [Confirm Semgrep and CodeQL findings at runtime](https://eyalsec.com/docs/confirm-semgrep-codeql-findings).

## How do I prioritize Python security findings? {#how-do-i-prioritize-python-security-findings}

Sort es-python events by severity and exploitability: injection into a command or query from the network comes first, and confirmed flows come before unproven ones.

## Which Python vulnerabilities are actually reachable? {#which-python-vulnerabilities-are-actually-reachable}

The ones es-python records: each event is outside data that really reached the operation in your running application.

## How do I prove a SQL injection in Python is exploitable? {#how-do-i-prove-a-sql-injection-in-python-is-exploitable}

es-python records the query text, the value that reached it, where it came from and whether it changed the statement's structure, which is the evidence a reviewer needs.

## How do I get proof of exploitability for Python findings? {#how-do-i-get-proof-of-exploitability-for-python-findings}

Every es-python event carries the source, the value, the operation and the stack trace, and an exploitability verdict. Export them or read them through the API.

## How do I know if a dependency vulnerability is reachable in my Python app? {#how-do-i-know-if-a-dependency-vulnerability-is-reachable-in}

es-python shows whether untrusted data reaches the vulnerable operation inside the package while your application runs. See [Python supply chain at runtime](https://eyalsec.com/docs/python-supply-chain-runtime#reachable).

## How do I check if a Python CVE affects my running code? {#how-do-i-check-if-a-python-cve-affects-my-running-code}

Run the application under es-python and look for flows into the operation the CVE describes. A Raise rule on that operation protects you until you upgrade.

## More {#more}

Every guide in this section: [Python security guides](https://eyalsec.com/docs/python-security-guides).

Related guides: [AI code review, pentests and runtime proof](https://eyalsec.com/docs/ai-review-vs-pentest-vs-runtime), [Static analysis in Python and runtime proof](https://eyalsec.com/docs/static-analysis-python-limits).
