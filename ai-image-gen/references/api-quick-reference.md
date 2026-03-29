# API Quick Reference（API 快速參考）

> 主流 AI 圖像生成平台的 API 端點、認證方式、定價與程式碼範例
>
> ⚠️ 定價與端點資訊截至 2025-07 查詢，請以各平台官方文件為準

---

## 1. OpenAI — GPT Image / DALL·E

### 端點
```
POST https://api.openai.com/v1/images/generations    # 文生圖
POST https://api.openai.com/v1/images/edits           # 圖片編輯
```

### 認證
```
Authorization: Bearer sk-xxxxx
```

### 定價（每張）
| 模型 | 品質 | 解析度 | 價格 |
|------|------|--------|------|
| gpt-image-1 | standard | 1024×1024 | $0.011 |
| gpt-image-1 | standard | 1536×1024 | $0.016 |
| gpt-image-1 | high | 1024×1024 | $0.040 |
| gpt-image-1 | high | 2048×2048 | $0.170 |
| dall-e-3 | standard | 1024×1024 | $0.040 |
| dall-e-3 | hd | 1024×1792 | $0.120 |

### Python 範例
```python
from openai import OpenAI
import base64

client = OpenAI()  # OPENAI_API_KEY env var

# 文生圖
response = client.images.generate(
    model="gpt-image-1",
    prompt="A serene mountain lake at sunrise, photorealistic",
    size="1536x1024",
    quality="high",
    n=1,
)

# 取得 base64 圖片
image_b64 = response.data[0].b64_json

# 儲存
with open("output.png", "wb") as f:
    f.write(base64.b64decode(image_b64))
```

### curl 範例
```bash
curl https://api.openai.com/v1/images/generations \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-image-1",
    "prompt": "A serene mountain lake at sunrise",
    "size": "1536x1024",
    "quality": "high",
    "n": 1
  }'
```

---

## 2. Google — Imagen / Gemini

### 端點（Vertex AI）
```
POST https://{REGION}-aiplatform.googleapis.com/v1/projects/{PROJECT}/locations/{REGION}/publishers/google/models/imagen-4.0:predict
```

### 端點（Gemini API）
```
POST https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash-exp:generateContent
```

### 認證
```
# Vertex AI: Google Cloud OAuth / Service Account
Authorization: Bearer $(gcloud auth print-access-token)

# Gemini API: API Key
?key=YOUR_API_KEY
```

### 定價（Vertex AI Imagen）
| 功能 | 價格 |
|------|------|
| 文生圖 (1024×1024) | ~$0.020/張 |
| 圖片編輯 | ~$0.020/張 |
| 放大 | ~$0.020/張 |

### Python 範例（Gemini API）
```python
import google.generativeai as genai
from PIL import Image
from io import BytesIO

genai.configure(api_key="YOUR_API_KEY")
model = genai.GenerativeModel("gemini-2.0-flash-exp")

response = model.generate_content(
    "Generate an image of a golden retriever in a flower field"
)

# 提取圖片
for part in response.parts:
    if part.inline_data:
        image = Image.open(BytesIO(part.inline_data.data))
        image.save("output.png")
```

---

## 3. Stability AI — Stable Diffusion / SDXL

### 端點
```
POST https://api.stability.ai/v2beta/stable-image/generate/sd3      # SD3
POST https://api.stability.ai/v2beta/stable-image/generate/ultra     # Ultra
POST https://api.stability.ai/v2beta/stable-image/upscale/fast       # 放大
```

### 認證
```
Authorization: Bearer sk-xxxxx
Accept: image/*    # 直接回傳二進位圖片
```

### 定價
| 端點 | 每張費用 |
|------|---------|
| SD3 Medium | ~$0.035 |
| SD3 Large | ~$0.065 |
| Stable Image Ultra | ~$0.080 |
| Upscale | ~$0.025 |

### Python 範例
```python
import requests

response = requests.post(
    "https://api.stability.ai/v2beta/stable-image/generate/sd3",
    headers={
        "Authorization": f"Bearer {STABILITY_API_KEY}",
        "Accept": "image/*",
    },
    files={"none": ""},
    data={
        "prompt": "A majestic dragon on a mountain peak at sunset, concept art",
        "negative_prompt": "blurry, low quality, deformed",
        "output_format": "png",
        "aspect_ratio": "16:9",
        "model": "sd3.5-large",
    },
)

if response.status_code == 200:
    with open("output.png", "wb") as f:
        f.write(response.content)
```

### curl 範例
```bash
curl -X POST "https://api.stability.ai/v2beta/stable-image/generate/sd3" \
  -H "Authorization: Bearer $STABILITY_API_KEY" \
  -H "Accept: image/*" \
  -F 'prompt=A majestic dragon on a mountain peak' \
  -F 'negative_prompt=blurry, low quality' \
  -F 'output_format=png' \
  -F 'aspect_ratio=16:9' \
  -o output.png
```

