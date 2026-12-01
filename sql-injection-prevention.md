# SQL Injection Prevention Cheat Sheet

> **Only scan/test systems you own or have written permission to test.**

SQL injection (CWE-89, OWASP A05:2025 Injection) happens when an app pastes user input into the text of a database query, so the input can change the query. The root cause fits in one line: **code and data travel in the same string.** The fix: parameterized queries.

## Contents

- [How it happens](#how-it-happens)
- [Vulnerable vs parameterized: Python](#vulnerable-vs-parameterized-python)
- [Vulnerable vs parameterized: PHP (PDO)](#vulnerable-vs-parameterized-php-pdo)
- [ORDER BY, table and column names](#order-by-table-and-column-names)
- [ORMs and stored procedures](#orms-and-stored-procedures)
- [Find it in your own code](#find-it-in-your-own-code)
- [Types of SQL injection](#types-of-sql-injection)
- [Defense in depth](#defense-in-depth)
- [Common mistakes](#common-mistakes)

## How it happens

| Step | What happens |
|---|---|
| 1. Input arrives | a form field, URL parameter, header, cookie or JSON value |
| 2. The app builds SQL as a string | input glued into the query text with `+`, `.` or an f-string |
| 3. Input changes the structure | a quote ends the value; what follows is parsed as SQL |
| 4. The database obeys | with the app's own privileges |

**Break step 2 and steps 3 and 4 never happen.**

Conceptual illustration: if an app pastes the textbook test string `' OR '1'='1` between quotes, the first quote closes the value and the rest adds an always-true condition, so the `WHERE` clause matches every row:

```sql
SELECT id, email, status FROM orders WHERE tracking_code = '' OR '1'='1'
```

With a parameterized query, the same text is just a literal value to look for, and nothing matches.

## Vulnerable vs parameterized: Python

```python
# VULNERABLE: the f-string pastes user input into the SQL text
rows = con.execute(
    f"SELECT id, email, status FROM orders WHERE tracking_code = '{code}'"
).fetchall()
```

```python
# SAFE: fixed SQL text, the value travels separately
rows = con.execute(
    "SELECT id, email, status FROM orders WHERE tracking_code = ?",
    (code,),
).fetchall()
```

## Vulnerable vs parameterized: PHP (PDO)

```php
<?php
// VULNERABLE: user input glued into the SQL string
$sql = "SELECT id, email, status FROM orders WHERE tracking_code = '" . $_GET['code'] . "'";
$rows = $pdo->query($sql)->fetchAll(PDO::FETCH_ASSOC);

// SAFE: placeholder in the SQL, value passed to execute()
$stmt = $pdo->prepare('SELECT id, email, status FROM orders WHERE tracking_code = :code');
$stmt->execute(['code' => $_GET['code'] ?? '']);
$rows = $stmt->fetchAll(PDO::FETCH_ASSOC);
```

**The rule that keeps it working:** the query string must always be a hard-coded constant, never containing variable data from any origin, even data you think you trust. Prepared statements protect you only if no other part of the query is built from unescaped input.

The OWASP Query Parameterization Cheat Sheet has the same pattern for Java, .NET, Ruby, Perl, Rust and more.

## ORDER BY, table and column names

Placeholders only stand in for **values**. Sort columns, sort direction and table names can't be bound, so map the user's choice to a fixed list in your code:

```python
SORT_COLUMNS = {"date": "created_at", "status": "status"}

column = SORT_COLUMNS.get(request_sort, "created_at")   # unknown key -> default
direction = "DESC" if request_dir == "desc" else "ASC"

sql = f"SELECT id, status FROM orders WHERE customer_id = ? ORDER BY {column} {direction}"
rows = con.execute(sql, (customer_id,)).fetchall()
```

The f-string is safe here only because `column` and `direction` can hold nothing but strings you wrote. The user picks a key; the code supplies the SQL.

## ORMs and stored procedures

| Tool | Safe when | Still vulnerable when |
|---|---|---|
| ORM | you use the query builder or named parameters | you build raw queries or filters with `+` (OWASP's example: a Hibernate HQL query) |
| Stored procedure | the call's arguments are bound | dynamic SQL is concatenated **inside** the procedure |
| Client-side library | parameterization happens server-side | the library just builds queries with string concatenation |

**Binding is not authorization.** Parameter binding stops input from changing SQL syntax, but it doesn't decide whether the caller may access the matching record. That's an access-control check (IDOR, OWASP A01).

## Find it in your own code

Read-only first pass for code review; run it in your own repository:

```bash
grep -rnEi --include='*.py' --include='*.php' --include='*.js' --include='*.java' \
  "(select|insert|update|delete)[^;]*[\"'] *(\+|\.)|f\"(select|insert|update|delete)" .
```

- Lists lines where an SQL keyword sits next to `+`, `.` concatenation or a Python f-string.
- Expect false positives (it also flags the safe allow-list query above).
- Misses queries split across lines or built in helper functions: a starting list, not a verdict.
- Check each hit by hand; also review query construction in stored procedures.
- Add SAST, DAST or IAST tools to your CI/CD pipeline.

Automated attack tools can damage data: keep them inside your lab.

## Types of SQL injection

| Type | How the result leaks | What stops or limits it |
|---|---|---|
| In-band: error-based, UNION-based | data or a database error appears in the app's response | parameterized queries; generic error pages, details only in logs |
| Blind: boolean-based, time-based | inferred from different responses or delays | parameterized queries |
| Out-of-band (OAST) | the database contacts an outside server (e.g. via DNS) | parameterized queries; block outbound traffic from the database server |
| Second-order (stored) | input saved safely, later read back and concatenated | parameterize **every** query, including ones using data from your own database |

No visible output (blind) is no comfort: it just means slower extraction.

**Possible impact** (depends on database and privileges): read, change or delete data, run database admin operations, read or write files and, in some cases, run OS commands. The privileges of the app's database account set the ceiling.

## Defense in depth

| Defense | Role | In practice |
|---|---|---|
| Parameterized queries | primary | placeholders for every data value, in every query, incl. stored procedures' internal SQL |
| Allow-list for structure | primary | column/table names and ASC/DESC picked from values written in code |
| Manual escaping | strongly discouraged | rules differ between databases; replace with parameter binding |
| Least privilege | hardening | one DB account per app, no DBA/admin rights; read-only where possible; views to hide columns; DBMS not running as root or SYSTEM |
| Input validation | complement | catches bad formats early, but "not a complete defense"; keep binding values |
| Generic error messages | our advice | log database errors server-side; don't show them to users |
| Review and testing | detection | code review of query building, OWASP Web Security Testing Guide, SAST/DAST in CI/CD |

## Common mistakes

- **Escaping quotes by hand** instead of binding parameters.
- **Trusting validation**: a value that passes your format check is still not safe to concatenate.
- **Trusting data from your own database** (second-order injection).
- **Binding values but concatenating structure** (sort column, table name) without an allow-list.
- **Raw queries inside an ORM** or dynamic SQL inside a stored procedure.
- **Showing database errors to users**, which helps error-based attacks.
- **Connecting as an admin account**, which raises the ceiling of any successful injection.
- **Treating parameterization as access control**: a valid ID still needs an ownership check.

Found a flaw by accident on someone else's site? Stop and report it to the owner, ideally through their vulnerability disclosure policy.

---

Full guide with explanations: https://cyberius.org/blog/sql-injection-example-prevention/
