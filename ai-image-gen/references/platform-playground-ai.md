# Playground AI — 平台深度資料

> 資料更新截至：2026-03-29（來源：Playground 官網、PGv3 技術報告）

```yaml
platform:
  name: "Playground AI"
  provider: "Playground AI, Inc."
  latest_models:
    - name: "Playground v3 (PGv3)"
      status: active (default)
      release_date: "2024-2025"
      description: "LLM 整合的圖形設計專精模型"
      technical_report: "https://arxiv.org/html/2409.10695v1"
    - name: "Playground v2.5"
      status: legacy
  auxiliary_models:
    - "GPT-4o（Pro 模型——有限次數）"
    - "Nano Banana / Nano Banana Pro (Google)"
    - "Seedream (ByteDance)"
  release_date: "PGv3: 2024 Q4; 持續更新"
  architecture: "LLM-integrated diffusion（整合大語言模型的擴散模型）"

capabilities:
  text_to_image: true
  image_to_image: false         # 無獨立 img2img 功能
  inpainting: false             # 無 inpainting 功能
  outpainting: false
  upscaling: true               # Pro Plus 方案提供（Background removal + Upscaling）
  text_rendering: "excellent"   # PGv3 的核心優勢，文字合成分數 82% 超越所有 SOTA 模型
  style_reference: false        # 無風格參考圖功能
  character_reference: false    # 無角色一致性參考
  negative_prompt: false        # 不支援 negative prompt
  controlnet_equiv: false       # 無 ControlNet 等效功能
  batch_generation: false       # 單次生成
  color_control: true           # 精細色彩控制（指定物件使用特定顏色）
  composition_control: true     # 佈局和排版控制
  cultural_knowledge: true      # LLM 整合帶來文化知識（節日、迷因、名人、運動隊伍等）
  design_templates: true        # 豐富的設計模板（Logo, T-shirt, Poster, Stickers 等）
  argus_vlm: true               # 自研 VLM 可生成精確圖像描述用於復刻
  max_resolution: "推測 1024×1024 至 2048×2048（未公開精確規格）"
  aspect_ratios:
    - "依設計模板不同（logo, poster, wallpaper 等）"
    - "可自訂尺寸"
  output_formats:
    - "png"
    - "jpg"

api:
  available: false              # 僅 Pro Plus 可申請，需月生成 1M+ 圖片
  application_form: "https://tally.so/r/nW56ee"
  note: "目前僅開放給大量使用夥伴（1M+/月），非公開 API"
  sdk_languages: []
  auth_method: "N/A"
  rate_limits: "Free: 10/3hr; Pro: 75/3hr; Pro Plus: Unlimited"
  open_source: false            # 模型不開源（但有發表技術論文）
  local_deployment: false

pricing:
  app_plans:
    - name: "Free"
      price_monthly: "$0"
      image_gen: "10/3小時"
      pro_model_edits: "3/月（GPT-4o, Nano Banana, Seedream）"
      commercial_use: false
      downloads: "10/天"
    - name: "Pro"
      price_monthly: "$15（年付 $12/月）"
      image_gen: "75/3小時"
      pro_model_edits: "150/月"
      commercial_use: true
      premium_templates: "Unlimited"
      downloads: "Unlimited"
    - name: "Pro Plus"
      price_monthly: "$45（年付 $36/月）"
      image_gen: "Unlimited"
      pro_model_edits: "1,000/月"
      pro_plus_models: "250 Nano Banana Pro edits/月"
      commercial_use: true
      premium_templates: "Unlimited"
      upscaling_bg_removal: "Unlimited"
      extras: ["Priority support", "API access（需申請）", "Shopping discounts"]
  free_tier: "免費版：10 張/3小時，3 次 Pro 模型編輯/月"
  commercial_license: "Pro 及以上方案：全球免版稅商用授權"

strengths:
  - "文字渲染業界頂尖（82% text synthesis score，超越所有 SOTA 模型）"
  - "prompt 理解力最強（DPG-bench Hard: 88.62 vs Ideogram 80.12 vs FLUX 78.69）"
  - "精細色彩控制——可為特定物件指定精確顏色"
  - "設計導向——豐富的模板庫（Logo, T-shirt, Poster, Stickers, Cards 等）"
  - "LLM 整合架構帶來文化知識和複雜指令理解"

weaknesses:
  - "功能極度聚焦設計——無 img2img、inpainting、outpainting、ControlNet"
  - "無公開 REST API（僅大客戶可申請）"
  - "攝影寫實能力不如 Midjourney、FLUX、Nano Banana"

best_for:
  - "平面設計——Logo、海報、T-shirt、貼紙、社群媒體圖片"
  - "需要精確文字渲染的設計稿"
  - "品牌素材和行銷圖片製作"
  - "需要精細色彩和排版控制的創作"
  - "個人設計師和小團隊（性價比高，Pro Plus $45/月無限生成）"
```

