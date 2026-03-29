# Midjourney — 平台深度資料

> 資料更新截至：2026-03-29（來源：Midjourney 官方文件、公開資訊）

```yaml
platform:
  name: "Midjourney"
  provider: "Midjourney, Inc."
  latest_models:
    - name: "Midjourney V7"
      status: active (default)
      release_date: "2025 下半年"
    - name: "Midjourney V8 Alpha"
      status: alpha/testing
      release_date: "2026 初"
    - name: "Midjourney V6.1"
      status: active (legacy)
  release_date: "V7 正式版 2025; V8 Alpha 2026 初"
  architecture: "diffusion（自研模型）"

capabilities:
  text_to_image: true
  image_to_image: true          # blend 功能、image prompt weight (--iw)
  inpainting: true              # Web Editor 提供區域重繪
  outpainting: true             # Web Editor 支援延伸畫布（pan/zoom）
  upscaling: true               # 2x / 4x upscale（subtle / creative 模式）
  text_rendering: "fair"        # V7 改善但仍非最強，複雜文字偶有錯誤
  style_reference: true         # --sref 風格參考圖
  character_reference: true     # --cref 角色一致性參考
  negative_prompt: true         # --no 參數排除元素
  controlnet_equiv: false       # 無直接 ControlNet 等效，但有 --cref / --sref 控制
  batch_generation: true        # 預設 4 張圖一組，--repeat 批次
  video_generation: true        # SD / HD 影片生成
  max_resolution: "約 2048×2048 原生，upscale 後更高"
  aspect_ratios:
    - "任意比例（--ar W:H）"
    - "常用：1:1, 16:9, 9:16, 3:2, 2:3, 4:3, 21:9 等"
  output_formats:
    - "png"
    - "jpg"

api:
  available: false              # 截至 2026 Q1 仍無公開 REST API
  web_interface: true           # midjourney.com 網頁版
  discord_bot: true             # Discord 機器人仍可用
  sdk_languages: []
  auth_method: "Midjourney 帳號訂閱"
  rate_limits: "依方案不同，最多 12 concurrent fast / 3 relax"
  open_source: false
  local_deployment: false

pricing:
  free_tier: "無永久免費方案"
  subscription_plans:
    - name: "Basic"
      price_monthly: "$10"
      price_annual: "$8/月（$96/年）"
      fast_gpu_time: "3.3 hr/month (200 min)"
      relax_mode: false
    - name: "Standard"
      price_monthly: "$30"
      price_annual: "$24/月（$288/年）"
      fast_gpu_time: "15 hr/month"
      relax_mode: "Unlimited Images"
    - name: "Pro"
      price_monthly: "$60"
      price_annual: "$48/月（$576/年）"
      fast_gpu_time: "30 hr/month"
      relax_mode: "Unlimited Images & SD Video"
      extras: ["Stealth Mode"]
    - name: "Mega"
      price_monthly: "$120"
      price_annual: "$96/月（$1152/年）"
      fast_gpu_time: "60 hr/month"
      relax_mode: "Unlimited Images & SD Video"
      extras: ["Stealth Mode"]
  extra_gpu_time: "$4/hr"
  commercial_license: "所有付費訂閱者可商用（年營收超過 $1M 需 Pro/Mega 方案）"

strengths:
  - "業界頂尖的美學品質和視覺風格多樣性"
  - "--sref 風格參考、--cref 角色一致性 為獨特的創意控制手段"
  - "社群生態豐富，Discord 社群是最大的 AI 藝術社群之一"
  - "Upscale（subtle / creative）品質極高"
  - "V7/V8 在寫實和構圖方面大幅進步"

weaknesses:
  - "無公開 REST API（無法直接程式化整合）"
  - "文字渲染品質仍落後 ChatGPT、Ideogram"
  - "學習曲線：需學習參數語法（--ar, --v, --s 等）"

best_for:
  - "概念藝術和創意探索"
  - "高品質藝術與攝影風格圖像"
  - "品牌視覺和風格一致性（--sref）"
  - "角色設計和插畫"
  - "社群互動和靈感交流"
```

---

## 參數語法完整指南

### 基本結構
```
/imagine prompt: [prompt text] --parameter1 value --parameter2 value
```
在 Web 版直接輸入 prompt 並在後方加參數。

### 核心參數表

| 參數 | 語法 | 說明 | 預設值 |
|------|------|------|--------|
| **Aspect Ratio** | `--ar W:H` | 寬高比 | 1:1 |
| **Version** | `--v 7` | 模型版本（5.2, 6, 6.1, 7） | 最新穩定版 |
| **Stylize** | `--s 0-1000` | 藝術性程度（低=忠實 prompt，高=美化） | 100 |
| **Chaos** | `--c 0-100` | 變化多樣性 | 0 |
| **Weird** | `--w 0-3000` | 非傳統/實驗性風格 | 0 |
| **Quality** | `--q .25/.5/1` | 渲染品質（影響速度和 GPU 消耗） | 1 |
| **Seed** | `--seed 0-4294967295` | 固定隨機種子以重現結果 | 隨機 |
| **Stop** | `--stop 10-100` | 提前停止渲染（模糊/抽象效果） | 100 |
| **Tile** | `--tile` | 生成無縫拼接圖案 | 關 |
| **Repeat** | `--repeat N` 或 `--r N` | 批次重複生成 N 次 | 1 |
| **No** | `--no [items]` | Negative prompt（排除元素） | 無 |
| **Personalize** | `--p` | 套用個人化偏好 | 關 |

### 參考圖參數

| 參數 | 語法 | 說明 |
|------|------|------|
| **Style Reference** | `--sref [URL]` | 風格參考圖（可多張） |
| **Style Weight** | `--sw 0-1000` | 風格參考影響力 |
| **Character Reference** | `--cref [URL]` | 角色一致性參考 |
| **Character Weight** | `--cw 0-100` | 角色參考影響力（0=僅面部，100=全身） |
| **Image Weight** | `--iw 0-3` | 圖像 prompt 在混合中的權重 |

### Negative Prompt 使用方式
```
--no text, watermark, blurry, deformed
```
- 使用逗號分隔多個排除項
- 可排除元素：物件、風格、顏色、材質等
- **注意**：`--no` 不如 Stable Diffusion 的 negative prompt 精細，主要用於排除大類元素

### Prompt 權重語法
```
cat::2 dog::1
```
- 使用 `::` 緊接數字指定 prompt 片段的權重
- 預設權重為 1
- 可使用負數權重（如 `tree::-0.5`）降低某元素的存在感

### Prompt 範例

**攝影寫實**
```
/imagine prompt: elegant woman in a flowing white dress standing in a golden
wheat field at sunset, cinematic lighting, shallow depth of field, shot on
Hasselblad, volumetric god rays --ar 3:2 --v 7 --s 200
```

**概念藝術**
```
/imagine prompt: ancient floating city in the clouds, intricate steampunk
architecture, waterfalls cascading into the void below, dramatic sunset,
digital matte painting style --ar 21:9 --v 7 --s 500 --c 30
```

**角色設計（一致性）**
```
/imagine prompt: portrait of a cyberpunk samurai, neon blue armor, scar across
left eye, determined expression, dark urban background --cref [reference_URL]
--cw 80 --ar 2:3 --v 7
```

**品牌風格一致性**
```
/imagine prompt: minimalist product photography of a ceramic vase, soft shadows
--sref [brand_style_URL] --sw 600 --ar 4:5 --s 150
```

**無縫圖案**
```
/imagine prompt: botanical illustration pattern, wildflowers and ferns,
vintage engraving style, muted earth tones --tile --ar 1:1 --v 7
```
