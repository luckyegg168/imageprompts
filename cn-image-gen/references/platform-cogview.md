# CogView（智譜 AI / Zhipu AI）

> 資料截至：2026-03-29

## 基本資訊

| 欄位 | 資料 |
|------|------|
| **平台名稱** | CogView |
| **廠商** | Zhipu AI（智譜華章）|
| **最新模型** | CogView-4-6B（開源）；GLM-Image（平台閉源）|
| **發布日期** | CogView4：2025-03-04 |
| **架構** | Diffusion Transformer (DiT) + GLM-4-9B Text Encoder |
| **狀態** | Active |

## 核心能力

| 能力 | 支援狀況 |
|------|---------|
| Text-to-Image | ✅ |
| Text Rendering | ⭐⭐⭐⭐⭐ Excellent — 中文文字渲染開源 SOTA |
| ControlNet | ✅（訓練代碼可用）|
| Fine-tuning | ✅（CogKit、finetrainers）|
| Negative Prompt | ✅ |
| Max Resolution | 512–2048（H×W ≤ 2²¹，需為 32 的倍數）|
| Prompt Language | 🇨🇳 中文 + 🇬🇧 英文（1024 tokens）|

## 開源資訊

| 欄位 | 資料 |
|------|------|
| **開源** | ✅ Apache 2.0 |
| **GitHub** | github.com/THUDM/CogView4（1.1K stars）|
| **HuggingFace** | THUDM/CogView-4-6B |
| **ModelScope** | ✅ |
| **Diffusers** | ✅ CogView4Pipeline |
| **ComfyUI** | ✅（社區 Wrapper）|
| **精度** | BF16、FP32（不支援 FP16）|
| **GPU 記憶體** | 35GB+（BF16 batch=4）；量化後大幅降低 |

### 平台 API

| 欄位 | 資料 |
|------|------|
| **API 平台** | open.bigmodel.cn（智譜 AI 開放平台）|
| **平台模型** | GLM-Image（圖像生成）、GLM-4.6V（視覺推理）|
| **認證方式** | API Key |

## 評測成績

| Benchmark | CogView4-6B | 對比 |
|-----------|-------------|------|
| **DPG-Bench** | 87.29 | — |
| **GenEval** | 0.73 | > Flux.1-dev（0.66）、DALL-E 3（0.67）|
| **中文文字準確度** | 0.6969 | >> Kolors（0.6094）|
| **中文複雜文字** | 0.5532 | >> Kolors（0.1886）|

## 本地部署範例

### 基本生成（Diffusers）

```python
from diffusers import CogView4Pipeline
import torch

pipe = CogView4Pipeline.from_pretrained(
    "THUDM/CogView-4-6B",
    torch_dtype=torch.bfloat16
).to("cuda")

# 使用 GLM Prompt 優化（官方推薦）
prompt = "一幅中國書法作品，上面寫著「天道酬勤」四個楷書大字，" \
         "宣紙質感，毛筆墨跡，印章點綴"

image = pipe(
    prompt=prompt,
    guidance_scale=3.5,
    num_inference_steps=50,
).images[0]
image.save("calligraphy.png")
```

### 量化部署（降低記憶體需求）

```python
from diffusers import CogView4Pipeline, BitsAndBytesConfig
import torch

# INT4 量化
quant_config = BitsAndBytesConfig(load_in_4bit=True)
pipe = CogView4Pipeline.from_pretrained(
    "THUDM/CogView-4-6B",
    quantization_config=quant_config,
    torch_dtype=torch.bfloat16
).to("cuda")
```

### 智譜平台 API

```python
from zhipuai import ZhipuAI

client = ZhipuAI(api_key="YOUR_API_KEY")

response = client.images.generations(
    model="glm-image",
    prompt="設計一個科技公司的品牌 Logo，寫著「StarTech」，"
           "極簡風格，藍色漸層，星星元素"
)
print(response.data[0].url)
```

## 定價

| 方案 | 說明 |
|------|------|
| **開源模型** | 免費（Apache 2.0）|
| **智譜平台** | 免費體驗額度 + API 按量付費 |
| **GLM-Image API** | 查閱 open.bigmodel.cn |

## 優勢

1. **中文文字渲染開源 SOTA** — 準確度大幅領先 Kolors
2. **完全開源** — Apache 2.0，可自由商用
3. **GLM 生態整合** — 與 GLM-5 等語言模型無縫銜接
4. **官方 Prompt 優化** — 提供 GLM LLM prompt 改寫腳本
5. **量化友好** — BNB int4/TorchAO int8 可在消費級 GPU 運行

## 劣勢

1. 6B 參數，對比閉源巨型模型仍有品質差距
2. GPU 記憶體需求較高（原生 35GB+）
3. 第三方生態工具尚不如 SD/FLUX 豐富
4. 不支援 FP16（僅 BF16/FP32）

## Prompt 範例

### 範例 1：中文書法與文字
```
Prompt: 一幅精美的中國書法作品，上面用行書寫著「雲深不知處」，
宣紙質感，筆觸渾厚有力，右下角蓋有紅色印章
```

### 範例 2：文字 Logo 設計
```
Prompt: 一個現代簡約的茶飲品牌 Logo，中間寫著「茶語」兩個字，
旁邊有一片抽象的茶葉圖案，綠色和金色配色，白底
```

### 範例 3：海報設計
```
Prompt: 電影海報風格，標題寫著「黑暗森林」四個大字，
背景是浩瀚星空中的一片黑暗森林剪影，科幻氛圍，
底部寫著「2026年暑期檔」
```

### 範例 4：寫實攝影
```
Prompt: 一位老茶農在武夷山茶園採茶的特寫照片，
清晨的霧氣籠罩著層層梯田，自然光線，
紀實攝影風格，情感豐沛
```

### 範例 5：商業設計
```
Prompt: 中秋節月餅禮盒包裝設計，上面寫著「花好月圓」，
金色和深紅色配色，傳統祥雲紋飾，質感高端，
立體渲染效果
```

## 參考連結

- GitHub：https://github.com/THUDM/CogView4
- HuggingFace：https://huggingface.co/THUDM/CogView-4-6B
- 智譜 AI 開放平台：https://open.bigmodel.cn/
- 智譜清言（消費端）：https://chatglm.cn/