---

## Prompt 撰寫技巧

### 核心原則
- **PGv3 是最懂設計的 AI**：把它當作一個圖形設計師，給予詳細的視覺指示
- **越詳細越好**：PGv3 支援比其他模型更長、更細節的 prompt
- **色彩可以精確指定**：「The title text in #FF5733 orange, background in navy blue (#1B2A4A)」
- **文化引用有效**：可以引用節日、迷因、名人、品牌風格等

### Prompt 結構建議
```
[設計類型] + [主要元素] + [文字內容（如需要）] + [色彩規範] + [風格/美學] + [排版/構圖指示]
```

### 色彩控制技巧
```
✅ 精確：A poster with the title in crimson red (#DC143C) on a midnight blue (#191970) background
✅ 調色盤：Use a pastel color palette — soft pink, lavender, mint green, and cream
✅ 對比：High contrast design with black background and neon green (#39FF14) accents
```

### 文字渲染技巧
- PGv3 對文字的精確度極高，直接在 prompt 中放入要顯示的文字即可
- 支援多行文字、不同字體風格描述
- 可指定文字位置：「centered at the top」「bottom-left corner」

### Argus VLM 復刻工作流
1. 上傳一張你喜歡的設計
2. 用 Argus 生成精確圖像描述
3. 用該描述作為新 prompt 生成類似風格的設計

### Prompt 範例

**Logo 設計**
```
A minimalist logo for a coffee brand called "DAWN BREW".
The logo features a stylized sunrise over a coffee cup silhouette.
Colors: warm amber (#FFA500) and chocolate brown (#3E2723).
Clean vector style, suitable for business cards and merchandise.
White background, centered composition.
```

**社群媒體圖片**
```
An Instagram post for a summer sale announcement.
Bold text "SUMMER SALE 50% OFF" in white with a slight drop shadow.
Background: tropical gradient from coral pink to ocean blue.
Decorative elements: palm leaves, sunglasses, and starfish scattered around.
Aspect ratio 1:1, vibrant and eye-catching.
```

**Poster 設計**
```
A retro-style concert poster for "MIDNIGHT ECLIPSE" performing at
"THE LUNAR LOUNGE, March 21st 2026".
Art deco inspired geometric patterns in gold and deep purple.
The band name in large serif font at the top.
Venue details in smaller text at the bottom.
Vintage paper texture overlay.
```

**T-shirt 圖案**
```
A vintage-style illustration for a t-shirt graphic.
A grizzly bear wearing sunglasses and a Hawaiian shirt, holding
a surfboard. Text reads "BEAR BEACH CLUB — EST. 1987".
Distressed print effect, limited color palette: 3 colors only
(navy, gold, off-white). Transparent background.
```

**迷因/幽默設計**
```
A funny motivational poster with a cat in a tiny business suit
sitting at a desk. The cat looks overwhelmed by paperwork.
Text at the top: "HANG IN THERE"
Text at the bottom: "It's only Monday."
Clean, bold typography. Warm, slightly desaturated tones.
```

### 與 Midjourney 的 Prompt 對比

| 特性 | Playground PGv3 | Midjourney |
|------|----------------|------------|
| Prompt 風格 | 詳細設計說明 | 藝術性關鍵字 |
| 文字控制 | 直接寫，極精確 | --no text 排除更常用 |
| 色彩控制 | 支援 hex 色碼 | 靠描述性詞彙 |
| 構圖 | 明確位置指示 | 靠風格參數 |
| 特殊參數 | 無（純 prompt） | --ar --v --s --c --sref 等 |
| 最佳用途 | 平面設計 | 藝術攝影 |