---

## 4. Black Forest Labs — FLUX

### 端點（BFL API）
```
POST https://api.bfl.ml/v1/flux-pro-1.1-ultra     # FLUX.1 [pro] Ultra
POST https://api.bfl.ml/v1/flux-pro-1.1            # FLUX.1 [pro]
POST https://api.bfl.ml/v1/flux-dev                 # FLUX.1 [dev]
```

### 端點（透過 fal.ai）
```
POST https://fal.run/fal-ai/flux-pro/v1.1-ultra
POST https://fal.run/fal-ai/flux-pro/v1.1
```

### 認證
```
# BFL
X-Key: YOUR_BFL_API_KEY

# fal.ai
Authorization: Key YOUR_FAL_KEY
```

### 定價
| 模型 | 每張費用 |
|------|---------|
| FLUX.2 [max] | ~$0.10 |
| FLUX.1 [pro] Ultra | ~$0.06 |
| FLUX.1 [pro] | ~$0.05 |
| FLUX.1 [dev] | ~$0.025 |
| FLUX.1 [schnell] | 免費（開源）|

### Python 範例（fal.ai）
```python
import fal_client

result = fal_client.subscribe(
    "fal-ai/flux-pro/v1.1-ultra",
    arguments={
        "prompt": "A cozy bookshop interior, afternoon light, watercolor style",
        "num_images": 1,
        "aspect_ratio": "16:9",
        "safety_tolerance": 2,
    },
)

image_url = result["images"][0]["url"]
print(f"Image: {image_url}")
```

---

## 5. Midjourney

### API 狀態
⚠️ Midjourney **尚未提供官方公開 API**（截至 2025-07）。

目前使用方式：
- **Discord Bot 指令**：`/imagine prompt:...`
- **Midjourney Web UI**：https://www.midjourney.com
- **非官方 API**：存在第三方解決方案，但違反 ToS，不推薦

### Discord 指令語法
```
/imagine prompt: A cyberpunk samurai in neon rain --ar 2:3 --v 7 --s 200
/describe [上傳圖片]           # 圖片反推 prompt
/blend [圖 1] [圖 2]          # 圖片融合
/settings                      # 調整預設設定
```

### 常用參數
```
--ar 16:9       比例
--v 7           版本（7.0 或 7.1）
--s 200         風格化程度 (0-1000)
--c 15          變異/混亂度 (0-100)
--q 2           品質 (0.25, 0.5, 1, 2)
--no text       排除元素
--cref [url]    角色參考
--sref [url]    風格參考
--niji 6        動漫模式
--tile           無縫貼圖
--weird 100     怪異度 (0-3000)
```

---

## 6. Ideogram

### 端點
```
POST https://api.ideogram.ai/generate       # 文生圖
POST https://api.ideogram.ai/edit           # 圖片編輯
POST https://api.ideogram.ai/remix          # 風格混合
POST https://api.ideogram.ai/upscale        # 放大
POST https://api.ideogram.ai/describe       # 圖片描述
```

### 認證
```
Api-Key: YOUR_IDEOGRAM_API_KEY
```

### 定價
| 方案 | 月費 | Credits |
|------|------|---------|
| Free | $0 | 5-10 張/天 |
| Basic | $8/月 | ~400 文生圖 |
| Plus | $20/月 | ~1000 文生圖 |
| Pro | $60/月 | ~3000 文生圖 |

### Python 範例
```python
import requests

response = requests.post(
    "https://api.ideogram.ai/generate",
    headers={
        "Api-Key": IDEOGRAM_API_KEY,
        "Content-Type": "application/json",
    },
    json={
        "image_request": {
            "prompt": 'A cafe sign reading "OPEN 7 DAYS" in elegant script',
            "model": "V_2_TURBO",
            "aspect_ratio": "ASPECT_1_1",
            "magic_prompt_option": "AUTO",
        }
    },
)

data = response.json()
image_url = data["data"][0]["url"]
```

---

## 7. Recraft

### 端點
```
POST https://external.api.recraft.ai/v1/images/generations    # 文生圖
POST https://external.api.recraft.ai/v1/images/vectorize      # 點陣轉向量
```

### 認證
```
Authorization: Bearer YOUR_RECRAFT_API_KEY
```

### 特色功能
- **SVG 向量輸出**：唯一支援真正向量格式的平台
- **精確色彩控制**：指定 Hex 色碼

### Python 範例
```python
import requests

response = requests.post(
    "https://external.api.recraft.ai/v1/images/generations",
    headers={
        "Authorization": f"Bearer {RECRAFT_API_KEY}",
        "Content-Type": "application/json",
    },
    json={
        "prompt": "Minimalist bakery logo with wheat icon",
        "style": "vector_illustration",
        "model": "recraftv3",
        "size": "1024x1024",
        "response_format": "url",
        "style_id": None,
        "controls": {
            "colors": [
                {"rgb": [212, 162, 76]},  # Gold
                {"rgb": [62, 39, 35]},    # Dark brown
            ]
        },
    },
)

data = response.json()
image_url = data["data"][0]["url"]
```

