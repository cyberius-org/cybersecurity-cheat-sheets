# OWASP Top 10 2025 Cheat Sheet

> **Only test systems you own or have written permission to test.**

The OWASP Top 10:2025 as a review checklist: what moved since 2021, one question per category to ask in design or code review, a typical finding and a first fix. Plus minimal XSS and CSRF fixes in real code.

The list is final; the full text is free at https://top10.owasp.org/2025/. OWASP calls it a "standard awareness document", not a set of testable requirements.

## Contents

- [2021 vs 2025 at a glance](#2021-vs-2025-at-a-glance)
- [Review checklist A01–A10](#review-checklist-a01a10)
- [The three categories that changed most](#the-three-categories-that-changed-most)
- [XSS: vulnerable vs fixed](#xss-vulnerable-vs-fixed)
- [CSRF: what to use](#csrf-what-to-use)
- [Common mistakes](#common-mistakes)

## 2021 vs 2025 at a glance

| 2025 | In 2021 | What changed |
|---|---|---|
| **A01** Broken Access Control | A01 | keeps the top spot, absorbs SSRF (A10:2021) |
| **A02** Security Misconfiguration | A05 | #5 → #2 |
| **A03** Software Supply Chain Failures | A06 Vulnerable and Outdated Components | widened to the whole build and delivery chain |
| **A04** Cryptographic Failures | A02 | #2 → #4 |
| **A05** Injection | A03 | #3 → #5, still the most CVEs (XSS 30k+, SQL injection 14k+) |
| **A06** Insecure Design | A04 | #4 → #6 |
| **A07** Authentication Failures | A07 Identification and Authentication Failures | same rank, shorter name |
| **A08** Software or Data Integrity Failures | A08 | same rank |
| **A09** Security Logging and Alerting Failures | A09 Security Logging and Monitoring Failures | "alerting" replaces "monitoring" |
| **A10** Mishandling of Exceptional Conditions | — (A10:2021 was SSRF) | brand new, 24 CWEs |

**Quick test of your templates:** if they still say "A06 Vulnerable and Outdated Components" or "A10 SSRF", they follow the 2021 list. Relabel them and add explicit error-handling checks.

How the list is built: 8 slots from testing data on 2.8M+ applications, 2 from a practitioner survey; each slot bundles related CWEs (248 in total), so "A05:2025" names a family of bugs, not one bug.

## Review checklist A01–A10

| Category | Ask in review | Typical finding | First fix |
|---|---|---|---|
| **A01** Broken Access Control | Can a user reach data or actions that aren't theirs? | change `/invoices/8812` to `/invoices/8813` and see another customer's invoice (IDOR); admin function "hidden" only in the front end | authorize every request on the server; deny by default; enforce record ownership; test access rules |
| **A02** Security Misconfiguration | What's still on its default setting, in every environment? | default admin credentials; directory listing on; unneeded services; cloud storage open by default sharing; stack traces shown to users | repeatable hardening process; remove unused features; send security headers |
| **A03** Software Supply Chain Failures | Do you know every component you ship, incl. transitive ones? | malicious npm package version; vulnerable library such as Log4j | SBOM, continuous CVE monitoring, timely patching, signed packages from trusted sources, MFA and locked-down repos and CI/CD |
| **A04** Cryptographic Failures | What would an attacker get if the database leaked tomorrow? | weak/deprecated algorithms, leaked keys, predictable randomness; unsalted or fast password hashes; HTTPS not enforced | TLS 1.2+ and HSTS; Argon2, yescrypt, scrypt or PBKDF2 for passwords; retire MD5, SHA1 |
| **A05** Injection | Where does user input reach a SQL engine, a shell or the browser? | SQL injection, XSS, OS command injection (input passed to `nslookup`) | keep data apart from commands: parameterized queries, output encoding, safe APIs instead of a shell, allowlist validation |
| **A06** Insecure Design | What if someone uses the feature exactly as built, but at scale? | deposit required only for groups above 15, no other cap: 600 seats held in a few requests | threat modeling; limits in business logic; tests for misuse cases |
| **A07** Authentication Failures | What stops 10,000 login attempts with leaked passwords? | credential stuffing not blocked; default `admin` password; no MFA; session ID in the URL; session valid after logout | MFA, throttled logins, breached-password checks, identical error messages, fresh server-side session IDs kept out of URLs |
| **A08** Software or Data Integrity Failures | What code or data do you trust without verifying it? | unsigned firmware updates; client-supplied Java objects deserialized into RCE | digital signatures, trusted repositories, reviewed CI/CD changes |
| **A09** Security Logging and Alerting Failures | Would a Burp or ZAP scan trigger a single alert today? | pentests and DAST scans run unnoticed; failed logins not logged | log security events, alert on thresholds someone watches, keep an incident response plan |
| **A10** Mishandling of Exceptional Conditions | What does the app do when a step fails halfway? | interrupted multi-step transfer never rolled back; verbose database errors; resources not released after an exception | handle errors where they happen; fail closed and roll back; rate limits and resource quotas |

## The three categories that changed most

### A01 – now home to SSRF and CSRF

- Found in 100% of tested applications.
- Quickest test (your own app): log in as user B and request user A's records by ID; send an admin-only API call from a regular account. Either works → IDOR or missing server-side check.
- Includes SSRF (CWE-918): your server fetches an address the attacker picks, often an internal one.
- Includes CSRF (CWE-352).

### A03 – the community survey's #1

- 50% of survey respondents ranked it first.
- Boundaries blur: React2Shell (CVE-2025-55182, unsafe deserialization, CWE-502) is an A08 weakness, but shipping an affected React version is your supply chain problem.
- First steps: SBOM incl. transitive dependencies; continuous monitoring of CVE, NVD and OSV; MFA, locked-down access and separation of duties around repositories and CI/CD.

### A10 – the new one

- Rule: **fail closed** – when something unexpected happens, undo the whole operation.
- "Unexpected" = memory, privilege or network problems, a missing parameter, an unhandled exception. Failing open (CWE-636) is part of it.
- Put in your test plan: uploads that throw without releasing resources; database errors verbose enough to help refine SQL injection; a multi-step money transfer interrupted mid-way.

## XSS: vulnerable vs fixed

XSS = untrusted data placed into a page so the browser runs it as code. Forms: **reflected** (crafted link), **stored** (saved and served to every viewer; usually the most dangerous), **DOM-based** (front-end code writes data into the page unsafely).

Flask / Jinja2 – XSS usually returns through an explicit opt-out of auto-escaping:

```jinja
{# vulnerable: |safe switches off autoescaping for user input #}
<p>Hello, {{ request.args.get('name') | safe }}</p>

{# fixed: let Jinja2 escape & < > " ' as usual #}
<p>Hello, {{ request.args.get('name') }}</p>
```

Browser JavaScript (DOM-based):

```javascript
const greeting = document.getElementById('greeting');
const name = new URLSearchParams(location.search).get('name') ?? '';

// vulnerable: input is parsed as HTML
greeting.innerHTML = 'Hello, ' + name;

// fixed: input is inserted as plain text
greeting.textContent = 'Hello, ' + name;
```

**Quick check, on a local copy only:** request the page with `?name=<i>test</i>` before and after the fix. Before: an italic word (your input became markup). After: the tags show as plain characters.

**Defense stack** ("no single technique will solve XSS"):

1. Safe sinks: `textContent` instead of `innerHTML`; DOMPurify when users must submit rich HTML.
2. Encoding per context: HTML body, attributes, JavaScript and URLs each need their own.
3. Framework auto-escaping, minus escape hatches: React `dangerouslySetInnerHTML`, Angular `bypassSecurityTrustAs*`, Jinja2 `|safe`.
4. Extra layers, not replacements: Content Security Policy, `HttpOnly` cookies, Trusted Types. A WAF can't reliably stop all XSS.
5. Validation enforces formats but isn't the XSS fix: "an application that protects 99 places and misses one is still vulnerable."

## CSRF: what to use

CSRF abuses the fact that browsers attach cookies automatically. Risky shape: a cookie-authenticated API (e.g. `POST /api/account/email`) that accepts a form-encoded body and a cookie sent on cross-site requests (`SameSite=None`).

**OWASP's recommended order:**

1. Your framework's built-in CSRF protection.
2. Without one: synchronizer token (stateful apps) or signed double-submit cookie (stateless apps).
3. Modern browsers only: reject cross-site state-changing requests using the Fetch Metadata header `Sec-Fetch-Site`, with a fallback.

Minimal illustration in Flask:

```python
@app.before_request
def block_cross_site_writes():
    if request.method not in ("GET", "HEAD", "OPTIONS") \
            and request.headers.get("Sec-Fetch-Site") == "cross-site":
        abort(403)
    # header missing (older browser, or your site served over plain HTTP): fall back to
    # an Origin check or a CSRF token -- the fallback is mandatory
    # "same-site" passes here; block it too unless you trust every subdomain
```

**Django** has it built in: the front end sends the `csrftoken` cookie value in an `X-CSRFToken` header on every write; requests without a valid token get 403. Server-rendered forms use one template tag (adds a hidden `csrfmiddlewaretoken` field); the cookie is `SameSite=Lax` by default.

```django
<form method="post">{% csrf_token %}
  …
</form>
```

Rules: never change state with GET; `SameSite` cookies are defense in depth, not a replacement. XSS "can defeat all CSRF mitigation techniques", so fix XSS too.

## Common mistakes

- **Using a 2021-era checklist.** Category numbers no longer match; map them before comparing results.
- **Calling an app "OWASP Top 10 compliant".** It's an awareness list; use OWASP ASVS when you need verifiable requirements.
- **Hiding admin functions in the front end** instead of checking authorization on the server.
- **Relying on CSP, a WAF or input validation alone** against XSS.
- **Treating `SameSite` as the CSRF fix.**
- **Failing open** when an operation breaks halfway.
- **Assuming the list covers LLM apps.** Prompt injection has its own list: the OWASP GenAI Security Project's LLM Top 10.
- **Testing a live site you don't own.** Found something by accident? Report it through the owner's security contact or disclosure program, and stop there.

---

Full guide with explanations: https://cyberius.org/blog/owasp-top-10-2025/
