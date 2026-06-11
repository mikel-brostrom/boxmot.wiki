## Head experiments

```bash
========================================================================
  ALL EXPERIMENTS COMPLETE
  Results in: runs/ablation_csl_tinyvit_23m_head/
========================================================================
Compare with:
  uv run python tools/ablation_summary.py runs/ablation_csl_tinyvit_23m_head


═════════════════════════════════════════════════════════════════════════════════════
  ABLATION SUMMARY: runs/ablation_csl_tinyvit_23m_head  (12 experiments)
═════════════════════════════════════════════════════════════════════════════════════

Experiment                                  mAP      R1   Δ mAP Best@   Loss    Trip
───────────────────────────────────────────────────────────────────────────────────────
1_pool/a_gem_only                        88.79%  95.31%   +0.52   190  1.202  0.5083 ★
4_combo/b_gem_headwarm10_no_branch       88.77%  95.31%   +0.50   190  1.214  0.5123
4_combo/a_gem_branch_no_headwarm         88.50%  95.19%   +0.23   200  1.209  0.5201
0_baseline/b_full_gem_branch_headwarm10  88.27%  95.16%   +0.00   200  1.235  0.5365
2_metric/b_branch_weight_0.25            87.76%  95.16%   -0.51   200  1.247  0.5179
2_metric/a_branch_only_w0.5              87.47%  95.16%   -0.80   180  1.230  0.5129
2_metric/c_branch_weight_1.0             87.42%  94.63%   -0.85   200  1.252  0.5241
0_baseline/a_top3_avg_rawmean            86.92%  95.01%   -1.35   200  1.222  0.5072
4_combo/c_branch_headwarm10_avg          85.74%  94.69%   -2.53   200  1.269  0.5171
3_headwarm/a_head_5                      84.79%  93.91%   -3.48   200  1.281  0.5130
3_headwarm/b_head_10                     84.21%  94.06%   -4.06   200  1.271  0.5110
3_headwarm/c_head_20                     83.64%  93.38%   -4.63   200  1.314  0.5235
───────────────────────────────────────────────────────────────────────────────────────
  Baseline: 88.27% mAP  |  Δ mAP = experiment − baseline

⚠  Possibly undertrained (best epoch near end):
   0_baseline/a_top3_avg_rawmean: best@200/200
   0_baseline/b_full_gem_branch_headwarm10: best@200/200
   2_metric/b_branch_weight_0.25: best@200/200
   2_metric/c_branch_weight_1.0: best@200/200
   3_headwarm/a_head_5: best@200/200
   3_headwarm/b_head_10: best@200/200
   3_headwarm/c_head_20: best@200/200
   4_combo/a_gem_branch_no_headwarm: best@200/200
   4_combo/c_branch_headwarm10_avg: best@200/200

┌─ 0_baseline
│  b_full_gem_branch_headwarm10   mAP=88.27%  R1=95.16%
│  a_top3_avg_rawmean             mAP=86.92%  R1=95.01%
└─ Spread: 1.35% → SIGNIFICANT (Δ=1.35%)

┌─ 1_pool
│  a_gem_only                     mAP=88.79%  R1=95.31%
└─ Spread: 0.00% → INCONCLUSIVE (<0.5%)

┌─ 2_metric
│  b_branch_weight_0.25           mAP=87.76%  R1=95.16%
│  a_branch_only_w0.5             mAP=87.47%  R1=95.16%
│  c_branch_weight_1.0            mAP=87.42%  R1=94.63%
└─ Spread: 0.34% → INCONCLUSIVE (<0.5%)

┌─ 3_headwarm
│  a_head_5                       mAP=84.79%  R1=93.91%
│  b_head_10                      mAP=84.21%  R1=94.06%
│  c_head_20                      mAP=83.64%  R1=93.38%
└─ Spread: 1.15% → SIGNIFICANT (Δ=1.15%)

┌─ 4_combo
│  b_gem_headwarm10_no_branch     mAP=88.77%  R1=95.31%
│  a_gem_branch_no_headwarm       mAP=88.50%  R1=95.19%
│  c_branch_headwarm10_avg        mAP=85.74%  R1=94.69%
└─ Spread: 3.03% → SIGNIFICANT (Δ=3.03%)
```

## Resize vs Resize Pad

