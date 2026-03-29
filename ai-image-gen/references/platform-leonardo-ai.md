# Leonardo AI — 平台深度資料

> 資料更新截至：2026-03-29（來源：Leonardo.ai 官網、API 文件）

```yaml
platform:
  name: "Leonardo AI"
  provider: "Leonardo Interactive Pty Ltd（Canva 旗下）"
  latest_models:
    first_party:
      - name: "Lucid Origin"
        status: active
        description: "最新旗艦，最強通用能力"
      - name: "Lucid Realism"
        status: active
        description: "寫實攝影專長"
      - name: "Phoenix 1.0"
        status: active
        description: "通用模型，Relaxed 模式支援"
      - name: "Phoenix 0.9"
        status: active (legacy)
    third_party:
      - "FLUX Dev / FLUX Schnell / FLUX.1 Kontext / FLUX.2 Pro"
      - "GPT Image-1.5 (OpenAI)"
      - "Ideogram 3.0"
      - "Nano Banana / Nano Banana Pro / Nano Banana 2 (Google)"
      - "Seedream 4.0 / Seedream 4.5 (ByteDance)"
    video_models:
      - "Kling 2.1 Pro / 2.5 Turbo / 2.6 / 3.0 / O1 / O3"
      - "Veo 3.0 / 3.1"
      - "Seedance 1.0 Lite / Pro"
      - "LTX 2.0, Motion 1.0 / 2.0"
  release_date: "Lucid Origin: 2025 Q4; 平台持續更新"
  architecture: "多模型市場 — first-party diffusion 模型 + 第三方模型整合"

capabilities:
  text_to_image: true
  image_to_image: true          # Image Guidance、img2img
  inpainting: true              # Canvas Inpainting（Web Editor）
  outpainting: false
  upscaling: true               # Universal Upscaler（業界頂尖品質）
  text_rendering: "good"        # 取決於使用的模型，Ideogram 3.0 為 excellent
  style_reference: true         # Image Prompts、Style Presets
  character_reference: false    # 無內建 character reference（可透過 Custom Models）
  negative_prompt: true         # 部分模型支援（Phoenix 等 first-party 模型）
  controlnet_equiv: true        # Image Guidance 支援 Edge, Depth, Pose 等
  batch_generation: true        # 一次最多 4 張
  custom_model_training: true   # 用戶可上傳圖片訓練自訂模型（Element Training）
  realtime_canvas: true         # 即時 Canvas 繪圖
  transparency: true            # 透明背景 PNG 輸出 + Background Remover
  alchemy: true                 # Alchemy 模式（進階品質加強）
  video_generation: true        # 多個影片模型
  blueprint_generation: true    # Blueprints（工作流模板）
  mcp_server: true              # 支援 MCP Server 整合
  max_resolution: "取決於模型；up to 1920×1080 原生，Upscaler 可放大更高"
  aspect_ratios:
    - "1:1"
    - "16:9"
    - "9:16"
    - "4:3"
    - "3:4"
    - "3:2"
    - "2:3"
    - "自訂寬高"
  output_formats:
    - "png"
    - "jpg"
    - "webp"

api:
  available: true
  base_url: "https://cloud.leonardo.ai/api/rest/v1/"
  key_endpoints:
    - "POST /generations — 生成圖像"
    - "GET /generations/{id} — 取得生成結果"
    - "POST /variations/upscale — Universal Upscaler"
    - "POST /elements — 自訂模型訓練"
    - "Video generation endpoints"
  documentation: "https://docs.leonardo.ai/"
  sdk_languages:
    - "REST / curl"
    - "Python SDK（官方）"
    - "TypeScript/Node.js SDK（官方）"
  auth_method: "Bearer API Key"
  rate_limits: "依方案：2-6 concurrent generations；見 concurrency guide"
  webhook_support: true
  mcp_server: "✅ 官方 MCP Server 可整合至 AI agents"
  open_source: false
  local_deployment: false

pricing:
  note: "使用 Token 制（非 credit），Token 消耗因模型和設定而異"
  app_plans:
    - name: "Free"
      price_monthly: "$0"
      tokens: "150/天"
      rollover_bank: "150"
      access: "Public"
      quality: "Basic"
    - name: "Essential"
      price_monthly: "$12"
      tokens: "8,500/月"
      rollover_bank: "25,500"
      access: "Private"
      custom_models: 10
      concurrent_gen: 2
    - name: "Premium"
      price_monthly: "$30"
      tokens: "25,000/月"
      rollover_bank: "75,000"
      access: "Private"
      custom_models: 20
      concurrent_gen: 3
      relaxed_image: "Unlimited（first-party 模型）"
    - name: "Ultimate"
      price_monthly: "$60"
      tokens: "60,000/月"
      rollover_bank: "180,000"
      access: "Private"
      custom_models: 50
      concurrent_gen: 6
      relaxed_image: "Unlimited（first-party 模型）"
      relaxed_video: "Unlimited（Motion 1.0/2.0）"
  api_pricing: "API 獨立計費（PAYG），與 App 訂閱分開"
  token_topup: "付費用戶可購買 Token Top-up 加值包（不過期）"
  free_tier: "每日 150 tokens（免費版）"
  commercial_license: "付費用戶擁有完整所有權和商用權利；免費用戶有非獨佔、免版稅許可"

strengths:
  - "多模型市場：單一平台存取 80+ 模型（first-party + FLUX + GPT Image + Ideogram + Nano Banana 等）"
  - "Universal Upscaler 品質極高"
  - "完整 REST API + SDK + Webhook + MCP Server"
  - "Relaxed 模式（Premium 以上）可無限生成 first-party 模型"
  - "豐富的創作工具：Canvas Inpainting、Image Guidance（ControlNet 等效）、Alchemy、Blueprint"
  - "Custom Model Training（Element Training）讓用戶訓練自己的風格/主題模型"

weaknesses:
  - "Token 制定價較複雜，消耗因模型差異大"
  - "第三方模型（GPT Image、FLUX、Ideogram 等）不支援 Relaxed 模式，僅用 token"
  - "first-party 模型品質不及 Midjourney 或最新 FLUX/Nano Banana"

best_for:
  - "需要多模型比較的創作者（一站式平台試用各家模型）"
  - "API 整合需求（最完整的 REST API 和 SDK）"
  - "高頻生成（Premium/Ultimate Relaxed 模式無限量）"
  - "需要 Image Guidance / ControlNet 等效能力的用戶"
  - "遊戲、概念藝術、角色設計（豐富的 fine-tuned 模型）"
  - "企業工作流（SOC 2 認證、Canva 整合）"
```

