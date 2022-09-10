Exporting your ReID models to TorchScript, ONNX, OpenVINO and TensorRT is as simple as:

```bash
python reid_export.py --weights /path/to/your/model.pt --include torchscript, onnx, ,openvino, engine
```

This script takes in a PT model and converts it the selected frameworks. 

We are currently working on TFLite export