Exporting your ReID models to TorchScript, ONNX, OpenVINO, TensorRT and TFLite is as simple as:

```bash
python reid_export.py --weights /path/to/your/model.pt --include torchscript, onnx, engine
```

This script takes in a PT model and converts it the selected frameworks.