# NEXUS — Advanced Static Application Security Testing (SAST)

![Python](https://img.shields.io/badge/Python-3.11%2B-blue)
![Security](https://img.shields.io/badge/Security-AppSec-red)
![License](https://img.shields.io/badge/License-Proprietary-lightgrey)

**NEXUS** is an independent, highly accurate Static Application Security Testing (SAST) engine written in **pure Python** (Standard Library only). It was designed from scratch to solve the biggest problem in static analysis: **false positives.**

## 🚀 Key Features
- **Deep Taint Analysis:** Traces data flows across multiple files, functions, classes, and global variables. It understands inheritance (MRO), dispatch tables, and lambdas.
- **Context-Aware FP Engine:** Goes beyond simple regex. It understands when a flag is intentional (`# nosec`), when a file is auto-generated (`.lock.yml`), or when a dangerous sink is protected by a Sandbox (e.g., `jinja2.sandbox.SandboxedEnvironment`).
- **4-Tier Confidence System:**
  - `DETECTED`: Pattern match/lexical analysis.
  - `ANALYZED`: Data flow found, but context might mitigate it (e.g., local CLI scripts).
  - `VALIDATED`: Complete flow, no sanitizers, reachable via remote input.
  - `CONFIRMED`: Payload reconstruction proves the attack vector (e.g., SSRF host control).
- **Reachability Analysis:** Cross-references `package-lock.json`, `poetry.lock`, and `uv.lock` with OSV.dev. Differentiates between direct, transitive, and dev-only dependencies.
- **Multi-Language Support:** Deep AST-based analysis for Python, and lexical flow analysis for JavaScript/TypeScript.

## 📊 Performance & Benchmarks
- **Accuracy:** 100% precision / recall / F1 on the custom benchmark suite (**162 cases: 78 vulnerable, 84 safe**, including 8 hard cases, 0 extra findings in vulnerable cases).
- **Methodology:** Safe cases are scored strictly (any finding counts as a false positive); results are reported as TP/FN/FP/TN overall, per rule family, and with an extra-findings count so subset scoring cannot inflate the result.
- **Speed:** Scans 3,000 synthetic files in **4.9 seconds** with a peak memory usage of just **35 MB**.
- **Testing:** 258 unit tests passing (including mutation testing).

Benchmark screenshots:

![Benchmark detection](benchmark-deteccion.jpg)

![Benchmark projects](benchmark-proyectos.jpg)

![Benchmark performance](benchmark-rendimiento.jpg)

## 🧾 Example Report (redacted)
Against DataDog's intentionally vulnerable Flask RealWorld fork (77 files), NEXUS reported **20 findings: 3 Critical, 5 High, 1 Medium, 11 Low**, including two cross-file SQL injection flows traced from the HTTP route to the database call (`VALIDATED`), an authenticated path traversal, and a Docker socket mount (`CONFIRMED`). Test/documentation credential noise is automatically downgraded, and every finding ships with its confidence tier and proof.

## 🗂️ Rule Families
- `FLOW-*` — Taint flows from user input to dangerous sinks (command execution, SQL, path traversal, XSS, SSRF, argument injection, and more).
- `SEC-*` — Hardcoded secrets and credentials, with entropy checks and redaction.
- `CFG-*` — Dangerous configuration (debug mode, CORS, cookies, Docker/Kubernetes, secret keys).
- `MAL-*` — Malicious-code patterns (dynamic execution, obfuscation, exfiltration shapes).
- `DEP-*` — Vulnerable dependencies via OSV.dev, with reachability context.

## 🛡️ Real-World Impact
NEXUS has been used to audit major open-source projects, demonstrating its ability to trace complex data flows in production code:

- **Apache Superset:** Traced a Server-Side Template Injection (SSTI) flow to `env.from_string()`. The Apache Security Team reviewed the finding and confirmed it was mitigated by their `SandboxedEnvironment`. This interaction directly led to a new context-aware sandboxing rule in NEXUS to reduce false positives.
- **Home Assistant:** Flagged a Docker Socket mount in a GitHub Actions workflow. Honest outcome: it was a **false positive** — the maintainers clarified it was intended design for their ephemeral runners. That lesson became a context-aware rule in NEXUS: findings in auto-generated files (e.g. `.lock.yml`) are now retired with an audited `REJECTED` verdict instead of reported.

## 🔒 Source Code Availability
**The source code of NEXUS is private** to protect intellectual property.
However, I am happy to grant read-only access to security teams, recruiters, or engineers for review purposes under a Non-Disclosure Agreement (NDA), or provide a compiled binary/executable for blind testing.

## 👨‍💻 Author
**Minato Nakomoto** - Independent Security Researcher
- 9 years of programming experience.
- Focused on AST manipulation, compiler design, and AppSec.
