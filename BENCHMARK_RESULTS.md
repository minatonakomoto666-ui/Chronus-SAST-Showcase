# Chronus — Benchmark Results

Author-run benchmark, verified 2026-12-17.

## Detection

183 cases (91 vulnerable / 92 safe, 8 hard) — 100% precision / recall / F1, 381 tests passing

| Metric | Value |
|---|---:|
| True positives (TP) | 91 |
| False negatives (FN) | 0 |
| False positives (FP) | 0 |
| True negatives (TN) | 92 |
| Precision | 100% |
| Recall | 100% |
| F1 | 100% |

### By rule family

| Family | Vulnerable | Safe | Result |
|---|---:|---:|---|
| FLOW | 41 | 41 | 100% |
| SEC | 17 | 16 | 100% |
| CFG | 20 | 24 | 100% |
| MAL | 13 | 11 | 100% |

Unexpected extra findings: 0.

— Minato Nakomoto
