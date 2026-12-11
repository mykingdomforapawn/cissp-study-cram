An **injection attack** sends the application input that the application then **treats as code or commands** and passes to an interpreter: a database, an operating system shell, a script engine, a directory. The root flaw is always the same: **data and instructions are mixed**, and untrusted input is not kept on the data side. The coding flaw is in [[Common Architecture Flaws]], the fixes are in [[Application Security Controls]], and scanners that look for it are in [[Vulnerability Scanning]].

## SQL Injection

The attacker places SQL syntax in an input field, URL, or cookie, starting with the **single quote** that ends a string in the query, so that the application builds a query that does more than intended: bypassing a login (`' OR '1'='1`), reading other tables, changing or deleting data, or in the worst case running commands on the database server. The database is the target, the web application is only the path in (see [[Database Security]]).

- **In-band** — the results come straight back in the page, including error messages that reveal the database structure. This is why verbose errors are dangerous (see [[Software Assurance and Failure Handling]]).
- **Blind SQL injection** — the application shows **no data and no errors**, so the attacker infers the answer one bit at a time from indirect signals:
  - **Content-based** — asks a true/false question and watches whether the **page content differs** between a true and a false result.
  - **Timing-based** — asks a question whose true branch makes the database **pause** (a deliberate delay) and measures the **response time**. Works even when the page looks identical either way.

Blind techniques are slow and automated (tools such as `sqlmap`), and a quiet application is not a safe one.

## Code Injection

The attacker supplies input that the application **evaluates as program code** in its own language, for example through a function that executes a string (`eval`), an unsafe template, or deserialization of untrusted data. The injected code runs **inside the application with its privileges**. The same pattern appears in **LDAP, XML/XPath, and expression-language injection**, each aimed at a different interpreter.

## Command Injection

Input is passed to an **operating system shell**, so the attacker appends their own commands using separators such as `;`, `|`, or `&&`. A feature that "pings an address" or "converts a file" by calling a system command becomes remote command execution with the **privileges of the web server or service account**. Running services with least privilege limits the result.

## Defenses

- **Do not build interpreter commands from input.** Use **parameterized queries** and **stored procedures** for SQL, and library calls instead of shell commands (see [[Application Security Controls]]).
- **Validate input** on the server against an **allowlist** of type, length, and format, and encode output.
- **Least privilege** for the database and service accounts, so a successful injection reaches little.
- **Generic error messages** to users, with detail in a protected log.
- **WAF** as a compensating control, and **testing** with static analysis, dynamic scanning, and fuzzing (see [[Dynamic Testing and Fuzzing]]).

## Key Points

- **Injection happens when untrusted input is executed as code**; the cure is to keep data and instructions separate.
- **Blind SQL injection: content-based compares page differences, timing-based measures response delay.**
- **SQL targets the database, command injection targets the OS, code injection targets the application's own interpreter.**
- **Parameterized queries are the primary fix**; input validation and least privilege back them up.
