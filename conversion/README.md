English | [简体中文](./README_cn.md)

# MobileNetV3 Model Conversion

The packages under `model/` are compiled from the configs under `configs/` with BSTNNX 8.3.1 (`bstnnx_run`, compiler `8.3.1-de1720ad`). Training code is not part of this repository.

## Steps

1. **Float ONNX**: Float ONNX models used by the published packages are placed under `assets/` and referenced by `model_path` in each config.
2. **Calibration data**: Calibration datasets are not bundled; prepare the folder referenced by `input_data_set_path` in the target YAML.
3. **Compile**　Run the following commands from the repository root on a host with BSTNNX 8.3.1.

```bash
cd conversion
bstnnx_run --config configs/c1200/mobilenetv3-large-cls-c1200/classify.yaml
```

4. **Verify the output**　Test the new package in a separate directory. Keep the distributed files and checksums intact. When publishing a new version, update the packages, configs, checksum records and test reports together.

## Compile configs

| Platform | Package | Config | Float model (`model_path`) | Included | Calibration input |
|-|-|-|-|-|-|
| NX-3000-D008-M | `mobilenetv3-large-cls-a1000` | [configs/a1000/mobilenetv3-large-cls-a1000/classify.yaml](configs/a1000/mobilenetv3-large-cls-a1000/classify.yaml) | `./assets/mobilenetv3-large-cls/mobilenetv3-large-cls.onnx` | Yes | `./calibration_npy/mobilenetv3-large-cls` |
| NX-5000-D016-M | `mobilenetv3-large-cls-c1200` | [configs/c1200/mobilenetv3-large-cls-c1200/classify.yaml](configs/c1200/mobilenetv3-large-cls-c1200/classify.yaml) | `./assets/mobilenetv3-large-cls/mobilenetv3-large-cls.onnx` | Yes | `./calibration_npy/mobilenetv3-large-cls` |
