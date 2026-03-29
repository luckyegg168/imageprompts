---
name: cn-image-gen
description: >
  中國 AI 圖像生成平台的完整參考技能。涵蓋 Seedream（字節跳動/即夢 AI）、
  Kolors（快手）、CogView（智譜 AI）、通義萬相（阿里巴巴）、
  Hunyuan（騰訊混元）、文心一格（百度，已下線）、MiniMax/Hailuo AI、
  LiblibAI 等中國主流平台的功能比較、API 用法、定價、
  prompt 撰寫指南與範例庫。
  當使用者提到任何中國 AI 圖像生成、Seedream、即夢、Kolors、
  CogView、通義萬相、混元、Hunyuan、文心一格、LiblibAI、
  中文文字渲染、中國 AI 繪圖、國產 AI 繪圖、國內生圖、
  火山引擎圖像、DashScope 圖像、智譜圖像等關鍵字時觸發此技能。
  也適用於使用者需要選擇中國圖像生成平台、比較中國 AI 繪圖工具、
  撰寫中文圖像 prompt、使用中國雲服務商圖像 API、
  或在中國大陸環境部署圖像生成模型的場景。
---

# 中國 AI 圖像生成技能（Chinese AI Image Generation Skill）

> 涵蓋中國 6+ 主流 AI 圖像生成平台的完整參考，含功能比較、中文 prompt 撰寫、API 整合
>
> 資料截至：2026-03

---

## 如何使用此技能

| 需求 | 讀哪裡 |
|------|--------|
| 選擇適合的平台 | 下方「快速選擇指南」或 `references/comparison-matrix.md` |
| 撰寫中文圖像 prompt | 下方「Prompt 黃金公式」或 `references/prompt-guide.md` |
| 查詢 Seedream 細節 | `references/platform-seedream.md` |
| 查詢 Kolors 細節 | `references/platform-kolors.md` |
| 查詢 CogView 細節 | `references/platform-cogview.md` |
| 查詢通義萬相細節 | `references/platform-tongyi.md` |
| 查詢 Hunyuan 細節 | `references/platform-hunyuan.md` |
| 查詢其他平台 | `references/platform-others.md` |
| 跨平台比較數據 | `references/comparison-matrix.md` |
| 能力雷達圖數據 | `references/radar-scores.json` |

---

## 快速選擇指南

| 需求場景 | 首選 | 備選 | 原因 |
|---------|------|------|------|
| 🎯 **中文文字渲染（閉源）** | **Seedream** | CogView（智譜 API）| Seedream Glyph-Aligned ByT5 中文渲染業界最佳 |
| 🎯 **中文文字渲染（開源）** | **CogView4** | Kolors | CogView4 中文準確度 SOTA（0.6969） |
| 🖼️ **本地部署 + 完整生態** | **Kolors** | CogView4 | Kolors 生態最完整（ControlNet+IP-Adapter+LoRA）|
| 🏢 **企業級 API** | **Seedream（火山引擎）** | 通義萬相（阿里雲）| 大廠 API 穩定性與 SLA 保障 |
| 🎬 **圖+視頻一站式** | **通義萬相** | Seedream（即夢 AI）| 萬相的圖像+視頻+角色扮演多模態整合最全面 |
| 📐 **設計+海報** | **Seedream** | CogView4 | 文字渲染能力 + 即夢 AI 設計工具鏈 |
| 🔬 **學術研究** | **CogView4** | Hunyuan | Apache 2.0 + 論文完整 + 可復現 |
| 💰 **零成本入門** | **Kolors** | CogView4 | 完全開源免費，Apache 2.0 |
| 👗 **虛擬試穿** | **Kolors** | — | 唯一提供 Virtual Try-On 能力 |
| 🎨 **社區探索 LoRA** | **LiblibAI** | 自部署 Kolors | 最大中文 AI 繪圖模型社區 |
| 📱 **消費端最佳體驗** | **即夢 AI** | 通義萬相 | 即夢 AI 消費端體驗最好，功能最豐富 |

