Asked [here](https://github.com/mikel-brostrom/Yolov5_StrongSORT_OSNet/discussions/602). MOT17 results:

|               | 1280          | Full images   |
| ------------- | ------------- | ------------- |
| IDF1          | 70.199        | 72.399        |
| MOTA          | 63.701        | 63.781        |
| HOTA          | 55.69         | 56.783        |

The execution time is barely affected by using the full image. This is because the detections are resized to 128x256 by the ReID preprocessing before they are fed to the ReID model.