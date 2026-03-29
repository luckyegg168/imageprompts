# Recraft V4 / V3 (Red Panda) — 平台深度資料

> 資料更新截至：2026-03-26

```yaml
platform:
  name: "Recraft V4 / V3 (Red Panda)"
  provider: "Recraft, Inc."
  latest_models:
    - name: "Recraft V4"
      resolution: "1MP（1024x1024）"
      speed: "~10 秒"
      description: "日常工作和快速迭代"
    - name: "Recraft V4 Pro"
      resolution: "4MP（2048x2048）"
      speed: "~28 秒"
      description: "印刷級素材和大尺寸用途"
    - name: "Recraft V4 Vector"
      description: "SVG 向量圖生成"
    - name: "Recraft V4 Pro Vector"
      description: "高品質 SVG 向量圖"
  previous_models:
    - "Recraft V3 (Red Panda) — 2024-10 發布，HuggingFace 排行榜五連冠"
    - "Recraft V3 Vector"
    - "Recraft V2 (Recraft 20B)"
    - "Recraft V2 Vector"
  release_date: "2026-02-17（V4 發布）"
  status: active
  architecture: "未公開（從頭重建的模型）"

capabilities:
  text_to_image: true
  image_to_image: true            # 風格參考編輯
  inpainting: true                # AI Eraser
  outpainting: false
  upscaling: true                 # Image Upscaler
  text_rendering: "excellent"     # V4 核心突破 — 設計品味+排版
  style_reference: true           # Drop-in 風格參考，無需訓練
  character_reference: false      # 未明確提及角色一致性功能
  negative_prompt: false          # 未提及
  controlnet_equiv: false
  batch_generation: false
  vector_generation: true         # 業界唯一：生成可編輯 SVG 向量檔
  mockup_generation: true         # 產品模型生成
  background_removal: true        # 背景移除
  custom_color_palette: true      # 自訂色彩面板
  design_taste: true              # V4 核心特色 — 構圖、色彩關係、細節層次的設計品味
  multi_model_access: true        # 付費方案可使用 Nano Banana, Seedream, GPT Image, Flux 等
  max_resolution: "4MP (V4 Pro) / 1MP (V4 Standard)"
  aspect_ratios: "多種預設"
  output_formats: ["png", "jpg", "svg"]

api:
  available: true
  endpoint: "https://external.api.recraft.ai/v1"
  documentation: "https://www.recraft.ai/docs/api-reference/getting-started"
  swagger: "https://external.api.recraft.ai/doc/"
  sdk_languages: ["python (OpenAI 相容)", "REST/curl"]
  auth_method: "Bearer Token（app.recraft.ai/profile/api）"
  rate_limits: "未公開"
  openai_compatible: true          # 可使用 OpenAI Python Library
  open_source: false
  local_deployment: false
  comfyui_integration: true        # ComfyUI-RecraftAI 外掛
  certifications: "SOC 2 Type 2"
  mobile_apps: ["iOS", "Android"]

pricing:
  free_tier: "免費方案：30 credits/天，3 代/風格/天，僅公開，不可商用"
  subscription_plans:
    - name: "Free"
      price_monthly: "$0"
      credits: "30 credits/day"
      features: "公開生成，不可商用"
    - name: "Basic"
      price_monthly: "$10"
      credits: "1000 credits"
      features: "商用權、私密、多模型存取（Nano Banana/Seedream/GPT Image/Flux）"
    - name: "Pro"
      price_monthly: "$16"
      credits: "2000 credits"
      features: "影片生成、優先處理"
    - name: "Teams"
      price_monthly: "$18/user"
      features: "團隊協作"
  api_per_image: "依 API 單位餘額（需購買 API units）"
  commercial_license: "Basic 以上方案包含商用權"
  pricing_date: "2026-03-26"

strengths:
  - "業界唯一可生成可編輯 SVG 向量檔的 AI 模型"
  - "V4 核心突破：設計品味（design taste）— 構圖、色彩、細節層次感"
  - "出色的排版/文字渲染能力"
  - "API 兼容 OpenAI Python Library"
  - "付費方案可存取多個外部模型（Nano Banana, GPT Image, Flux 等）"
  - "SOC 2 Type 2 認證，企業安全合規"
  - "iOS 和 Android 行動應用"

weaknesses:
  - "免費方案極度限制（30 credits/天，僅公開）"
  - "無明確角色一致性功能"
  - "API 需購買 API units，非直接按張計費"

best_for:
  - "平面設計師 — SVG 向量圖、logo、品牌素材"
  - "需要「設計品味」的高端行銷/廣告素材"
  - "印刷級大尺寸輸出（V4 Pro 4MP）"
  - "產品模型（mockup）生成"
  - "需要多平台模型存取的使用者（一個訂閱存取多個 AI 模型）"
```
