# Adobe Firefly — 平台深度資料

> 資料更新截至：2026-03-29（來源：Adobe 官網、Firefly Services API 文件）

```yaml
platform:
  name: "Adobe Firefly"
  provider: "Adobe Inc."
  latest_models:
    - name: "Firefly Image Model 5 (Image5)"
      status: active
      description: "最新旗艦，4MP 原生解析度，大幅提升寫實、光影和構圖能力"
    - name: "Firefly Image Model 3"
      status: active (legacy)
  additional_models_in_app:
    - "Google Gemini 3.0 (Nano Banana Pro)"
    - "OpenAI GPT Image"
    - "Black Forest Labs FLUX"
    - "Ideogram"
    - "Runway（影片）"
    - "Luma AI（影片）"
    - "Pika（影片）"
    - "ElevenLabs（音頻）"
  release_date: "Image5: 2025 下半年; Firefly 平台持續更新至 2026"
  architecture: "diffusion（Adobe 自研，訓練資料為 Adobe Stock 授權內容 + 公有域資料）"

capabilities:
  text_to_image: true
  image_to_image: true          # Generative Fill、風格遷移
  inpainting: true              # Generative Fill / 圖像編輯器
  outpainting: true             # Generative Expand 延伸畫布
  upscaling: true               # Upscale API（beta），支援 2×/4×/6×
  text_rendering: "good"        # Image5 明顯改善，但非頂尖
  style_reference: true         # 風格參考 + Custom Models（自訓練風格模型）
  character_reference: true     # Custom Models 可訓練角色/主題模型
  negative_prompt: false        # Firefly App 無傳統 negative prompt
  controlnet_equiv: false       # 無 ControlNet，但有 Structure Reference 功能
  batch_generation: true        # 一次生成多張（App 中 4 張）
  custom_models: true           # 上傳圖片訓練品牌一致性模型（public beta）
  instruct_edit: true           # Image5 支援自然語言指示編輯
  object_composite: true        # 產品照合成到場景中（API）
  generative_harmonization: true # 合成後自動調整光影一致性
  generate_video: true          # 文字轉影片
  generate_audio: true          # 音效/配音/音樂生成
  max_resolution: "4 MP 原生 (Image5)"
  aspect_ratios:
    - "1:1"
    - "16:9"
    - "9:16"
    - "4:3"
    - "3:4"
    - "Widescreen"
    - "自訂（App 中可拖曳）"
  output_formats:
    - "png"
    - "jpg"
    - "webp"

api:
  available: true
  service_name: "Firefly Services API"
  endpoints:
    - "Generate Image API（Text to Image）"
    - "Generate Similar Images"
    - "Generative Fill"
    - "Generative Expand"
    - "Object Composite API（Adaptive + Precise Composite）"
    - "Upscale API（beta，2×/4×/6×）"
    - "Custom Models Generate Image"
    - "Instruct Edit（Image5）"
  documentation: "https://developer.adobe.com/firefly-services/docs/firefly-api/"
  sdk_languages:
    - "REST / curl"
    - "Node.js SDK"
    - "Python SDK"
  auth_method: "Adobe Developer Console — OAuth Server-to-Server"
  rate_limits: "依企業合約"
  open_source: false
  local_deployment: false

pricing:
  app_plans:
    - name: "Firefly Free"
      price_monthly: "$0"
      credits: "限量 generative credits"
      features: "基本圖像功能 + mood boards"
    - name: "Firefly Standard"
      price_monthly: "$9.99"
      credits: "2,000/月"
      features: "無限標準圖像功能、Premium 功能（含第三方模型/影片）使用 credits"
    - name: "Firefly Pro"
      price_monthly: "$19.99"
      credits: "4,000/月"
      features: "含 Photoshop Web + Adobe Express Premium"
    - name: "Firefly Premium"
      price_monthly: "$199.99"
      credits: "50,000/月"
      features: "Firefly Video Model 無限使用"
  api_pricing: "企業定價，按 generative credits 消耗"
  free_tier: "免費版有限量 credits"
  commercial_license: "✅ 商用安全 — 訓練資料全為 Adobe Stock 授權內容和公有域"

strengths:
  - "訓練資料來源明確（Adobe Stock），商用版權安全性業界最高"
  - "深度整合 Adobe 生態系（Photoshop、Express、Creative Cloud）"
  - "多模型生態系統 — 一個平台可使用 Adobe + Google + OpenAI + FLUX 等模型"
  - "Custom Models 自訓練品牌一致性模型"
  - "企業級 API 完整（生成 + 合成 + 放大 + 編輯）"
  - "Content Credentials（AI 透明標記）內建"

weaknesses:
  - "圖像品質/美學風格略遜於 Midjourney"
  - "Premium 方案定價偏高（$199.99/月）"
  - "不支援傳統 negative prompt"

best_for:
  - "企業/品牌需商用版權保障的場景"
  - "Adobe 工作流整合（Photoshop + Express + Creative Cloud 用戶）"
  - "產品攝影合成和品牌素材批量生成"
  - "需要 AI 透明標記（Content Credentials）的合規場景"
  - "多模型比較和選擇的一站式平台"
```

---

## Prompt 撰寫技巧

### 核心原則
- **描述性語句 + 風格關鍵字**：Firefly 結合自然語言描述和關鍵字效果良好
- **風格面板**：App 中可使用視覺化風格預設（如「Photo」「Art」「Graphic」「3D」）
- **Structure Reference**：上傳結構參考圖控制構圖佈局

### Firefly App 中的控制選項
- **Style**：預設風格面板（攝影、藝術、圖像、3D）
- **Effects**：視覺效果（如 Bokeh, Dramatic Lighting, Neon Glow）
- **Color and Tone**：色調控制
- **Composition**：構圖引導
- **Reference Image**：風格/結構參考圖

### Negative Prompt 替代方案
Firefly 不支援傳統 negative prompt：
- 使用 App 中的 **"Avoid"** 描述欄位（某些地區/版本可能提供在進階設定中）
- 在 prompt 中使用排除性語言：「without any text or watermarks」
- 使用 Style 面板精確控制風格方向

### Custom Models 工作流
1. 上傳 10-20 張品牌素材
2. 選擇 Subject Model（角色/產品保真）或 Style Model（風格一致性）
3. 訓練完成後獲得 asset ID
4. 生成時指定 Custom Model asset ID

### Prompt 範例

**產品攝影**
```
A premium skincare bottle on a marble surface with soft pink gradient lighting,
minimal shadows, clean editorial photography style, luxury brand aesthetic
```

**品牌素材（使用 Custom Model）**
```
[Custom Model ID: brand_style_001]
A cheerful young woman using our product in a bright kitchen,
natural daylight, candid lifestyle photography, warm color palette
```

**場景合成（Object Composite API）**
```
Input: product photo (transparent PNG)
Prompt: "Place this water bottle on a rocky mountain trail with panoramic
sunset view, adventure and outdoor lifestyle setting"
Harmonization: 80%
```

### API Code Snippet

```bash
# Generate Image (curl)
curl -X POST https://firefly-api.adobe.io/v3/images/generate \
  -H "Authorization: Bearer $ADOBE_TOKEN" \
  -H "x-api-key: $ADOBE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "A serene mountain lake at sunrise with misty atmosphere",
    "contentClass": "photo",
    "n": 4,
    "size": { "width": 2048, "height": 2048 },
    "styles": { "presets": ["photo"] }
  }'
```
