# Chronus — Benchmark Results

Author-run benchmark, 2026-12-13. Environment: Python 3.14.10 · Windows AMD64 · 16 CPU.

## Detection

Corpus: 78 vulnerable cases and 84 safe cases (162 total; 8 marked hard: known limitations of single-file analysis).

| Metric | All cases | Common cases only |
|---|---|---|
| True positives (TP) | 78 | 74 |
| False negatives (FN) | 0 | 0 |
| False positives (FP) | 0 | 0 |
| True negatives (TN) | 84 | 80 |
| **Precision** TP/(TP+FP) | 100.0 % | 100.0 % |
| **Recall** TP/(TP+FN) | 100.0 % | 100.0 % |
| **F1-Score** | 100.0 % | 100.0 % |
| **False positive rate** FP/(FP+TN) | 0.0 % | 0.0 % |
| Accuracy | 100.0 % | 100.0 % |

### By rule family

| Family | Vulnerable | Recall | Safe | FP | FPR | Precision |
|---|---|---|---|---|---|---|
| FLOW | 33 | 100.0 % | 37 | 0 | 0.0 % | 100.0 % |
| SEC | 12 | 100.0 % | 12 | 0 | 0.0 % | 100.0 % |
| CFG | 20 | 100.0 % | 24 | 0 | 0.0 % | 100.0 % |
| MAL | 13 | 100.0 % | 11 | 0 | 0.0 % | 100.0 % |

Unexpected extra findings in vulnerable cases: 0.

## Test projects

Corpus: 8 vulnerable projects and 8 safe projects, 67 expected findings (0 marked hard). Scored per finding (rule, file, line), not per project.

| Metric | All | Common cases only |
|---|---|---|
| True positives (TP) | 67 | 67 |
| False negatives (FN) | 0 | 0 |
| False positives (FP) | 0 | 0 |
| **Precision** TP/(TP+FP) | 100.0 % | 100.0 % |
| **Recall** TP/(TP+FN) | 100.0 % | 100.0 % |
| **F1-Score** | 100.0 % | 100.0 % |

Safe projects with at least one false alarm: 0 of 8.

### Confidence calibration

| Confidence | Findings | Correct | False | Real precision |
|---|---|---|---|---|
| CONFIRMED | 23 | 23 | 0 | 100.0 % |
| VALIDATED | 32 | 32 | 0 | 100.0 % |
| ANALYZED | 7 | 7 | 0 | 100.0 % |
| DETECTED | 5 | 5 | 0 | 100.0 % |

Cross-file catches: 18. Policy-tolerated findings (ALLOW marker; counted as neither hit nor false alarm): 2.

## Performance

| Metric | Value |
|---|---|
| Files analyzed | 300 |
| Lines of code | 26,204 |
| Findings generated | 1,199 |
| Total time (median of 3) | 2.38 s |
| Total time (best) | 2.36 s |
| **Files/second** | 126 |
| **Lines/second** | 11,025 |
| **Mean latency per file** | 7.92 ms |
| Latency p50 / p95 / max per file | 8.33 / 11.99 / 16.85 ms |

Synthetic project generated dynamically (fixed seed), ~90 % Python modules with safe and vulnerable functions, the rest Dockerfile/YAML/.env. Measures the full scan in a single process, offline, with no dependency lookups.
