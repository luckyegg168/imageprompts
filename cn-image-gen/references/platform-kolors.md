# Kolors / 可圖（快手 / Kuaishou）

> 資料截至：2026-03-29

## 基本資訊

| 欄位 | 資料 |
|------|------|
| **平台名稱** | Kolors（可圖）|
| **廠商** | Kuaishou Technology（快手科技）|
| **最新模型** | Kolors 1.0 + CoTyle（2025-11）|
| **發布日期** | 2024-07-06（開源）|
| **架構** | Latent Diffusion（基於 SDXL）+ ChatGLM3-6B Text Encoder |
| **狀態** | Active — 開源維護中 |

## 核心能力

| 能力 | 支援狀況 |
|------|---------|
| Text-to-Image | ✅ |
| Image-to-Image | ✅（KolorsImg2ImgPipeline）|
| Inpainting | ✅（Kolors-Inpainting）|
| ControlNet | ✅（Canny、Depth、Pose）|
| IP-Adapter | ✅（Plus + FaceID-Plus）|
| Text Rendering | ⭐⭐⭐⭐ Good — 中英文文字渲染 |
| Character Reference | ✅（IP-Adapter-FaceID-Plus）|
| Virtual Try-On | ✅（Kolors-Virtual-Try-On）|
| LoRA / DreamBooth | ✅ |
| Negative Prompt | ✅ |
| Max Resolution | 1024×1024 原生，支援多種比例 |
| Prompt Language | 🇨🇳 中文 + 🇬🇧 英文（context 256 tokens）|

## 開源生態（最完整的中文開源生圖生態）

| 模組 | 說明 |
|------|------|
| **Kolors 基礎模型** | Kwai-Kolors/Kolors |
| **ControlNet** | Kwai-Kolors/Kolors-ControlNet-Canny/Depth/Pose |
| **IP-Adapter** | Kwai-Kolors/Kolors-IP-Adapter-Plus |
| **FaceID** | Kwai-Kolors/Kolors-IP-Adapter-FaceID-Plus |
| **Inpainting** | Kwai-Kolors/Kolors-Inpainting |
| **Virtual Try-On** | Kwai-Kolors/Kolors-Virtual-Try-On |
| **CoTyle** | 2025-11 新增的創意模組 |

## API 與部署

| 欄位 | 資料 |
|------|------|
| **開源** | ✅ 完全開源 |
| **License** | Apache-2.0（代碼）；商用 MAU<3 億免費，>3 億需授權 |
| **HuggingFace** | Kwai-Kolors/Kolors（853 likes）|
| **GitHub** | github.com/Kwai-Kolors/Kolors（4.6K stars）|
| **Diffusers** | ✅ KolorsPipeline（≥ 0.30.0）|
| **ComfyUI** | ✅ |
| **ModelScope** | ✅ |
| **推理提供商** | fal.ai 等 |
| **GPU 需求** | CUDA 11.7+, PyTorch 1.13.1+ |

### 本地部署範例（Python + Diffusers）

```python
from diffusers import KolorsPipeline
import torch

pipe = KolorsPipeline.from_pretrained(
    "Kwai-Kolors/Kolors",
    torch_dtype=torch.float16,
    variant="fp16"
).to("cuda")

image = pipe(
    prompt="一位身穿漢服的少女站在櫻花樹下，春風拂面，花瓣飄落，"
           "柔和的自然光，淺景深，攝影級寫實",
    negative_prompt="低品質, 模糊, 變形, 多餘手指",
    num_inference_steps=50,
    guidance_scale=6.5,
).images[0]
image.save("hanfu_girl.png")
```

### ControlNet 使用範例

```python
from diffusers import KolorsControlNetPipeline, ControlNetModel
import torch

controlnet = ControlNetModel.from_pretrained(
    "Kwai-Kolors/Kolors-ControlNet-Canny",
    torch_dtype=torch.float16
)
pipe = KolorsControlNetPipeline.from_pretrained(
    "Kwai-Kolors/Kolors",
    controlnet=controlnet,
    torch_dtype=torch.float16,
).to("cuda")
```

## 定價

| 方案 | 說明 |
|------|------|
| **本地部署** | 免費（開源）|
| **第三方 API** | fal.ai 等平台可能收費 |
| **商用授權** | MAU < 3 億免費；> 3 億需郵件申請 |

## 評測成績

| 指標 | 分數 | 對比 |
|------|------|------|
| **MPS（人類偏好）** | 10.3 | > Midjourney v6（10.2）|
| **FlagEval** | 整體第二 | 中英文主觀質量第一 |
| **視覺吸引力** | 3.59 | 人類評估 |
| **文本忠實度** | 3.99 | 人類評估 |
| **整體滿意度** | 4.17 | 人類評估 |

## 優勢

1. **完全開源** — 可本地部署、微調、商用
2. **原生中英雙語** — ChatGLM3 Text Encoder，中文理解深入
3. **生態最完整** — ControlNet、IP-Adapter、Inpainting、LoRA、Virtual Try-On
4. **社區活躍** — HuggingFace 100+ Spaces
5. **中文文字渲染佳** — 開源模型中 top tier

## 劣勢

1. SDXL 基底架構較舊，未來迭代節奏不明
2. 主程式碼庫近 2 年無重大更新
3. 商用授權需郵件申請（非自動化流程）

## Prompt 範例

### 範例 1：古風人像
```
Prompt: 一位身穿白色漢服的年輕女子，手持團扇，站在荷花池邊，
夏日午後的柔光，水面倒映著亭台樓閣，空靈飄逸的氛圍
Negative: 低品質, 模糊, 變形, 多餘手指, 水印
Steps: 50 | CFG: 6.5 | Size: 1024x1024
```

### 範例 2：動漫風格
```
Prompt: 動漫風格，一個戴著貓耳耳機的少女坐在窗邊，
窗外是東京的夜景，桌上放著筆記型電腦和一杯奶茶，
溫暖的室內燈光，lo-fi 風格的配色
Negative: 寫實, 照片, 3D, 低品質
Steps: 50 | CFG: 7.0 | Size: 1024x1024
```

### 範例 3：產品攝影
```
Prompt: 一雙白色運動鞋放在簡約的展示台上，
側面45度角，柔和的攝影棚燈光，純白背景，
商品攝影風格，銳利細節，4K 品質
Negative: 模糊, 暗沉, 雜亂背景
Steps: 40 | CFG: 7.0 | Size: 1024x1024
```

### 範例 4：風景攝影
```
Prompt: 張家界國家森林公園的石柱群，雲海繚繞其間，
清晨金色陽光穿透雲層，壯麗的自然景觀，
廣角鏡頭，超高清國家地理攝影風格
Negative: 動畫, 插畫, 人工感, 低解析度
Steps: 50 | CFG: 6.5 | Size: 1024x1024
```

### 範例 5：虛擬試穿（Virtual Try-On）
```
使用 Kolors-Virtual-Try-On 模型
Input: 人物圖片 + 服裝圖片
Output: 穿著指定服裝的人物圖片
```

## 參考連結

- GitHub：https://github.com/Kwai-Kolors/Kolors
- HuggingFace：https://huggingface.co/Kwai-Kolors
- 技術報告：arXiv（見 GitHub README）
