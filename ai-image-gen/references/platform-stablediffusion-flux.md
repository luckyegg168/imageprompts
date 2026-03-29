# Stable Diffusion / FLUX (Black Forest Labs) / Stability AI — 平台深度資料

> 資料更新截至：2026-03-26

```yaml
# ============================================================
# FLUX.2 (Black Forest Labs)
# ============================================================
flux:
  platform:
    name: "FLUX.2"
    provider: "Black Forest Labs (BFL)"
    latest_models:
      - name: "FLUX.2 [max]"
        endpoint: "/v1/flux-2-max"
        description: "最高品質，支援 grounding search"
      - name: "FLUX.2 [pro]"
        endpoint: "/v1/flux-2-pro"
        description: "生產級品質，速度與品質平衡"
      - name: "FLUX.2 [flex]"
        endpoint: "/v1/flux-2-flex"
        description: "精細控制，最佳文字渲染"
      - name: "FLUX.2 [klein] 9B"
        endpoint: "/v1/flux-2-klein-9b"
        description: "次秒推論，開放權重（FLUX NCL 授權）"
      - name: "FLUX.2 [klein] 4B"
        endpoint: "/v1/flux-2-klein-4b"
        description: "最快推論，開放權重（Apache 2.0）"
    legacy_models:
      - "FLUX.1 Kontext [max] ($0.08/image)"
      - "FLUX.1 Kontext [pro] ($0.04/image)"
      - "FLUX 1.1 [pro] Ultra ($0.06/image)"
      - "FLUX.1 [pro] ($0.05/image)"
      - "FLUX.1 [dev] ($0.025/image)"
      - "FLUX.1 Fill [pro] ($0.05/image, inpainting)"
    release_date: "2025-2026（持續迭代）"
    status: active
    architecture: "Flow-based model（非傳統 diffusion）"

  capabilities:
    text_to_image: true
    image_to_image: true           # 多參考圖編輯
    inpainting: true               # FLUX.1 Fill [pro]
    outpainting: true              # Generative Expand
    upscaling: false
    text_rendering: "excellent"    # FLUX.2 [flex] 特別擅長排版
    style_reference: true          # 風格遷移
    character_reference: true      # 最佳角色一致性
    negative_prompt: false         # FLUX 不使用 negative prompt
    controlnet_equiv: true         # Pose guidance 姿態引導
    batch_generation: false        # 無原生批次，但支援並行請求
    hex_color_matching: true       # 精確十六進位色碼匹配
    structured_prompting: true     # JSON 結構化 prompt 控制
    grounding_search: true         # [max] 模型支援即時網路搜尋
    multi_reference: true          # 最多 10 張參考圖
    max_resolution: "4MP（~2048x2048）"
    min_resolution: "64x64"
    aspect_ratios: "任意比例"
    text_input_tokens: 32000
    output_formats: ["png", "jpg", "webp"]
    generation_speed: "次秒（klein）到 <10 秒（pro/max）"

  api:
    available: true
    endpoint: "https://api.bfl.ai/"
    documentation: "https://docs.bfl.ai/"
    playground: "https://playground.bfl.ai/"
    dashboard: "https://dashboard.bfl.ai/"
    sdk_languages: ["python", "javascript", "REST/curl"]
    auth_method: "API Key（dashboard.bfl.ai）"
    rate_limits: "未公開固定數值"
    open_source: true              # [klein] 4B Apache 2.0；[klein] 9B FLUX NCL
    local_deployment: true         # [klein] 可本地部署（~13GB VRAM for 4B, ~24GB for 9B）
    preview_endpoints:
      - "flux-2-pro-preview（最新品質）"
      - "flux-2-klein-9b-preview（KV caching 改進）"
    fixed_endpoints:
      - "flux-2-pro（固定快照，可重現性）"
      - "flux-2-klein-9b（固定快照）"
    certifications: "ISO 27001"

  pricing:
    free_tier: "無免費方案（本地部署 [klein] 免費用於非商業用途）"
    api_per_image:
      flux2_max:
        first_mp: "$0.07"
        subsequent_mp: "$0.03"
        reference_mp: "$0.03"
        typical_1mp: "~$0.07"
      flux2_pro:
        first_mp: "$0.03"
        subsequent_mp: "$0.015"
        reference_mp: "$0.015"
        typical_1mp: "~$0.03"
      flux2_flex:
        per_mp: "$0.05"
        note: "輸入輸出統一計費"
      flux2_klein_9b:
        first_mp: "$0.015"
        subsequent_mp: "$0.002"
        reference_mp: "$0.002"
        typical_1mp: "~$0.015"
      flux2_klein_4b:
        first_mp: "$0.014"
        subsequent_mp: "$0.001"
        reference_mp: "$0.001"
        typical_1mp: "~$0.014"
    pricing_model: "按 Megapixel 計費（解析度進位至下一整數 MP）"
    enterprise: "專屬基礎設施、自訂微調、整合支援"
    commercial_license: "API 使用可商用；本地部署需 Apache 2.0 (4B) 或商用授權"
    pricing_date: "2026-03-26"

  strengths:
    - "業界領先的多參考圖編輯（最多 10 張）和角色一致性"
    - "4MP 高解析度輸出，任意比例"
    - "開放權重（[klein] 4B Apache 2.0）可本地部署"
    - "精準的色碼匹配和文字渲染"
    - "即時網路搜尋整合（[max]）"

  weaknesses:
    - "複雜的多層定價模型（按 MP 計費）"
    - "不支援 negative prompt"
    - "本地部署需較高 VRAM（13-24GB）"

  best_for:
    - "專業級多角色一致性的品牌行銷"
    - "需要可自部署開源模型的開發者"
    - "產品攝影和電商視覺"
    - "需要精確文字渲染的設計工作"
    - "即時資訊視覺化（[max] grounding search）"

# ============================================================
# Stability AI / Stable Diffusion
# ============================================================
stability_ai:
  platform:
    name: "Stable Diffusion / Stability AI"
    provider: "Stability AI"
    latest_models:
      - "Stable Diffusion 系列（社群生態）"
      - "Stability AI Enterprise 模型"
    status: active
    architecture: "Latent Diffusion Model"

  capabilities:
    text_to_image: true
    image_to_image: true
    inpainting: true
    outpainting: true
    upscaling: true
    text_rendering: "fair"
    style_reference: true         # 透過 LoRA/IP-Adapter
    character_reference: true     # 透過 LoRA 訓練
    negative_prompt: true         # Stable Diffusion 強項
    controlnet_equiv: true        # ControlNet 原生支援
    batch_generation: true
    lora_support: true            # LoRA 微調
    max_resolution: "依模型不同（SD-XL 1024x1024、SD3 可更高）"
    output_formats: ["png", "jpg", "webp"]

  api:
    available: true
    endpoint: "Stability AI Platform API / Dream Studio"
    cloud_partners: ["AWS Bedrock", "Azure", "NVIDIA"]
    open_source: true             # 模型權重公開（社群授權）
    local_deployment: true        # 完全可本地部署

  pricing:
    free_tier: "開源模型免費本地使用"
    platform_api: "依 Stability AI 平台定價"
    commercial_license: "社群授權（依具體模型版本條款）"

  strengths:
    - "最成熟的開源生態系統（LoRA、ControlNet、ComfyUI）"
    - "完全可本地部署，無 API 依賴"
    - "Negative prompt 原生支援"
    - "最強大的微調生態"

  weaknesses:
    - "Stability AI 公司經營狀況不穩定"
    - "原始模型品質已被 FLUX 等超越"
    - "設定複雜度較高"

  best_for:
    - "需要完全離線本地部署的場景"
    - "深度客製化和微調工作流"
    - "已建成 SD 生態工具鏈的團隊"
```
