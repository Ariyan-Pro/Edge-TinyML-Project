# Claims and verification status

**Last reviewed:** 2026-11-30
**Scope:** Edge-TinyML development environment (Windows, Python 3.11, TensorFlow or NumPy fallback)

This document records which claims are supported by evidence in this repository. It is intentionally stricter than the old README language. A claim without a runnable test, a raw result, or a reproducible command is listed as unverified.

## Status

| Claim | Status | Evidence / gap |
|:--|:--|:--|
| Wake-word inference ~17 ms on Windows | Measured | `tests/reports/performance_reality_report.md` |
| Partial-system RAM 42 MB | Measured, partial | `test_reports/comprehensive_test_report.json`; full stack not profiled |
| Core module tests 3/3 | Measured | `project_health_report.txt` |
| Command-safety gating | Measured | `tests/security/` and `tests/reports/final_verification_summary.md` |
| Six of eight stress categories implemented | Measured | `tests/full_regression_suite.py` |
| Embedded latency target | Unverified | No target hardware deployment |
| 99.6% recognition accuracy | Unverified | No labelled audio dataset evaluation |
| Full-system memory footprint | Unverified | Cognitive and plugin modules not included in measurements |
| Long-duration endurance | Unverified | No 48-hour run |
| External security audit | Not performed | Internal tests only |

## Model artifacts

`models/*.tflite` are small marker files used to select the NumPy fallback backend. They are not trained TFLite models. A real quantized model is required before embedded latency or accuracy claims can be made.

## Platform constraint

`tflite_runtime` is unavailable for Windows Python 3.11, so the development setup uses full TensorFlow and measures roughly 17 ms. Linux with `tflite_runtime` is the intended target; its expected latency has not been measured here.

## Reproduce the available checks

```bash
python -c "from wake_word_detector import WakeWordDetector; print('Ready')"
pytest tests/ -v
python tests/security/automated_safety_test.py
python tests/full_regression_suite.py
python tests/perf/benchmark_suite.py
```

Stress tests use reduced durations and conservative limits on consumer hardware. EMI, thermal, and hardware-in-the-loop tests are not implemented.

## What would change the status

1. Add a trained INT8 wake-word model and remove the marker files.
2. Evaluate against Google Speech Commands V2 and publish a confusion matrix.
3. Deploy on Linux, run the benchmark suite, and publish raw output.
4. Profile full-system memory after warm-up.
5. Run a 48-hour stability test.
6. Commission an external security review.

If you reproduce any result, open an issue with OS, hardware, Python version, command, and raw logs.