```bash
(boxmot) ➜  boxmot git:(codex/remove-backward-compat-shims) ✗ MPLCONFIGDIR=/tmp/matplotlib uv run python tools/analysis/reid_embeddings.py \
  --checkpoints \
    runs/ablation_csl_tinyvit_23m_scientific/0_control/a_concat_512/best.pt \
    runs/ablation_csl_tinyvit_23m_scientific/1_preprocess/a_resize_pad_concat_512/best.pt \
  --model csl_tinyvit_23m csl_tinyvit_23m \
  --preprocess resize resize_pad \
  --dataset market1501 \
  --data-dir ./Market-1501-v15.09.15 \
  --device mps \
  --imgsz 384,128 \
  --batch-size 64 \
  --flip-tta \
  --skip-tsne \
  --output runs/reid_analysis/csl23m_resize_vs_resize_pad_matched

============================================================
ReID Embedding Analysis
============================================================
Dataset:     market1501
Data dir:    ./Market-1501-v15.09.15
Device:      mps
Checkpoints: 2
Preprocess:  resize, resize_pad
Output:      runs/reid_analysis/csl23m_resize_vs_resize_pad_matched

Query: 3368 images  |  Gallery: 15913 images

─── Loading a_concat_512/best.pt ───
  Model: csl_tinyvit_23m  |  Params: 25,219,714  |  GMACs: 7.42  |  GFLOPs: 14.83  |  Epoch: 200
  Preprocess: resize
  Extracting query features (flip-TTA)...
    Extracting:   0%|                                                                            | 0/53 [00:00<?, ?
    → 3368 × 1536-d                                                                                                        
  Extracting gallery features (flip-TTA)...
    → 15913 × 1536-d                                                                                                       
  Computing metrics...
    mAP=89.00%  R1=95.34%  R5=98.52%  R10=99.05%
  Computing distance stats (query split, 3368 samples)...
    Intra-class: med=0.2799  mean=0.3026  std=0.1341
    Inter-class: med=1.0038  mean=0.9896  std=0.1104
    Separation:  0.7239
  Computing per-identity AP...
    750 IDs  |  AP range: [0.30%, 100.00%]  std=0.1719

─── Loading a_resize_pad_concat_512/best.pt ───
  Model: csl_tinyvit_23m  |  Params: 25,219,714  |  GMACs: 7.42  |  GFLOPs: 14.83  |  Epoch: 190
  Preprocess: resize_pad
  Extracting query features (flip-TTA)...
    → 3368 × 1536-d                                                                                                        
  Extracting gallery features (flip-TTA)...
    → 15913 × 1536-d                                                                                                       
  Computing metrics...
    mAP=88.07%  R1=94.66%  R5=98.13%  R10=98.96%
  Computing distance stats (query split, 3368 samples)...
    Intra-class: med=0.2652  mean=0.2912  std=0.1377
    Inter-class: med=1.0012  mean=0.9880  std=0.1063
    Separation:  0.7360
  Computing per-identity AP...
    750 IDs  |  AP range: [2.02%, 100.00%]  std=0.1768

────────────────────────────────────────────────────────────
Generating plots...
  Saved distance histograms → runs/reid_analysis/csl23m_resize_vs_resize_pad_matched/distance_histograms.png
  Saved per-identity AP plot → runs/reid_analysis/csl23m_resize_vs_resize_pad_matched/per_identity_ap.png
  Saved comparison bars → runs/reid_analysis/csl23m_resize_vs_resize_pad_matched/comparison.png
  Saved summary → runs/reid_analysis/csl23m_resize_vs_resize_pad_matched/summary.json

============================================================
COMPARISON TABLE
============================================================
Model                              Params    GMACs   GFLOPs      mAP       R1       R5      R10      Sep
────────────────────────────────────────────────────────────────────────────────────────────────────────
csl_tinyvit_23m                25,219,714     7.42    14.83  89.00%  95.34%  98.52%  99.05%  0.7239
csl_tinyvit_23m (a_resize_pad_concat_512) 25,219,714     7.42    14.83  88.07%  94.66%  98.13%  98.96%  0.7360
============================================================

All outputs saved to: runs/reid_analysis/csl23m_resize_vs_resize_pad_matched/
```

<img width="900" alt="comparison" src="https://github.com/user-attachments/assets/9ae9704d-de4f-4090-97ca-74e3bd149e26" />

<img width="900" alt="distance_histograms" src="https://github.com/user-attachments/assets/9bcb5030-1f4a-4f13-8f06-b9fbc502d596" />

<img width="900" alt="per_identity_ap" src="https://github.com/user-attachments/assets/de852f35-e435-4ab5-adec-eb91a54a94b8" />

```bash
By the script’s Sep statistic, resize_pad separates slightly better:

resize:     Sep = 0.7239
resize_pad: Sep = 0.7360
delta:      +0.0121
That gain is tiny. It comes mostly from positives being closer together:

Intra median:
resize     0.2799
resize_pad 0.2652  better

Inter median:
resize     1.0038
resize_pad 1.0012  slightly worse
So resize_pad tightens same-ID embeddings a bit, but does not push different IDs farther apart. Net separation improves by only +0.0121.

The more important result is that retrieval got worse with resize_pad:

mAP: 89.00% -> 88.07%  (-0.93)
R1:  95.34% -> 94.66%  (-0.68)
R5:  98.52% -> 98.13%  (-0.39)
```

