# 混元 DiT（Hunyuan，騰訊）

> 資料截至：2026-03-29

## 基本資訊

| 欄位 | 資料 |
|------|------|
| **平台名稱** | Hunyuan DiT（混元）|
| **廠商** | Tencent（騰訊）|
| **最新模型** | Hunyuan DiT v1.2 |
| **發布日期** | 2024 年中 |
| **架構** | Diffusion Transformer (DiT) |
| **狀態** | Active — 開源可用 |

## 核心能力

| 能力 | 支援狀況 |
|------|---------|
| Text-to-Image | ✅ |
| Text Rendering | ⭐⭐⭐ Good — 中英文文字渲染 |
| Prompt Language | 🇨🇳 中文 + 🇬🇧 英文 |
| ControlNet | ✅（社區支援）|
| Fine-tuning | ✅ |
| Open Source | ✅ |

## 開源資訊

| 欄位 | 資料 |
|------|------|
| **開源** | ✅ 模型權重開源 |
| **HuggingFace** | tencent/HunyuanDiT-v1.2-Diffusers |
| **Diffusers** | ✅ |
| **ComfyUI** | ✅（社區支援）|
| **API 平台** | 騰訊雲混元大模型平台 |

### 本地部署範例

```python
from diffusers import HunyuanDiTPipeline
import torch

pipe = HunyuanDiTPipeline.from_pretrained(
    "tencent/HunyuanDiT-v1.2-Diffusers",
    torch_dtype=torch.float16
).to("cuda")

image = pipe(
    prompt="一座古色古香的中式庭院，秋天的銀杏葉鋪滿地面，"
           "陽光透過窗欞灑落在青石板上，寧靜致遠的氛圍",
    num_inference_steps=50,
    guidance_scale=6.0,
).images[0]
image.save("courtyard.png")
```

### 騰訊雲 API（示意）

```python
import tencentcloud
# 透過騰訊雲 Hunyuan API 呼叫
# 具體 SDK 用法參考：cloud.tencent.com/document/product/1729
```

## 定價

| 方案 | 說明 |
|------|------|
| **開源模型** | 免費（本地部署）|
| **騰訊雲 API** | 按量付費（查閱騰訊雲定價）|

## 優勢

1. **開源 DiT 架構** — 騰訊自研 Diffusion Transformer
2. **大廠支持** — 騰訊資源與騰訊雲生態
3. **中英雙語** — 原生支援中英文 prompt
4. **Diffusers 集成** — 主流框架一鍵使用

## 劣勢

1. 社區活躍度不如 Kolors、CogView
2. HuggingFace 模型頁面需認證
3. 消費端產品不突出（無類似即夢 AI 的獨立 App）
4. 更新迭代節奏不夠快

## Prompt 範例

### 範例 1：中式建築
```
Prompt: 一座傳統中國宮殿建築，紅牆金瓦，
宮殿前有漢白玉欄杆和石雕，
夕陽西下的金色光線照射在建築上，
紀錄片般的真實質感
```

### 範例 2：自然風光
```
Prompt: 九寨溝的五彩池，清澈見底的湖水倒映著秋天的彩色森林，
陽光穿透水面照亮水底的鈣華沉積，
超高清風景攝影
```

### 範例 3：概念藝術
```
Prompt: 一座漂浮在雲端的中式仙山，
瀑布從仙山邊緣傾瀉而下消失在雲海中，
仙鶴盤旋其間，奇幻概念藝術風格
```

## 參考連結

- HuggingFace：https://huggingface.co/tencent/HunyuanDiT-v1.2-Diffusers
- 騰訊混元：https://hunyuan.tencent.com/
- 騰訊雲：https://cloud.tencent.com/
