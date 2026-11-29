# Verification summary

**Last reviewed:** 2026-11-30

## Result

The core local flow is functional on the development machine. Performance is limited by the available backend, and several claims remain unverified.

## Supported by tests

- Core module tests: 3 of 3 passing.
- Wake-word to command flow: exercised by integration tests.
- Destructive-command gating: covered by security tests.
- Error handling: graceful degradation when TensorFlow is unavailable.

## Not supported by tests

- Recognition accuracy on real audio.
- Embedded latency and power consumption.
- Full-stack memory footprint.
- Long-duration stability.
- External security validation.

## Deployment guidance

Windows is suitable for development and demonstration. Linux with `tflite_runtime` is the intended target for lower latency, but no Linux measurements are published yet. Treat any deployment as a controlled prototype run, not a production rollout.

## Source documents

- `tests/reports/performance_reality_report.md`
- `tests/reports/PERFORMANCE_CLAIMS_VERIFICATION.md`
- `tests/security/`
