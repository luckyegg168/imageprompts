# Grok / Aurora (xAI) — 平台深度資料

> 資料更新截至：2026-03-26

```yaml
platform:
  name: "Grok Imagine / Aurora"
  provider: "xAI"
  latest_model: "grok-imagine-image"
  model_alias: "grok-imagine-image-2026-03-02"
  codename: "Aurora"
  release_date: "2024-12-09（Aurora 首發）；2026-01-28（API 公開）"
  status: active
  architecture: "未公開（推測為 diffusion-based）"

capabilities:
  text_to_image: true
  image_to_image: true          # 單圖/多圖編輯（最多 5 張輸入）
  inpainting: false             # 無獨立 inpainting endpoint
  outpainting: false
  upscaling: false
  text_rendering: "good"        # 基礎文字渲染能力
  style_reference: true         # 支援風格遷移
  character_reference: false    # 無明確角色一致性功能
  negative_prompt: false        # API 未提供 negative prompt 參數
  controlnet_equiv: false
  batch_generation: true        # sample_batch with n parameter, max 10/request
  multi_turn_editing: true      # 多輪對話式編輯
  content_moderation: true      # respect_moderation flag
  max_resolution: "2K (2048x2048)"
  aspect_ratios:
    - "1:1"
    - "16:9"
    - "9:16"
    - "4:3"
    - "3:4"
    - "3:2"
    - "2:3"
    - "2:1"
    - "1:2"
    - "19.5:9"
    - "9:19.5"
    - "20:9"
    - "9:20"
    - "auto"
  output_formats: ["URL（暫時性）", "base64"]

api:
  available: true
  endpoint: "https://api.x.ai/v1/"
  sdk_languages: ["python (xai_sdk)", "javascript", "REST/curl"]
  third_party_sdk: "Vercel AI SDK 整合"
  auth_method: "API Key（console.x.ai）"
  rate_limits:
    requests_per_minute: 300
  open_source: false
  local_deployment: false
  openai_compatible: true       # 相容 OpenAI API 格式

pricing:
  free_tier: "無明確免費方案（需 API key）"
  api_per_image:
    input_image: "$0.002/張"
    output_1k: "$0.02/張（1024x1024）"
    output_2k: "$0.02/張（2048x2048）"
  pricing_model: "固定每張定價（非 token 計費）"
  commercial_license: "依 xAI 服務條款"
  pricing_date: "2026-03-26"

strengths:
  - "定價簡單透明，固定每張 $0.02"
  - "支援極多比例（含 19.5:9/20:9 等手機比例）"
  - "多圖輸入編輯（最多 5 張）"
  - "高速率限制（300 RPM）"
  - "OpenAI API 格式相容"

weaknesses:
  - "最高僅 2K 解析度"
  - "無 inpainting/outpainting/upscaling"
  - "輸出 URL 為暫時性，需即時下載"
  - "內容審查限制較嚴格"

best_for:
  - "快速大量圖像生成"
  - "手機螢幕比例的內容創作"
  - "已使用 xAI/Grok 生態系的開發者"
  - "需要 OpenAI 格式相容 API 的遷移場景"
```
