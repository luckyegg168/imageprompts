# Ideogram — 平台深度資料

> 資料更新截至：2026-03-26

```yaml
platform:
  name: "Ideogram"
  provider: "Ideogram Inc."
  latest_model: "Ideogram 3.0"
  previous_models: ["Ideogram 2a", "Ideogram 2.0", "Ideogram 1.0"]
  release_date: "2024-2025（3.0 最新）"
  status: active
  architecture: "未公開（推測為 diffusion-based）"

capabilities:
  text_to_image: true
  image_to_image: true            # Remix 功能
  inpainting: true                # Magic Fill（2.0 和 3.0 支援）
  outpainting: true               # Canvas → Extend
  upscaling: true                 # 2K 放大
  text_rendering: "excellent"     # Ideogram 的核心優勢 — 業界最佳文字渲染
  style_reference: true           # Style codes 風格碼
  character_reference: true       # 角色一致性，僅需單張參考圖
  negative_prompt: true           # 支援
  controlnet_equiv: false
  batch_generation: true          # CSV 驅動批次生成，最多 500 prompts（Pro/Team）
  magic_prompt: true              # 自動擴展簡短 prompt 為豐富描述
  seed_control: true              # 種子控制
  tile_pattern: true              # 可平鋪圖案/紋理生成
  background_removal: true        # 背景移除
  background_replacement: true    # 背景替換
  color_palette: true             # 色彩面板控制
  canvas_infinite: true           # 無限畫布編輯
  rendering_modes:
    - name: "Turbo"
      credits_model_3: "2 credits / 4 imgs"
    - name: "Default"
      credits_model_3: "4 credits / 4 imgs"
    - name: "Quality"
      credits_model_3: "6 credits / 4 imgs"
  max_resolution: "2K（透過 upscale）"
  aspect_ratios: "1:3 到 3:1 之間多種預設"
  output_formats: ["png", "jpg"]

api:
  available: true
  endpoint: "https://developer.ideogram.ai/"
  sdk_languages: ["REST/curl"]    # 官方 API Reference
  auth_method: "API Key"
  rate_limits: "未公開"
  open_source: false
  local_deployment: false
  documentation_status: "API docs 在 developer.ideogram.ai（部分 404 問題）"

pricing:
  free_tier: "免費方案：$0，有限公開生成，社群瀏覽"
  subscription_plans:
    - name: "Free"
      price_monthly: "$0"
      credits: "有限"
      features: "公開生成、社群瀏覽"
    - name: "Plus"
      price_monthly: "$15"
      credits: "1000 priority credits"
      features: "私密生成、商用權"
    - name: "Pro"
      price_monthly: "$42"
      credits: "3500 priority credits"
      features: "私密、商用、批次生成"
    - name: "Team"
      price_monthly: "$20/user"
      features: "團隊協作"
    - name: "Enterprise"
      price_monthly: "自訂"
      features: "企業級功能"
  api_per_image: "依 API 方案（詳見 developer.ideogram.ai）"
  commercial_license: "Plus 以上方案包含商用權"
  pricing_date: "2026-03-26"

strengths:
  - "業界最佳的文字/排版渲染能力 — 核心差異化優勢"
  - "Magic Fill（inpainting）品質出色"
  - "Magic Prompt 自動增強簡短 prompt"
  - "CSV 批次生成高達 500 prompts"
  - "風格碼系統便於風格一致性"
  - "可平鋪紋理生成"

weaknesses:
  - "API 文件品質不佳（部分頁面 404）"
  - "免費方案僅公開生成"
  - "SDK 支援有限（無官方 Python/JS SDK）"

best_for:
  - "需要精確文字渲染的 logo/海報/品牌設計"
  - "POD (Print on Demand) 產品設計"
  - "大量 CSV 批次生成工作流"
  - "需要 inpainting/outpainting 的編輯場景"
  - "可平鋪圖案設計（壁紙、布料等）"
```