---

## 平台狀態速查

| 平台 | 廠商 | 最新版本 | 開源 | 中文文字渲染 | API | 狀態 |
|------|------|---------|------|------------|-----|------|
| **Seedream** | 字節跳動 | 5.0 | ❌ | ⭐⭐⭐⭐⭐ | ✅ 火山引擎 | 🟢 Active |
| **Kolors** | 快手 | 1.0 | ✅ Apache 2.0 | ⭐⭐⭐⭐ | 自部署 | 🟢 Active |
| **CogView** | 智譜 AI | 4-6B | ✅ Apache 2.0 | ⭐⭐⭐⭐⭐ | ✅ 智譜平台 | 🟢 Active |
| **通義萬相** | 阿里巴巴 | 2.6 | 部分 | ⭐⭐⭐⭐ | ✅ 阿里雲 | 🟢 Active |
| **Hunyuan** | 騰訊 | DiT v1.2 | ✅ | ⭐⭐⭐ | ✅ 騰訊雲 | 🟢 Active |
| **文心一格** | 百度 | — | ❌ | — | ⚠️ 已整合 | 🔴 已下線 |
| **LiblibAI** | 社區 | — | 平台 | — | ✅ | 🟢 Active |

> ⚠️ **文心一格**（百度）已於 2025 年下線，功能整合到 ERNIE Bot / 千帆平台。

---

## Prompt 黃金公式

### 通用結構

```
[主體描述] + [外觀/細節] + [場景/背景] + [構圖/鏡頭] + [光線] + [風格/媒介] + [品質修飾]
```

### 平台風格差異

| 平台 | Prompt 語言 | 風格 | Negative Prompt |
|------|------------|------|----------------|
| Seedream / 即夢 AI | 全中文自然語言 | 對話式，不需堆砌關鍵字 | ❌ 不支援 |
| Kolors | 中英混合最佳 | 關鍵字 + 描述 | ✅ |
| CogView4 | 中文自然語言 | 支持長 prompt，需啟用 `with_text_rendering` | ✅ |
| 通義萬相 | 中文優先 | 結構化描述（主體/場景/風格）| ✅ |
| Hunyuan | 中英皆可 | Diffusers 標準格式 | ✅ |

### 快速範例

**中國風水墨**
```
遠山雲霧繚繞，古松倚崖而生，山腳溪流旁一座石拱小橋，
春日清晨，空靈悠遠。水墨畫風格，濃淡乾濕皆備，大面積留白。
```

**商業產品攝影**
```
一瓶翡翠綠色的精華液，置於白色大理石檯面上，旁邊點綴新鮮綠葉和水珠。
純淨白色背景，柔和漫射光，極簡商業攝影風格，適合電商主圖。
```

**帶文字海報**
```
一張中秋節促銷海報，畫面中央大字「花好月圓」，副標題「中秋特惠全場八折」。
深藍色夜空背景，金色滿月，紅色燈籠點綴，中國傳統節日風格。
```

> 完整 prompt 模板、跨平台對照、Negative Prompt 指南 → `references/prompt-guide.md`

---

## API 整合入門

### Seedream（火山引擎）

```python
import requests, json, base64

resp = requests.post(
    "https://visual.volcengineapi.com/",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={
        "req_key": "jimeng_high_aes_general_v21_L",
        "prompt": "一隻穿著宇航服的柴犬站在月球表面",
        "model_version": "doubao-seedream-5-0-lite",
        "width": 1024,
        "height": 1024,
        "seed": -1,
    }
)
```

### CogView4（智譜 AI）

```python
from zhipuai import ZhipuAI

client = ZhipuAI(api_key="YOUR_KEY")
response = client.images.generations(
    model="cogview-4",
    prompt='一張海報，標題「科技改變未來」，藍色漸層背景',
    size="1024x1024"
)
print(response.data[0].url)
```

### 通義萬相（阿里雲 DashScope）

