## Tracker Configuration Results

### Same tracker config, only changing warp mode for ECC

| Warp Mode                         | HOTA    | MOTA    | IDF1    |
|-----------------------------------|---------|---------|---------|
| `cv2.MOTION_TRANSLATION`          | 69.25   | 75.908  | 83.199  |
| `cv2.MOTION_EUCLIDEAN` (rotated + shifted) | 68.935  | 75.871  | 82.271  |
| `cv2.MOTION_AFFINE` (shift + rotate + shear) | 68.543  | 75.932  | 81.580  |
| `cv2.MOTION_HOMOGRAPHY` (3D)      | 67.154  | 75.155  | 79.248  |

---

### With translation (`cv2.MOTION_TRANSLATION`)

| Scale Factor | HOTA    | MOTA    | IDF1    |
|--------------|---------|---------|---------|
| **0.25**     | 69.012  | 75.923  | 82.558  |
| **0.20**     | 69.102  | 75.938  | 82.840  |
| **0.15**     | 69.250  | 75.908  | 83.199  |
| **0.10**     | 68.742  | 76.005  | 82.110  |

### With translation (`cv2.MOTION_TRANSLATION`) and Scale Factor **0.15**

| Scale Factor | HOTA    | MOTA    | IDF1    |
|--------------|---------|---------|---------|
| **0.25**     | 69.012  | 75.923  | 82.558  |
| **0.20**     | 69.102  | 75.938  | 82.840  |
| **0.15**     | 69.250  | 75.908  | 83.199  |
| **0.10**     | 68.742  | 76.005  | 82.110  |