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