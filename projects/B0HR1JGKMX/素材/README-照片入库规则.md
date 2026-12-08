# 实拍照片入库规则

把照片放进本文件夹（`素材/`）即可被 `bootstrap_run.py` 识别为真实产品图（该文件夹名属于 SOURCE_MARKERS）。

## 必需角度（至少 5 张）

| 建议文件名 | 内容 | 用途 |
| --- | --- | --- |
| `main-reference-01.jpg` | 正面平视，产品全貌 | 白底主参考 |
| `angle-reference-01.jpg` | 45° 斜角 | 立体形态、厚度 |
| `side-reference-01.jpg` | 正侧面 | 厚度、弯曲弧度 |
| `structure-reference-01.jpg` | 长槽孔特写 | 结构证据图 |
| `evidence-reference-01.jpg` | 螺纹管 + 螺纹口特写 | 螺纹证据图 |
| `package-reference-01.jpg` | 整套配件平铺 | 包装清单图 |

## 技术要求

- 格式：JPG / PNG / WEBP。**iPhone 的 .HEIC 请先转 JPG**（脚本会拒绝）。
- 尺寸：长边 ≥ 1500 px，单张 ≤ 10 MB。
- 背景：纯白或浅灰纯色最好，避免杂乱桌面、手指、反光过曝。
- 每个角度各 1-2 张即可，不需要大量重复。
