## How to evaluate

1. Download [this model](https://drive.google.com/file/d/1gglIwqxaH2iTvy6lZlXuAcMpd_U0GCUb/view), trained on the crowd-human-dataset, and place it under Yolov5_DeepSort_Pytorch/yolov5/weights/

2. Run the evaluation script

```bash
./MOT16_eval/eval.sh  
```

## Obtained metrics

The best metrics for each release can be found here 

https://github.com/mikel-brostrom/Yolov5_DeepSort_Pytorch/releases

## Yolov5_DeepSort_OSNet compared to other online trackers

NOTICE! This MOT16 evaluation is performed on the train split, NOT the test split, as the test ground truth is not publicly available. However, this is not an issue as the train dataset is actually never used for training.

| Tracker  | HOTA(↑) | IDF1(↑) | MOTA(↑) | AssA(↑) | DetA(↑) | IDs(↓) | FPS(↑)
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
39.3  49.5  52.4  36.3  43.1  8,4316.3TPM [39]PR2020
41.5  52.6  54.2  40.9  42.5  1,8240.8DeepMOT [65]CVPR2020
42.4  53.8  53.7  42.7  42.5  1,9474.9Tracktor++ [1]ICCV2019
44.8  55.1  56.3  45.1  44.9  1,9871.5TubeTK [37]CVPR2020
48.0  58.6  63.0  45.1  51.4  4,1373.0ArTIST [45]CVPR2021
48.9  59.7  62.3  48.3  50.0  2,0624.5MPNTrack [6]CVPR2020
49.0  61.7  58.8  51.1  47.3  1,1856.5CenterTrack [77]ECCV2020
52.2  64.7  67.8  51.0  53.8  3,0393.8TransTrack [50]arxiv2021
54.1  63.5  75.2  47.9  61.6  3,60359.2TransCenter [64]arxiv2021
54.5  62.2  73.2  49.7  60.1  4,6141.0GSDT [59]ICRA2021
55.5  68.7  66.2  54.8  56.4  3,3184.9PermaTrack [54]ICCV2021
55.5  68.9  73.8  53.1  58.5  3,69911.9MAT [19]NC2022
56.0  69.2  67.1  57.2  55.1  1,27911.5CSTrack [30]arxiv2020
59.3  72.6  74.9  57.9  61.1  3,56715.8FairMOT [74]IJCV2021
59.3  72.3  73.7  58.0  60.9  3,30325.9ReMOT [67]IVC2021
59.7  72.0  77.0  57.1  62.8  2,8531.8CrowdTrack [48]AVSS2021
60.3  73.6  75.6  59.3  61.5  2,544140.8CorrTracker [57]CVPR2021
60.7  73.6  76.5  58.9  62.9  3,36915.6RelationTrack [68]arxiv2021
61.0  74.7  73.8  61.5  60.6  1,3748.5TransMOT [9]arxiv2021
61.7  75.1  76.7  59.9  63.7  2,3461.1GRTU [58]ICCV2021
62.0  75.0  74.9  62.1  62.1  1,8123.6MAATrack [49]WACVw2022
62.0  75.9  79.4  60.2  64.2  1,452189.1ByteTrack [73]arxiv202163.177.380.362.064.52,19629.6


We achieve state of the art results in IDs (Number of identity switches) by a large margin.
By hovering over the metric in [this table](https://motchallenge.net/results/MOT16/) you can read about them.

Thanks to [zengjie617789](https://github.com/zengjie617789) for helping out with this evaluation!