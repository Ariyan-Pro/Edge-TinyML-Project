# Verification summary

**Last reviewed:** 2026-11-30

## Results

| Check | Result | Notes |
|:--|:--|:--|
| Core unit tests | 3/3 passing | historical run |
| Basic integration flow | passing | wake word to command |
| Safety gating | passing | command-blocking tests |
| KWS latency | 17.26 ms measured | exceeds the 5 ms development target |

## Interpretation

Functional checks pass locally. The latency target was not met on the Windows setup, mainly because of TensorFlow overhead. Accuracy figures in earlier notes were not produced by a labelled dataset evaluation and are not repeated here.

## Next checks

1. Linux benchmark with `tflite_runtime`
2. Accuracy evaluation with a labelled dataset
3. Endurance and full-stack memory profiling
4. Security review
