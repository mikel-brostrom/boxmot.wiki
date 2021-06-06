## How to evaluate

0. Get a Yolov5-compatible model trained on the crowd-human-dataset:

https://drive.google.com/file/d/1gglIwqxaH2iTvy6lZlXuAcMpd_U0GCUb/view


1. Download MOT16 data from:

`https://motchallenge.net/data/MOT16/`

under downloads. The structure of the relevant part of the downloaded data:

```
~
├── TrackEval
    ├── data
        ├── MOT16
            ├── train
                ├── MOT16-02
                │   ├── det
                │   ├── gt
                │   ├── img1
                │   └── seqinfo.ini
                ├── MOT16-04
                ├── MOT16-05
                ├── MOT16-09
                ├── MOT16-10
                ├── MOT16-11
                └── MOT16-13


```

2. Then run:

`python3 track.py --source ~/TrackEval/data/MOT16/train/MOT16-XX/img1 --save-txt`

on all img folders and place the results under this cloned repo:

`https://github.com/JonathonLuiten/TrackEval ` (which according to: `https://github.com/dendorferpatrick/MOTChallengeEvalKit` is 'the new official python (MOT) evaluation code)

The results should be stored in a dedicated folder for the tracker's result, in this case 'ch_yolov5m_deep_sort':

```

trackeval
 ├── data
     ├── trackers
         ├── mot_challange
             ├── MOT16-train
                 ├── ch_yolov5m_deep_sort
                     ├── MOT16-02.txt
                     ├── MOT16-04.txt
                     ├── MOT16-05.txt
                     ├── MOT16-09.txt
                     ├── MOT16-10.txt
                     ├── MOT16-11.txt
                     ├── MOT16-13.txt

```

Then you can run the combined evaluation (on all sequences) by:

`cd trackeval`

`python scripts/run_mot_challenge.py --BENCHMARK MOT16 --TRACKERS_TO_EVAL ch_yolov5m_deep_sort --METRICS CLEAR Identity --USE_PARALLEL False --NUM_PARALLEL_CORES 4`

if you want to evaluate a single sequence you can use the --SEQ_INFO flag:

`python scripts/run_mot_challenge.py --SEQ_INFO MOT16-04 --BENCHMARK MOT16 --TRACKERS_TO_EVAL humancrowd_yolov5_deep_sort --METRICS CLEAR Identity --USE_PARALLEL False --NUM_PARALLEL_CORES 4`

NOTICE! That this evaluation is on the train MOT dataset

Obtained metrics:


```

CLEAR: ch_yolov5m_deep_sort-pedestrianMOTA      MOTP      MODA      CLR_Re    CLR_Pr    MTR       PTR       MLR       sMOTA     CLR_TP    CLR_FN    CLR_FP    IDSW      MT        PT        ML        Frag      
MOT16-02                           34.683    76.198    35.468    42.225    86.205    16.667    46.296    37.037    24.632    7530      10303     1205      140       9         25        20        268       
MOT16-04                           60.042    76.018    60.26     74.08     84.278    42.169    42.169    15.663    42.276    35230     12327     6572      104       35        35        13        362       
MOT16-05                           54.928    76.317    55.94     73.614    80.639    43.2      49.6      7.2       37.494    5019      1799      1205      69        54        62        9         154       
MOT16-09                           59.787    81.926    60.681    77.915    81.887    52        48        0         45.704    4096      1161      906       47        13        12        0         74        
MOT16-10                           52.63     74.655    53.572    64.182    85.814    31.481    53.704    14.815    36.363    7906      4412      1307      116       17        29        8         328       
MOT16-11                           57.717    83.9      58.153    80.717    78.153    52.174    37.681    10.145    44.722    7405      1769      2070      40        36        26        7         82        
MOT16-13                           31.135    68.18     32.14     47.109    75.886    11.215    57.009    31.776    16.145    5394      6056      1714      115       12        61        34        333       
COMBINED                           51.6      76.464    52.172    65.739    82.893    34.043    48.356    17.602    36.128    72580     37827     14979     631       176       250       91        1601      

Identity: ch_yolov5m_deep_sort-pedestrianIDF1      IDR       IDP       IDTP      IDFN      IDFP      
MOT16-02                           34.44     25.655    52.376    4575      13258     4160      
MOT16-04                           65.762    61.783    70.289    29382     18175     12420     
MOT16-05                           39.595    37.87     41.485    2582      4236      3642      
MOT16-09                           51.72     50.466    53.039    2653      2604      2349      
MOT16-10                           53.207    46.501    62.173    5728      6590      3485      
MOT16-11                           50.576    51.406    49.773    4716      4458      4759      
MOT16-13                           38.733    31.389    50.563    3594      7856      3514      
COMBINED                           53.777    48.213    60.793    53230     57177     34329     

Count: ch_yolov5m_deep_sort-pedestrianDets      GT_Dets   IDs       GT_IDs    
MOT16-02                           8735      17833     54        54        
MOT16-04                           41802     47557     118       83        
MOT16-05                           6224      6818      42        125       
MOT16-09                           5002      5257      27        25        
MOT16-10                           9213      12318     52        54        
MOT16-11                           9475      9174      65        69        
MOT16-13                           7108      11450     64        107       
COMBINED                           87559     110407    422       517


```

# Crowd-human Yolov5m Deep Sort compared to other online trackers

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
| **yolov5m_crowdhuman+deep_sort** | 51.6 | 53.8 | 25.1% | **13.0%** | **422** | <21 (Nvidia quadro P2000) |

We achieve state of the art results in ML (Ratio of mostly lost trajectories) and IDs (Number of identity switches).
By hovering over the metric in [this table](https://motchallenge.net/results/MOT16/) you can read about them.