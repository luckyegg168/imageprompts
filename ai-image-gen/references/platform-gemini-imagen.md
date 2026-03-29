# Google Gemini / Imagen — 平台深度資料

> 資料更新截至：2026-03-26

```yaml
platform:
  name: "Nano Banana / Gemini Image"
  provider: "Google (DeepMind)"
  latest_models:
    - name: "Gemini 3.1 Flash Image Preview (Nano Banana 2)"
      id: "gemini-3.1-flash-image-preview"
      status: preview
    - name: "Gemini 3 Pro Image Preview (Nano Banana Pro)"
      id: "gemini-3-pro-image-preview"
      status: preview
    - name: "Gemini 2.5 Flash Image (Nano Banana)"
      id: "gemini-2.5-flash-image"
      status: stable
    - name: "Imagen 4"
      id: "imagen-4.0-generate-001"
      variants: ["imagen-4.0-ultra-generate-001", "imagen-4.0-fast-generate-001"]
      status: preview
  release_date: "2025-2026（持續更新）"
  architecture: "autoregressive（Gemini 原生多模態）+ diffusion（Imagen 4 獨立模型）"

capabilities:
  text_to_image: true
  image_to_image: true          # 多輪對話式編輯、風格遷移
  inpainting: false             # Gemini Image 系列無獨立 inpainting endpoint，但可透過對話指示編輯
  outpainting: false
  upscaling: false              # 無獨立 upscale 功能，但支援輸出至 4K
  text_rendering: "excellent"   # 高保真度文字渲染，進階排版能力
  style_reference: true         # 最多 14 張參考圖（3.x 系列）
  character_reference: true     # 最多 4-5 個角色一致性
  object_fidelity: true         # 最多 6-10 物件保真度
  negative_prompt: false        # Gemini 原生不支援 negative prompt
  controlnet_equiv: false       # 無 ControlNet 等價功能
  batch_generation: true        # Batch API（降低 50% 成本）
  multi_turn_editing: true      # 多輪對話式圖像編輯
  thinking_mode: true           # 支援思考模式
  google_search_grounding: true # 支援 Google 搜尋建立基準
  image_search_grounding: true  # 3.1 Flash 支援圖片搜尋基準
  max_resolution: "4K (4096x4096)"
  aspect_ratios:
    - "1:1"
    - "1:4"
    - "1:8"
    - "2:3"
    - "3:2"
    - "3:4"
    - "4:1"
    - "4:3"
    - "4:5"
    - "5:4"
    - "8:1"
    - "9:16"
    - "16:9"
    - "21:9"
  output_formats: ["png", "jpg", "webp"]
  watermark: "SynthID（所有輸出）"
  languages: "英文 + 14 種其他語言"
  max_input_images: "3（2.5 Flash）/ 14（3.x 系列）"

api:
  available: true
  endpoint: "https://generativelanguage.googleapis.com/ （Gemini API）"
  sdk_languages: ["python", "javascript", "go", "java", "REST/curl"]
  auth_method: "API Key（Google AI Studio）"
  rate_limits: "依模型與方案不同"
  open_source: false
  local_deployment: false
  openai_compatible: false
  batch_api: true              # 降低 50% 成本

pricing:
  free_tier: "免費方案：有限 RPD，可在 Google AI Studio 使用"
  paid_plans:
    - name: "付費（Pay-as-you-go）"
      description: "更高頻率限制、脈絡快取、批次 API"
  api_per_image:
    gemini_2_5_flash_image:
      price: "$0.039/張（1K 圖片）"
      token_rate: "$30/1M tokens（圖片輸出）"
      details: "1024x1024 消耗 1290 tokens"
    gemini_3_1_flash_image:
      price: "$0.045/張（0.5K）、$0.067/張（1K）、$0.101/張（2K）、$0.151/張（4K）"
      token_rate: "$60/1M tokens（圖片輸出）"
    gemini_3_pro_image:
      price: "$0.134/張（1K-2K）、$0.24/張（4K）"
      token_rate: "$120/1M tokens（圖片輸出）"
    imagen_4_fast: "$0.02/張"
    imagen_4_standard: "$0.04/張"
    imagen_4_ultra: "$0.06/張"
  batch_discount: "批次 API 降低 50% 成本"
  commercial_license: "付費方案可商用；免費方案內容可能用於改善產品"
  pricing_date: "2026-03-26"

strengths:
  - "多模態原生架構，支援文字+圖像混合對話式編輯"
  - "極廣泛的比例支援（14 種以上）和最高 4K 解析度"
  - "最多 14 張參考圖輸入，角色和物件一致性強"
  - "Google 搜尋基準功能整合即時網路資訊"
  - "SDK 語言支援全面（Python/JS/Go/Java）"

weaknesses:
  - "不支援 negative prompt"
  - "無獨立的 inpainting/outpainting endpoint"
  - "圖像生成模型均為預覽版，可能隨時變更"

best_for:
  - "對話式圖像編輯工作流"
  - "需要即時網路資訊融入圖像的場景"
  - "大量多角色一致性的生產任務"
  - "Google 生態系整合（Vertex AI、GCP）"
```
