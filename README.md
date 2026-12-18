English | [简体中文](./README_cn.md)

# MobileNetV3

Target platforms are NX-3 (Kalos board, A1000 chip) and NX-5 (Aura board, C1200 chip).

MobileNetV3-Large 1.0 (ImageNet-1k 1000 classes, torchvision weights with quantization-friendly HardSwish rewrite). Models are compiled with BSTNNX 8.3.1 for Black Sesame NX-3 (A1000) and NX-5 (C1200); this repository provides the compiled packages, Python and C++ samples, conversion configs and test reports.

## Overview

- **Task**: Image classification
- **Paper / Reference**: https://arxiv.org/abs/1905.02244
- **Upstream**: [pytorch/vision (torchvision)](https://github.com/pytorch/vision)
- **Toolchain**: BSTNNX 8.3.1 (`8.3.1-de1720ad`)
- **Board runtime**: libbsnnrt 0.13.0

Training code is not part of this repository.

### Deployment notes

- Input: 224x224 RGB ImageNet-normalized tensor quantized to WHD INT8 per `.meta`.
- Output: 1000-class logits; softmax and Top-K run on CPU.

## Supported models

| Model | Task | Input | Parts | NX-3 (A1000) equivalent FPS | NX-5 (C1200) equivalent FPS |
|-|-|-|-:|-:|-:|
| `mobilenetv3-large-cls` | Image classification | 1x3x224x224 | 1 | [191.64](benchmarks/a1000/mobilenetv3-large-cls-a1000/classify.md) | [298.87](benchmarks/c1200/mobilenetv3-large-cls-c1200/classify.md) |

Each package runs with random inputs and batch size 1. After one warm-up, a monotonic clock on the board measures only `bsnn_run` and `bsnn_wait`. Input copies, explicit memory synchronization and CPU pre- and post-processing are excluded. Each of three rounds averages N calls. The reported latency is the median of the three round means. Equivalent FPS is 1000 divided by latency in milliseconds. Single-package rates use the unrounded latency. Split-model sums use the displayed millisecond values. Stability is measured separately. [Method](./evaluator/README.md)

## Accuracy

| Model | Dataset | Metric | FP32 (ONNX Runtime) | NX-3 (A1000) INT8 | NX-5 (C1200) INT8 |
|-|-|-|-:|-:|-:|
| `mobilenetv3-large-cls` | Imagenette2-320 val (3925 images) | Top-1 / Top-5 (%) | 88.20 / 98.62 | - | 84.89 / 97.86 |

For the evaluation method, see [evaluator/README.md](./evaluator/README.md).

## Model packages

| Chip | Model | Package directories (execution order) | Size | Config | Report |
|-|-|-|-:|-|-|
| A1000 | `mobilenetv3-large-cls` | `mobilenetv3-large-cls-a1000` | 9.1 MiB | [1](conversion/configs/a1000/mobilenetv3-large-cls-a1000/classify.yaml) | [1](benchmarks/a1000/mobilenetv3-large-cls-a1000/classify.md) |
| C1200 | `mobilenetv3-large-cls` | `mobilenetv3-large-cls-c1200` | 9.1 MiB | [1](conversion/configs/c1200/mobilenetv3-large-cls-c1200/classify.yaml) | [1](benchmarks/c1200/mobilenetv3-large-cls-c1200/classify.md) |

The model packages are stored in this repository under `model/<chip>/<package>/` and can be used on the board right after cloning. Run `sh tools/verify.sh --chip <chip> <model>` to check every file against the SHA256 in `manifest.yaml`.

## Layout

```text
.
├── README.md / README_cn.md
├── LICENSE                                # MIT
├── manifest.yaml                          # model index and per-file SHA256
├── model/<chip>/<package>/                # compiled model packages
├── conversion/                            # export assets and compile configs
├── benchmarks/<chip>/<package>/<task>.md  # per-package test report
├── runtime/{common,cpp*,python}/          # Python and C++ samples, shared headers
├── evaluator/                             # benchmark and accuracy instructions
├── test_data/                             # sample inputs and reference outputs
└── tools/                                 # zoo.py, verify / run / benchmark scripts, bsnn_bench
```

## Quick start

Requirements on the board: libbsnnrt 0.13.0 with PyBSNN, Python 3 with numpy, opencv-python and PyYAML, and g++ / CMake for the C++ sample.

Check the board installation with `python3 -c "import pybsnn"`. To install PyBSNN, obtain a wheel matching the board image, Python ABI and libbsnnrt from the corresponding SDK release. Copy it to the board. The repository does not include a wheel.

```bash
read -r -p "PyBSNN wheel path: " PYBSNN_WHEEL
sh tools/install_pybsnn.sh "$PYBSNN_WHEEL"
```

Start at the repository root on the board. The C++ demo requires CMake, a C++17 compiler and development files for OpenCV, libbsnnrt and libbsrpc. The build directory uses the chip suffix expected by the launcher. Use `CHIP=a1000` on Kalos or `CHIP=c1200` on Aura.

```bash
# On the board, from the repository root (use --chip a1000 on NX-3 where supported)
CHIP=c1200
python3 tools/zoo.py list
sh tools/verify.sh --chip "$CHIP" mobilenetv3-large-cls
sh tools/run.sh mobilenetv3-large-cls --chip "$CHIP"
sh tools/benchmark.sh mobilenetv3-large-cls --chip "$CHIP"

# Python sample (PyBSNN)
(cd runtime/python && python3 pybsnn_demo.py)

# C++ sample (native build on the board)
cmake -S runtime/cpp -B "runtime/cpp/build-$CHIP" -DCMAKE_BUILD_TYPE=Release
cmake --build "runtime/cpp/build-$CHIP" -j2
(cd runtime/cpp && bash run_demo.sh "$CHIP" mobilenetv3-large-cls)
```

To compile the models yourself, see [conversion/README.md](./conversion/README.md).

## License

The code and documentation in this repository are licensed under the MIT License, see [LICENSE](./LICENSE).

The models are derived from the third-party projects and datasets below. Use and redistribution of the compiled models must also follow their licenses:

| Component | Source | License |
|-|-|-|
| Model code and weights | [pytorch/vision (torchvision)](https://github.com/pytorch/vision) | BSD-3-Clause |
| Training data | [ImageNet-1k (non-commercial research use)](https://image-net.org/download) | Non-commercial research |
