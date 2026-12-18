# MobileNetV3 · `mobilenetv3-large-cls-a1000`

Image classification · NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `mobilenetv3-large-cls`

## Test environment

| Item | Value |
|---|---|
| Board | Kalos · NX-3 (A1000) |
| System | BST OS `2.1.0_20261117-001338_371859`, kernel `5.10.59+2.0.0-rt52` |
| Runtime | libbsnnrt `0.13.0`, bstnpu `0.1.5`, firmware `master-v8.0.0`, auto engine |
| Tool | `tools/bench/bsnn_bench` (native C++17 build) |
| Method | Random input, batch 1. One untimed warm-up. Each of three rounds averages N synchronous `bsnn_run` + `bsnn_wait` calls. Report the median of the round means. Exclude input copies, explicit memory synchronization, CPU preprocessing and postprocessing. |
| Round length | A separate probe selects 50, 20, 8 or 3 calls per round at thresholds of 15, 80 and 300 ms. |
| Stability | Separate back-to-back run for at least 5 seconds after timing. |
| Date | 2026-12-18 |

## Results

| Item | Value |
|---|---|
| Timing status | Completed |
| Latency (median) | **5.218 ms** (rounds: 5.223, 5.215, 5.218 ms, 50 inferences per round) |
| Equivalent rate | **191.64 FPS** |
| Probe latency | 5.234 ms |
| NPU memory | 14.3 MiB (weights 9.1 MiB, internal 5.0 MiB, I/O 0.1 MiB) |
| Stability | 951 inferences in 5.00 s, 0 failures |
| Model UID | `0x90536bd3` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `input` | 1x3x224x224 | INT8 | DEFAULT | WHD |
| outputs | 1 tensor | | | |

## Package

Directory `model/a1000/mobilenetv3-large-cls-a1000/`, compiled from [`conversion/configs/a1000/mobilenetv3-large-cls-a1000/classify.yaml`](../../../conversion/configs/a1000/mobilenetv3-large-cls-a1000/classify.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `mobilenetv3-large-cls.ModelGraph.bin` | 760 | `a634b60dea4180e28269c9dc0a8b0fd883147f47858a8a850557bd150bd44f4b` |
| `mobilenetv3-large-cls.ModelGraph.bin.txt` | 13,375 | `22a1c01d8988eaac1a44d985efb4ce6afcb073de442a1c4d62bd646e32302766` |
| `mobilenetv3-large-cls.meta` | 1,571 | `422cc03b4e5ab8d6ca9a666ac1da315b60bc936bb48671987abbf7ad6c15ac57` |
| `mobilenetv3-large-cls.sdag.bin` | 61,184 | `53b9ef678572cdc29f1b9fa0cd7595ffe2c5a3112015c9b59d0fe708310fad1e` |
| `weights.bin` | 9,504,512 | `e33bb74ce8f5bb1fe247ca4f6d5872e5b7a3a8bc996803a6541cc072a380ff1f` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip a1000 mobilenetv3-large-cls
sh tools/benchmark.sh mobilenetv3-large-cls --chip a1000
```