```python
from dashscope import ImageSynthesis

rsp = ImageSynthesis.call(
    api_key="YOUR_KEY",
    model="wanx-v1",
    input={"prompt": "中國古風建築，雪景，夕陽"},
    parameters={"size": "1024*1024", "n": 1}
)
print(rsp.output.results[0].url)
```

### Kolors（本地 Diffusers）

```python
from diffusers import KolorsPipeline
import torch

pipe = KolorsPipeline.from_pretrained(
    "Kwai-Kolors/Kolors-diffusion",
    torch_dtype=torch.float16,
    variant="fp16",
).to("cuda")

image = pipe(
    prompt="雪山日出，金色光芒灑落湖面，photorealistic, 8K",
    negative_prompt="blurry, low quality, watermark",
    num_inference_steps=50,
    guidance_scale=7.5,
).images[0]
image.save("output.png")
```

### CogView4（本地 Diffusers）

```python
from diffusers import CogView4Pipeline
import torch

pipe = CogView4Pipeline.from_pretrained(
    "THUDM/CogView4-6B",
    torch_dtype=torch.bfloat16,
).to("cuda")

image = pipe(
    prompt='書法展覽海報，中央草書「天道酬勤」，宣紙質感背景',
    with_text_rendering=True,
    guidance_scale=3.5,
    num_inference_steps=50,
).images[0]
image.save("poster.png")
```

---

## 與國際平台對照

| 中國平台 | 對標國際平台 | 中國平台優勢 | 國際平台優勢 |
|---------|------------|------------|------------|
| Seedream | DALL-E 3 / gpt-image | 中文渲染更準確 | 海外可及性、英文 prompt |
| Kolors | Stable Diffusion XL | ChatGLM 中文理解更好 | 更大社區生態 |
| CogView4 | FLUX.1-dev | 中文文字渲染 SOTA | 寫實品質略高 |
| Hunyuan | SD3 Medium | DiT 架構同級 | 社區活躍度更高 |
| 通義萬相 | Midjourney | 多模態整合更全 | 美學品質更高 |
| LiblibAI | Civitai | 中文 LoRA 更豐富 | 國際模型更多 |

---

## ⚠️ 重要注意事項

### 已停用服務
- **文心一格**（百度）：已於 2025 年下線，功能整合至 ERNIE Bot / 千帆平台
- **MiniMax/Hailuo AI**：以視頻生成為主，不建議作為圖像生成首選

### 中國大陸限制
- Seedream / 通義萬相 / CogView API 需中國大陸手機號或企業認證
- 部分平台 API 有地區訪問限制（限中國大陸 IP）
- 開源模型（Kolors / CogView4 / Hunyuan）可全球自由部署

### 內容政策
- 所有中國平台均遵守中國互聯網內容管理規定
- 不支援 NSFW / 政治敏感 / 涉及真實公眾人物的生成
- 商用需查看各平台商用授權條款

### 商用版權
| 平台 | 商用授權 |
|------|---------|
| Seedream API | 按 API 授權使用 |
| Kolors | Apache 2.0，完全自由商用 |
| CogView4 | Apache 2.0，完全自由商用 |
| Hunyuan | 開源授權，可商用 |
| 通義萬相 | 按 API 授權使用 |

---

## 深度資料索引

| 平台 | 參考文件 |
|------|---------|
| Seedream（字節跳動/即夢 AI）| `references/platform-seedream.md` |
| Kolors（快手 Kwai）| `references/platform-kolors.md` |
| CogView（智譜 AI / 清華）| `references/platform-cogview.md` |
| 通義萬相（阿里巴巴）| `references/platform-tongyi.md` |
| Hunyuan DiT（騰訊）| `references/platform-hunyuan.md` |
| 其他平台總覽 | `references/platform-others.md` |
| 跨平台比較矩陣 | `references/comparison-matrix.md` |
| Prompt 撰寫指南 & 範例庫 | `references/prompt-guide.md` |
| 能力雷達圖評分 | `references/radar-scores.json` |
