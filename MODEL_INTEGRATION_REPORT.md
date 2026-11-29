# Model backend notes

## Original problem

The repository initially had no model artifacts, so wake-word detection could not be exercised locally.

## Current arrangement

| File | Purpose |
|:--|:--|
| `model_weights.npz` | Compressed NumPy weights for the fallback backend |
| `model_config.json` | Backend configuration |
| `lightweight_inference.py` | NumPy inference helper |
| `model_float32.tflite`, `model_dynamic.tflite`, `model_int8.tflite` | Marker files, not trained models |
| `model_info.json` | Backend metadata |

## Backend selection

`WakeWordDetector` tries a TFLite interpreter first and falls back to NumPy when TensorFlow is unavailable or when marker files are present. This keeps imports and local tests working without TensorFlow.

## Consequence for claims

Because no trained quantized model is present, latency and accuracy numbers for embedded deployment cannot be verified from this repository. See `tests/reports/PERFORMANCE_CLAIMS_VERIFICATION.md`.

## Verification

```bash
python -c "from wake_word_detector import WakeWordDetector; print('Ready')"
pytest tests/security/automated_safety_test.py -v
```
