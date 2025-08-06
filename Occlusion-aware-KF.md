AMS in this article: https://arxiv.org/pdf/2309.10360

BYTETRACK w. occlusion aware KF: 
```bash
2025-08-06 17:56:38.992 | INFO     | boxmot.engine.val:run_trackeval:425 - {"HOTA": 68.267, "AssA": 70.057, "AssRe": 75.479, "MOTA": 78.117, "IDSW": 189, "IDF1": 79.767, "IDs": 407}
```
BYTETRACK DEFAULT KF:
```bash
2025-08-06 17:58:53.266 | INFO     | boxmot.engine.val:run_trackeval:425 - {"HOTA": 67.68, "AssA": 69.145, "AssRe": 75.031, "MOTA": 78.039, "IDSW": 198, "IDF1": 79.157, "IDs": 409}
```
BOTSORT w. occlusion aware KF:
```bash
2025-08-06 16:31:40.480 | INFO     | boxmot.engine.val:run_trackeval:425 - {"HOTA": 69.072, "AssA": 72.044, "AssRe": 77.152, "MOTA": 78.098, "IDSW": 124, "IDF1": 82.316, "IDs": 364}
```
BOTSORT DEFAULT KF:
```bash
2025-08-06 16:32:51.574 | INFO     | boxmot.engine.val:run_trackeval:425 - {"HOTA": 68.888, "AssA": 71.15, "AssRe": 76.626, "MOTA": 78.232, "IDSW": 145, "IDF1": 81.331, "IDs": 371}
```