---

## 8. Adobe Firefly

### 端點
```
POST https://firefly-api.adobe.io/v3/images/generate        # 文生圖
POST https://firefly-api.adobe.io/v3/images/expand           # 延伸 (Outpainting)
POST https://firefly-api.adobe.io/v3/images/fill             # 填充 (Inpainting)
```

### 認證
```
Authorization: Bearer {access_token}
x-api-key: {client_id}
# 使用 OAuth 2.0 Client Credentials 流程取得 token
```

### 定價
| 方案 | 月費 | Credits |
|------|------|---------|
| Free | $0 | 25 Credits/月 |
| Premium | $4.99/月 | 100 Credits/月 |
| 企業 | 洽詢 | 大量 Credits |

### curl 範例
```bash
# 取得 access token
curl -X POST "https://ims-na1.adobelogin.com/ims/token/v3" \
  -d "grant_type=client_credentials&client_id=$CLIENT_ID&client_secret=$CLIENT_SECRET&scope=openid,AdobeID,firefly_api"

# 生成圖片
curl -X POST "https://firefly-api.adobe.io/v3/images/generate" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "x-api-key: $CLIENT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "A modern office interior with natural light",
    "n": 1,
    "size": {"width": 1024, "height": 1024},
    "contentClass": "photo"
  }'
```

---

## 9. Leonardo AI

### 端點
```
POST https://cloud.leonardo.ai/api/rest/v1/generations    # 文生圖
GET  https://cloud.leonardo.ai/api/rest/v1/generations/{id}  # 查詢結果
```

### 認證
```
Authorization: Bearer YOUR_LEONARDO_API_KEY
```

### Python 範例
```python
import requests
import time

# 送出生成請求
response = requests.post(
    "https://cloud.leonardo.ai/api/rest/v1/generations",
    headers={
        "Authorization": f"Bearer {LEONARDO_API_KEY}",
        "Content-Type": "application/json",
    },
    json={
        "prompt": "A fantasy castle on floating islands, concept art",
        "negative_prompt": "blurry, low quality",
        "modelId": "6b645e3a-d64f-4341-a6d8-7a3690fbf042",  # Lucid Origin
        "width": 1024,
        "height": 768,
        "num_images": 1,
    },
)

generation_id = response.json()["sdGenerationJob"]["generationId"]

# 輪詢取得結果
time.sleep(15)
result = requests.get(
    f"https://cloud.leonardo.ai/api/rest/v1/generations/{generation_id}",
    headers={"Authorization": f"Bearer {LEONARDO_API_KEY}"},
)

images = result.json()["generations_by_pk"]["generated_images"]
for img in images:
    print(img["url"])
```

---

## 10. Luma AI — Photon

### 端點
```
POST https://api.lumalabs.ai/dream-machine/v1/generations/image
```

### 認證
```
Authorization: Bearer YOUR_LUMA_API_KEY
```

### Python 範例
```python
import requests

response = requests.post(
    "https://api.lumalabs.ai/dream-machine/v1/generations/image",
    headers={
        "Authorization": f"Bearer {LUMA_API_KEY}",
        "Content-Type": "application/json",
    },
    json={
        "prompt": "A bioluminescent forest at midnight, magical atmosphere",
        "aspect_ratio": "16:9",
        "model": "photon-1",
    },
)

result = response.json()
# Luma API 是非同步的，需要輪詢 generation 狀態取得結果
```

---

## SDK 與套件安裝速查

```bash
# OpenAI
pip install openai

# Google Gemini
pip install google-generativeai

# Stability AI
pip install stability-sdk    # 或直接使用 requests

# fal.ai (FLUX)
pip install fal-client

# Leonardo AI
pip install leonardo-api-sdk  # 非官方

# Anthropic (Claude / 不生圖但可搭配使用)
pip install anthropic
```

---

## Rate Limits 速查

| 平台 | Free Tier | Paid Tier |
|------|----------|-----------|
| OpenAI | 5 req/min | 50-500 req/min (依 tier) |
| Gemini | 15 req/min | 1000 req/min |
| Stability AI | 10 req/min | 150 req/min |
| FLUX (BFL) | 1 req/min | 10-100 req/min |
| FLUX (fal.ai) | 3 req/min | 30-300 req/min |
| Ideogram | 5 req/min | 50 req/min |
| Recraft | 5 req/min | 60 req/min |
| Firefly | 5 req/min | 30 req/min |
| Leonardo AI | 5 req/min | 60 req/min |
| Luma | 5 req/min | 30 req/min |
