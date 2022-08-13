Exporting your ReID models to TorchScript, ONNX, OpenVINO, TensorRT and TFLite is as simple as:

```bash
python reid_export.py --weights /path/to/your/model.pt --include torchscript, onnx, openvino, engine, tflite
```

This script takes in a PT model and converts it the selected frameworks. For TFLite export the pipeline looks as follows ONNX --> OpenVINO --> TFLite

We do not support dynamic model inputs at the moment for ReID models, due to issues going from OpenVINO to TFLite. We have issues at the moment exporting the OSNet models to TFLite.

