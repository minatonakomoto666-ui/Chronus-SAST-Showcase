![Chronus](chronus-logo.png)

# Chronus — Advanced Static Application Security Testing (SAST)

![Python](https://img.shields.io/badge/Python-3.11%2B-blue)
![Security](https://img.shields.io/badge/Security-AppSec-red)
![License](https://img.shields.io/badge/License-Proprietary-lightgrey)

**Chronus** is an independent Static Application Security Testing (SAST) engine written in **pure Python** (Standard Library only), built from scratch. It was designed to solve the biggest problem in static analysis: **false positives** — without silencing real findings. Every fix below was verified with a vulnerable twin that must still report.

## 🚀 Key Features
- **Deep Taint Analysis:** Traces data flows across files, functions, classes, and globals. Understands inheritance (MRO), dispatch tables, and lambdas.
- **Context-Aware FP Engine:** Understands intentional flags (`# nosec`), auto-generated files, sandbox protections (e.g. `jinja2.sandbox.SandboxedEnvironment`), ORM constructs, JSON serialization, and value-shape secret analysis.
- **4-Tier Confidence System:**
  - `DETECTED`: Pattern match / lexical analysis.
  - `ANALYZED`: Data flow found, but context might mitigate it.
  - `VALIDATED`: Complete flow, no sanitizers, reachable via remote input.
  - `CONFIRMED`: Direct evidence proves the issue.
- **Dependency Intelligence:** Cross-references lockfiles with OSV.dev, CISA KEV, and EPSS; optional NVD enrichment. Intel raises priority, never lowers severity.
- **Multi-Language Support:** Deep AST-based analysis for Python, lexical flow analysis for JavaScript/TypeScript and PHP.
- **Noise handling:** Test/docs/example directories are skipped by default, counted in the report, and recoverable with `--include-noise`.

## 📊 Benchmark & Tests (verified 2026-12-17)
- **Benchmark:** 183 cases (91 vulnerable / 92 safe, 8 hard) — 100% precision / recall / F1, 381 tests passing
- **Methodology:** Safe cases are scored strictly (any finding counts as a false positive); results are reported as TP/FN/FP/TN overall and per rule family, so subset scoring cannot inflate the result.
- Full results: [BENCHMARK_RESULTS.md](BENCHMARK_RESULTS.md) · [CHRONUS_VS_CODEQL.md](CHRONUS_VS_CODEQL.md)

## ⚔️ Chronus vs CodeQL (same repo, same commit, static-only)
CodeQL CLI 2.27.6, `python-security-extended` (52 queries), extractor-only database. Chronus offline / no-intel / no-cache.

| Target | Chronus | CodeQL | Reading |
|---|---|---|---|
| **DataDog flask-realworld** @ `ba39a01` | 20 findings in 0.87 s | 6 findings in 63.29 s | ~72× faster on this run (~72–114× across runs), overlap 6/6, 0 known noise — including the ReDoS that used to be CodeQL-only. Extra Chronus findings are surface CodeQL does not check: secrets, docker.sock, insecure cookies, header injection, Dockerfile/config. The known false XSS (`articles/views.py:168`) and duplicated SQLi were fixed and verified gone, with vulnerable twins still reporting. |
| **Celery** @ `0e500e0` | **3 Low, 0 false positives** in **7.1 s** (310 files) | 0 findings in **252.8 s** | Tie on clean code; Chronus ~36× faster, extra infra/config surface. |
| **PyGoat** (intentionally vulnerable) @ `2aa4cc1` | **132 findings** in **2.2 s** | 62 findings in **69.8 s** | **Serious flows tie 8/8** (command injection, eval, SQLi, deserialization, SSRF, path traversal). Chronus wins speed/surface; honest gaps: XXE and template XSS are CodeQL-only / missed. |
| **encode/httpx** @ `e347fb5` | 4 findings (0 Critical/High) in 6.1 s | 0 findings in 76.0 s | Tie on exploitable issues in a clean library; 2 doubtful header flows are Chronus's remaining context cost. |
| **pallets/flask** @ `49943b5` | 30 findings in 4.35 s | 8 findings in 108.5 s | Chronus faster with wider surface; CodeQL cleaner report (docs/tests noise). Recorded honestly — this is the precision gap Chronus has been closing since. |

## 🌍 Real-World Scans (static-only, nothing executed)
- **Apache Airflow** (`airflow-core/src`, sparse checkout, 2,060 files): **175 → 54 findings** after fixing two false-positive classes — SQLAlchemy ORM constructs tracked through helpers (`FLOW-SQL` 74 → 12) and `SEC-GENERIC` by value shape instead of name (85 → 26). Twin verifier **12/12**; vulnerable SQL twins still report CRITICAL. A second layer of ORM/secret patterns remains — stated, not hidden.
- **Django** @ `7045038` (1,229 files, 29.5 s): **33 findings, 0 Critical**, nothing reportable. Noise is concentrated in 14 admin/auth redirects where Django's own `url_has_allowed_host_and_scheme` protection is not yet recognized.
- **openai/codex-security** @ `e3e0249` (1,119 files, 19.2 s): **9 findings**, nothing reportable — synthetic mock examples and test fixtures. (An earlier scan of this repo produced 390 findings; different commit/mode, not the same yardstick, but the noise collapse is real.)
- **Apache Superset** (same commit as the first comparison): **785 → 109 findings**; example-secret noise in translation files and test PEMs eliminated as a class. Remaining top noise is known and named: credential URL templates and Helm healthchecks.
- **microsoft/markitdown** @ `3ad018d`: **0 findings**, even with `--include-noise`. A clean repo stays quiet.
- **Freqtrade** (433 files): **23 findings, 0 Critical**, 4 High `FLOW-PATH` with full traces, including the flow originally reported to the project.

## 🔍 They Scanned Each Other (honest results, 2026-12-18)
CodeQL scanned Chronus, Chronus scanned itself, and Chronus scanned CodeQL — with the scope stated plainly below. Static analysis only; nothing was executed.
- **CodeQL → Chronus** (`python-security-extended`, 52 queries): **1 finding** — `py/clear-text-logging-sensitive-data` on `print(report)`. False positive: it tracks `SEC-*` rule names, not secret values, and evidence passes through `redact()`.
- **Chronus → itself:** **10 findings** — 3 `MAL-*` are its own signatures in `MAL_RULES` matching themselves (no reverse shell), and 7 `CFG-REDOS` on its own regexes (hardening at most, not a web vulnerability).
- **Chronus → CodeQL (local bundle scope):** scanned the local CodeQL CLI 2.27.6 bundle's Python extractor (`codeql/python`, 64 files) and Python query pack (`python-queries` 1.9.2, 1,210 files): **7 findings, 0 Critical / 0 High, nothing exploitable** — 1 Low `FLOW-PATH` from `sys.argv` in a CLI tool (downgraded by Chronus itself) and 6 `SEC-GENERIC` on the query pack's own `SECRET_KEY="constant"` documentation examples, not real secrets.
- **Honest limit:** Chronus does not understand QL semantics, so in the query pack it only catches text/secret patterns, not query logic; and this was the local bundle, not the full `github/codeql` repository.
- **Nothing exploitable** was found in any of the three scans.

## 🗂️ Rule Families
- `FLOW-*` — Taint flows from user input to dangerous sinks (command execution, SQL, path traversal, XSS, SSRF, argument injection, header injection, open redirect, and more).
- `SEC-*` — Hardcoded secrets and credentials, with entropy/value-shape checks and redaction.
- `CFG-*` — Dangerous configuration (debug mode, cookies, JWT, Docker/Kubernetes, ReDoS, weak crypto/randomness).
- `MAL-*` — Malicious-code patterns (dynamic execution, obfuscation, exfiltration shapes).
- `DEP-*` — Vulnerable dependencies via OSV.dev, with KEV/EPSS priority and reachability context.

## 🛡️ Real-World Impact
- **Apache Superset:** Traced a Server-Side Template Injection (SSTI) flow to `env.from_string()`. The Apache Security Team confirmed it was mitigated by their `SandboxedEnvironment`; that interaction led to Chronus's context-aware sandboxing rule.
- **Home Assistant:** Flagged a Docker socket mount in a GitHub Actions workflow. Honest outcome: **false positive** — intended design for ephemeral runners. That lesson became the audited `REJECTED` verdict for auto-generated files.
- **TradingAgents:** Dependency-update report (transitive `cross-spawn` 7.0.6 → 7.1.2) filed as an honest update notice, not a novel discovery; a contributor opened a PR closing the issue.

## 🌐 Chronus DAST (newborn, 2026-12-23)
Chronus DAST is a defensive scanner for authorized web applications. It checks for SQL injection, reflected XSS, SSRF, path traversal, exposed files, insecure cookies, and missing security headers, then reports each finding with evidence.

- Vulnerable demo: SQLi and XSS detected.
- Fixed twin: no SQLi or XSS.
- Innocent twin: 0 findings.
- Engine private. Authorized testing only.

## 🔒 Source Code Availability
**The source code of Chronus is private** to protect intellectual property and to prevent misuse.
Read-only access for security teams, recruiters, or engineers is available under a Non-Disclosure Agreement (NDA), or a compiled binary/executable can be provided for blind testing. Test and benchmark code also stay private; only results and honest write-ups are public.

## 👨‍💻 Author
**Minato Nakomoto** — Independent Security Researcher
- Self-taught developer, programming since age 11.
- Focused on AST manipulation, compiler design, and AppSec.
- White hat, always: vulnerabilities are reported with proof, not exploited.

— Minato Nakomoto
