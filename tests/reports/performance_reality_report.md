# Performance measurement notes

**Last reviewed:** 2026-11-30

## Measured on the current setup

| Item | Result | Notes |
|:--|:--|:--|
| Wake-word inference | ~17 ms | Windows, full TensorFlow backend |
| Command safety | tests pass | `tests/security/` |
| Integration flow | working | local end-to-end flow |
| Partial RAM | 42 MB | excludes several optional modules |

## Constraint

`tflite_runtime` is not available for Windows Python 3.11. The full TensorFlow backend adds roughly 12 ms of overhead compared with native TFLite. That explains the difference between the old target and the measured value.

## Options for better numbers

1. Run on Linux with `tflite_runtime` and republish measured latency.
2. Add a trained quantized model; current `.tflite` files are markers.
3. Measure full-stack memory after warm-up.
4. Use an alternative runtime such as ONNX if TFLite remains unavailable.

Do not describe the ~17 ms result as an embedded benchmark. It is a development-machine measurement.
