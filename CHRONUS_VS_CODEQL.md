# Chronus vs CodeQL — DataDog, Celery & PyGoat

Static analysis only, same target, same day. CodeQL 2.27.6, `python-security-extended` (52 queries), extractor-only database. Chronus offline, no intel, no cache.

## DataDog flask-realworld

`DataDog/flask-realworld-example-app` @ `ba39a01`

| Chronus | CodeQL | Reading |
|---|---|---|
| 20 findings in 0.87 s | 6 findings in 63.29 s | ~72× faster on this run (~72–114× across runs), overlap 6/6, 0 known noise |

## Celery (clean, real-world)

`celery/celery` @ `0e500e0` — 872 files, 463 Python.

| | Chronus | CodeQL |
|---|---|---|
| Findings | 3, all LOW | 0 |
| Time | 7.1 s | 252.8 s |

Chronus ~36x faster. Neither invented findings in production code. Chronus's 3 are `:latest` image tags in a dev docker-compose — infrastructure surface CodeQL (Python) does not check.

## PyGoat (intentionally vulnerable, OWASP Django)

`adeyosemanputra/pygoat` @ `2aa4cc1` — 463 files, 116 Python.

| | Chronus | CodeQL |
|---|---|---|
| Findings | 132 (9 critical, 30 high, 40 medium, 53 low) | 62 |
| Time | 2.2 s | 69.8 s |

Chronus ~32x faster. On the serious flows it is a tie, 8/8: command injection, eval, SQL injection, deserialization, SSRF, path traversal.

Chronus-only surface: AWS/Stripe secrets, Django SECRET_KEY/DEBUG, CSRF-exempt views, docker.sock, Dockerfile issues.
CodeQL-only: XXE / XML bomb, stack-trace exposure, cookie/log injection, open redirect. XXE is a known Chronus gap.

Neither caught the template `|safe` XSS or the blog SSTI lab.

## Honest summary

On a clean real repo Chronus is now as quiet as CodeQL and far faster, with extra infrastructure/secret surface. On a vulnerable app it matches CodeQL on the serious flows. Known gaps: XXE, template XSS.

— Minato Nakomoto
