# MobileNetV3 · `mobilenetv3-large-cls-c1200`

Image classification · NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `mobilenetv3-large-cls`

## Test environment

| Item | Value |
|---|---|
| Board | Aura · NX-5 (C1200) |
| System | BST OS `V2.1.1_20261210-224245_391612`, kernel `6.1.64-rt17` |
| Runtime | libbsnnrt `0.13.0`, bstnpu `0.2.3`, firmware `master-v8.0.0`, auto engine |
| Tool | `tools/bench/bsnn_bench` (native C++17 build) |
| Method | Random input, batch 1. One untimed warm-up. Each of three rounds averages N synchronous `bsnn_run` + `bsnn_wait` calls. Report the median of the round means. Exclude input copies, explicit memory synchronization, CPU preprocessing and postprocessing. |
| Round length | A separate probe selects 50, 20, 8 or 3 calls per round at thresholds of 15, 80 and 300 ms. |
| Stability | Separate back-to-back run for at least 5 seconds after timing. |
| Date | 2026-12-18 |

## Results

| Item | Value |
|---|---|
| Timing status | Completed |
| Latency (median) | **3.346 ms** (rounds: 3.346, 3.337, 3.351 ms, 50 inferences per round) |
| Equivalent rate | **298.87 FPS** |
| Probe latency | 3.446 ms |
| NPU memory | 15.5 MiB (weights 9.1 MiB, internal 6.3 MiB, I/O 0.1 MiB) |
| Stability | 1488 inferences in 5.00 s, 0 failures |
| Model UID | `0xb4fc6540` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `input` | 1x3x224x224 | INT8 | DEFAULT | WHD |
| outputs | 1 tensor | | | |

## Package

Directory `model/c1200/mobilenetv3-large-cls-c1200/`, compiled from [`conversion/configs/c1200/mobilenetv3-large-cls-c1200/classify.yaml`](../../../conversion/configs/c1200/mobilenetv3-large-cls-c1200/classify.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `mobilenetv3-large-cls.ModelGraph.bin` | 760 | `a634b60dea4180e28269c9dc0a8b0fd883147f47858a8a850557bd150bd44f4b` |
| `mobilenetv3-large-cls.ModelGraph.bin.txt` | 13,375 | `22a1c01d8988eaac1a44d985efb4ce6afcb073de442a1c4d62bd646e32302766` |
| `mobilenetv3-large-cls.meta` | 1,569 | `6480bb5acaa8185e75e6399a1a18307f67e8b06fddb702bb34c3b524fbb843d9` |
| `mobilenetv3-large-cls.sdag.bin` | 60,928 | `d9590c90c1485427d9d3d47af1a40c77f5096cc5608c60317388c34e7dfc1ae9` |
| `weights.bin` | 9,511,808 | `79388f90f5641a6576e6f1c39b81e8bdcdef31d15b2073c7fc5932d16426d490` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip c1200 mobilenetv3-large-cls
sh tools/benchmark.sh mobilenetv3-large-cls --chip c1200
```
