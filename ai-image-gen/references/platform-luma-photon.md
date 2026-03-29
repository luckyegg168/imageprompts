# Luma AI Photon — 平台深度資料

> 資料更新截至：2026-03-26

```yaml
platform:
  name: "Luma Photon"
  provider: "Luma AI"
  latest_models:
    - name: "photon-1"
      description: "預設模型，最高品質"
    - name: "photon-flash-1"
      description: "快速/低價版本"
  release_date: "2024-2025（持續更新）"
  status: active
  architecture: "novel（非標準 diffusion，號稱 10x 更高效率）"

capabilities:
  text_to_image: true
  image_to_image: true          # modify_image with weight control
  inpainting: false
  outpainting: false
  upscaling: false
  text_rendering: "fair"        # 基礎文字渲染
  style_reference: true         # style_reference with weight 控制
  character_reference: true     # character_reference，最多 4 張/身份
  image_reference: true         # 最多 4 張參考圖 with weight
  negative_prompt: false        # 未提及支援
  controlnet_equiv: false
  batch_generation: false
  modify_image_weight: true     # 圖像修改強度控制
  callback_webhooks: true       # 支援 webhook 回調
  max_resolution: "1080p"       # 預設 1080p
  aspect_ratios:
    - "1:1"
    - "3:4"
    - "4:3"
    - "9:16"
    - "16:9"
    - "9:21"
    - "21:9"
  output_formats: ["png", "jpg"]

api:
  available: true
  endpoint: "https://api.lumalabs.ai/dream-machine/v1/generations/image"
  sdk_languages: ["python", "javascript", "REST/curl"]
  auth_method: "Bearer Token（lumalabs.ai/dream-machine/api/keys）"
  rate_limits: "未公開"
  open_source: false
  local_deployment: false
  comfyui_integration: true     # ComfyUI 整合可用

pricing:
  free_tier: "Luma 平台免費方案可用"
  subscription_plans:
    - name: "Plus"
      price_monthly: "$30"
    - name: "Pro"
      price_monthly: "$90"
    - name: "Ultra"
      price_monthly: "$300"
  api_per_image:
    photon_1: "$0.016/張（1080p）"
    photon_flash_1: "$0.004/張（1080p）"
  note: "平台也提供其他模型的 credits 定價（Nano Banana 23 credits, GPT Image 4-60 credits）"
  commercial_license: "付費方案可商用"
  pricing_date: "2026-03-26"

strengths:
  - "極低 API 定價（Flash 僅 $0.004/張）"
  - "角色一致性功能（character_reference）"
  - "風格參考帶權重控制的靈活編輯"
  - "Webhook 回調支援非同步工作流"
  - "ComfyUI 整合"

weaknesses:
  - "最高僅 1080p 解析度"
  - "無 inpainting/outpainting"
  - "無 negative prompt 支援"
  - "文字渲染能力一般"

best_for:
  - "大量低成本圖像生成（Flash 模型）"
  - "角色和風格一致性的內容生產流水線"
  - "需要 webhook 回調的自動化工作流"
  - "ComfyUI 使用者"
```
