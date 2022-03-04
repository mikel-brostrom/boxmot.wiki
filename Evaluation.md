## How to evaluate

1. Download [this model](https://drive.google.com/file/d/1gglIwqxaH2iTvy6lZlXuAcMpd_U0GCUb/view), trained on the crowd-human-dataset, and place it under Yolov5_DeepSort_Pytorch/yolov5/weights/

2. Run the evaluation script

```bash
./MOT16_eval/eval.sh  
```

NOTICE! This MOT16 evaluation is performed on the train split, NOT the test split, as the test ground truth is not publicly available. However, this is not an issue as the train dataset is actually never used for training.

## Obtained metrics:

The best metrics for each release can be found here 

https://github.com/mikel-brostrom/Yolov5_DeepSort_Pytorch/releases

## Crowd-human Yolov5m Deep Sort compared to other online trackers

| Tracker  | MOTA | IDF1 | MT | ML | IDs | FPS
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| EAMTT | 52.5 | 53.3 | 19.9% | 34.9% | 910 | <5.5 |
| SORTwHPD16 | 59.8 | 53.8 | 25.4% | 22.7% | 1423 | <8.6 |
| DeepSORT2  | 61.4 | 62.2 | 32.8% | 18.2% | 781 | <6.4 |
| RAR16wVGG | 63.0 | 63.8 | 39.9% | 22.1% | 482 | <1.4 |
| VMaxx | 62.6 | 49.2 | 32.7% | 21.1% | 1389 | <3.9 | 
| TubeTK | 64.0 | 59.4 | 33.5% | 19.4% | 1117 | 1.0 |
| JDE | 64.4 | 55.8 | 35.4% | 20.0% | 1544 | 18.5 |
| TAP | 64.8 | 73.5 | 38.5% | 21.6% | 571 | <8.0 |
| CNNMTT | 65.2 | 62.2 | 32.4% | 21.3% | 946 | <5.3 |
| POI | 66.1 | 65.1 | 34.0% | 20.8% | 805 | <5.0 |
| CTrackerV1 | 67.6 | 57.2 | 32.9% | 23.1% | 1897 | 6.8 |
| FairMOT | 74.9 | 72.8 | 44.7% | 15.9% | 1074 | 25.9 |
| **yolov5m_crowdhuman+deep_sort_osnet_x0_25** (conf_thres=0.5) | 54.8 | 59.2 | 15.7% | 12.1% | 450 | <21 (Nvidia quadro P2000) |


We achieve state of the art results in ML (Ratio of mostly lost trajectories) and IDs (Number of identity switches).
By hovering over the metric in [this table](https://motchallenge.net/results/MOT16/) you can read about them.

Thanks to [zengjie617789](https://github.com/zengjie617789) for helping out with this evaluation!