---

## Prompt 撰寫技巧

### 核心原則
- **模型選擇至關重要**：Leonardo 平台的 80+ 模型各有特長，選對模型比寫好 prompt 更重要
- **Alchemy 模式**：啟用後增強品質（消耗更多 tokens）
- **Negative Prompt**：first-party 模型（Phoenix, Lucid 系列）支援原生 negative prompt

### 模型選擇指南
| 需求 | 推薦模型 |
|------|---------|
| 通用生成（最強） | Lucid Origin |
| 寫實攝影 | Lucid Realism |
| 精確文字渲染 | Ideogram 3.0（第三方） |
| 最強整體品質 | Nano Banana Pro（第三方） |
| 最快速度 | FLUX Schnell（第三方） |
| 成本節省 | Phoenix 1.0（Relaxed 模式免費） |

### Image Guidance（ControlNet 等效）
支援的引導模式：
- **Edge Detection** — 邊緣檢測
- **Depth Map** — 深度圖
- **Pose Detection** — 姿勢檢測
- **Image2Image** — 圖到圖引導
- 可調整 Guidance Strength（0-1）

### Negative Prompt 支援
```
有效的 negative prompt 範例（Phoenix / Lucid 模型）：
blurry, low quality, deformed, watermark, text, oversaturated,
bad anatomy, extra fingers, cropped
```
**注意**：第三方模型（GPT Image, FLUX, Nano Banana）不一定支援 negative prompt

### API 生成參數
```json
{
  "alchemy": true,
  "height": 1080,
  "width": 1920,
  "modelId": "7b592283-e8a7-4c5a-9ba6-d18c31f258b9",
  "contrast": 3.5,
  "num_images": 4,
  "styleUUID": "111dc692-d470-4eec-b791-3475abac4c46",
  "prompt": "A serene watercolor painting of a mountain lake at sunrise",
  "negative_prompt": "blurry, low quality, text",
  "ultra": false
}
```

### Prompt 範例

**寫實攝影（Lucid Realism）**
```
Prompt: A woman with flowing auburn hair in a vintage café, soft morning light
through lace curtains, shot on 35mm film, shallow depth of field, warm color
grading, editorial portrait photography

Negative: blurry, overexposed, plastic skin, bad anatomy, watermark
```

**概念藝術（Lucid Origin）**
```
Prompt: Ancient underwater temple ruins overtaken by bioluminescent coral,
rays of sunlight piercing through clear tropical water, schools of colorful
fish, volumetric lighting, concept art, highly detailed

Negative: blurry, low quality, flat lighting, muddy colors
```

**圖片引導生成（使用 Image Guidance）**
```
1. 上傳結構參考圖（Edge Detection）
2. Prompt: A cyberpunk street market at night, neon signs in Japanese,
   rain-slicked asphalt, steam rising from food stalls, blade runner aesthetic
3. Guidance Strength: 0.65
```

### API Code Snippet

```bash
# 生成圖像
curl --request POST \
     --url https://cloud.leonardo.ai/api/rest/v1/generations \
     --header 'accept: application/json' \
     --header 'authorization: Bearer YOUR_API_KEY' \
     --header 'content-type: application/json' \
     --data '{
  "alchemy": true,
  "height": 1080,
  "width": 1920,
  "modelId": "7b592283-e8a7-4c5a-9ba6-d18c31f258b9",
  "num_images": 4,
  "prompt": "A serene watercolor painting of a mountain lake at sunrise",
  "negative_prompt": "blurry, low quality"
}'
```

```python
# Python SDK
from leonardo_ai import LeonardoAi

client = LeonardoAi(api_key="YOUR_API_KEY")

generation = client.generations.create(
    prompt="A serene watercolor painting of a mountain lake at sunrise",
    model_id="7b592283-e8a7-4c5a-9ba6-d18c31f258b9",  # Lucid Origin
    width=1920,
    height=1080,
    num_images=4,
    alchemy=True,
    negative_prompt="blurry, low quality",
)
```
