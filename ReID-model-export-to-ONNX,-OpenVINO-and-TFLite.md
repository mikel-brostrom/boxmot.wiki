Exporting your ReID models to ONNX, OpenVINO and TFLite is as simple as:

```bash
python reid_export.py --weights /path/to/your/model.pt
```

This script takes in a PT model and converts it to ONNX, the ONNX model is then converted to OpenVINO, which in its turn is
converted to TFLite. We do not support dynamic model inputs at the moment for ReID models, due to issues going from OpenVINO to TFLite.
`mobilenet` and `resten50` converts to all three, `osnet` only to ONNX

