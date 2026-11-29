<div align="center">

<img src="logo.JPG" width="220" alt="Edge-TinyML"/>

# Edge-TinyML

### On-device voice assistant — research prototype

[![Python 3.11](https://img.shields.io/badge/Python-3.11%2B-blue?style=flat-square&logo=python)](https://python.org)
[![Status: prototype](https://img.shields.io/badge/Status-prototype-orange?style=flat-square)](./tests/reports/PERFORMANCE_CLAIMS_VERIFICATION.md)
[![Measured: ~17ms](https://img.shields.io/badge/KWS_dev-~17ms-yellow?style=flat-square)](./tests/reports/performance_reality_report.md)
[![Core tests: 3/3](https://img.shields.io/badge/Core_tests-3%2F3-green?style=flat-square)](./tests/)
[![Transparency](https://img.shields.io/badge/Claims-documented-red?style=flat-square)](./tests/reports/PERFORMANCE_CLAIMS_VERIFICATION.md)

[Overview](#what-this-is) · [Evidence](#what-is-actually-measured) · [Architecture](#architecture) · [Quick start](#quick-start) · [Verification](#tests-and-verification) · [Limitations](#known-limitations) · [Docs](#documentation)

</div>

---

## What this is

Edge-TinyML is a local-first voice-assistant prototype. Wake-word detection, command handling, and safety checks run on the device; no audio or commands are sent to a cloud service. It is a research project, not a commercial product, and this README separates what was measured from what was only proposed.

The goal was to explore how far a voice assistant can run under real constraints: modest RAM, no GPU requirement, and no network dependency. The repository includes the phase-by-phase experiments used to get there, kept for traceability rather than presented as separate products.

**Honest summary:** the core interaction works on a development machine, safety tests pass, and performance on embedded hardware remains unmeasured.

## Why this is worth reading

- Performance claims are tracked in a dedicated [claims verification report](./tests/reports/PERFORMANCE_CLAIMS_VERIFICATION.md) that marks unverified numbers as unverified.
- The wake-word detector has a NumPy fallback, so it can be imported and exercised without TensorFlow.
- Command-safety tests, stress tests, and integration tests are included with instructions to run them.
- Phase directories are documented as chronological experiments, so the messy history is explained rather than hidden.

## What is actually measured

Measured on the current Windows development setup, not on embedded hardware:

| Item | Evidence | Source |
|:--|:--|:--|
| Wake-word inference | ~17 ms with TensorFlow on Windows | [performance reality report](./tests/reports/performance_reality_report.md) |
| Partial-system RAM | 42 MB, not a full-stack measurement | [claims verification](./tests/reports/PERFORMANCE_CLAIMS_VERIFICATION.md) |
| Core module tests | 3/3 passing | [project status](./project_health_report.txt) |
| Command safety | destructive-command blocking tests pass | [verification summary](./tests/reports/final_verification_summary.md) |
| Stress categories | 6 of 8 implemented | [claims verification](./tests/reports/PERFORMANCE_CLAIMS_VERIFICATION.md) |

Explicitly **not verified**: embedded latency targets, 99.6% recognition accuracy, end-to-end memory footprint, real-audio dataset accuracy, 48-hour endurance, and any external security audit. The `.tflite` files in `models/` are markers for the NumPy backend, not production models.

## Architecture

```text
Audio input
   -> WakeWordDetector (TFLite backend when available, NumPy fallback otherwise)
   -> Command interpretation and safety gating
   -> Optional extension modules (automation, memory, resource monitoring)
```

The root `wake_word_detector.py` is the main detector. The numbered `phase*` directories are experiments kept in chronological order:

| Path | Role |
|:--|:--|
| `phase3_wakeword/` | Wake-word detector, GUI prototypes, and diagnostic scripts |
| `phase3_automation_phase4_cognitive/` | Early automation and voice-interface experiments |
| `phase5_neural_reflex/` | Emotion/reflex experiments and phase verification scripts |
| `phase6_edgeos_integration/` | Service and Termux deployment experiments |
| `phase6_self_optimizing_core/` | Scheduling and resource-monitoring experiments |
| `phase7_autonomy_framework/` | Autonomous-loop and multi-agent experiments |
| `phase_9-enhanced_intelligence/` | Hybrid assistant experiments |
| `tests/` | Safety, stress, integration, and performance checks |
| `charts/` | Local chart generation from benchmark output |

## Quick start

Python 3.11+ is required. The pinned `requirements.txt` installs the full stack; see [DEPENDENCIES.md](./DEPENDENCIES.md) for a minimal local setup.

```bash
git clone https://github.com/Ariyan-Pro/Edge-TinyML-Project.git
cd Edge-TinyML-Project
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -c "from wake_word_detector import WakeWordDetector; print('Ready')"
```

Basic use:

```python
from wake_word_detector import WakeWordDetector

detector = WakeWordDetector()
detector.start_listening()
```

Audio input via `sounddevice` requires PortAudio; installation notes are in [DEPENDENCIES.md](./DEPENDENCIES.md).

## Tests and verification

```bash
pytest tests/ -v
python tests/security/automated_safety_test.py
python tests/full_regression_suite.py
python tests/perf/benchmark_suite.py
```

Stress tests use reduced durations and conservative limits on consumer hardware. EMI, thermal, and hardware-in-the-loop tests are not implemented. Read [PERFORMANCE_CLAIMS_VERIFICATION.md](./tests/reports/PERFORMANCE_CLAIMS_VERIFICATION.md) before quoting any number from this repository.

## Known limitations

- No production TFLite model is included; the `models/*.tflite` files are small marker files.
- Recognition accuracy has not been measured against a labelled audio dataset.
- Embedded deployment and power consumption have not been measured.
- TensorFlow on Windows adds roughly 12 ms of overhead compared with native `tflite_runtime`.
- Several phase directories contain unfinished experiments; they are retained as history, not supported entry points.
- No license has been declared yet; treat the code as personal research until a license is chosen.

## Roadmap

1. Train and include a real quantized wake-word model.
2. Measure accuracy on Google Speech Commands V2 and publish the confusion matrix.
3. Deploy on Linux with `tflite_runtime` and republish latency numbers.
4. Run an end-to-end memory profile and a long-duration stability test.
5. Decide and add a license.

## Documentation

- [Dependency setup](./DEPENDENCIES.md)
- [Claims and verification status](./tests/reports/PERFORMANCE_CLAIMS_VERIFICATION.md)
- [Performance measurements](./tests/reports/performance_reality_report.md)
- [Model backend notes](./MODEL_INTEGRATION_REPORT.md)
- [Verification summary](./tests/reports/final_verification_summary.md)
- [Project status snapshot](./project_health_report.txt)

## Contributing

Issues and pull requests that add measurements, missing model artifacts, or corrections to documentation are welcome. Include OS, Python version, hardware, and raw logs when reporting results.

---

*Precision over adjectives. The repository is the evidence.*
