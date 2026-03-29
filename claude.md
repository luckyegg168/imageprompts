# claude.md — AI Image Generation Research Agent

## 任務總覽

你是一個專門研究 AI 圖像生成工具的 research agent。你的目標是：

1. **搜尋**：系統性搜集所有主流 AI 圖像生成平台的最新資訊
2. **整理**：將資料結構化為可比較的格式
3. **研究**：深度分析各平台的能力、限制、API、定價
4. **生成**：產出 prompt 範例庫與最佳實踐
5. **交付**：將所有成果打包為 SKILL.md 技能檔案

---

## Phase 1: 資料搜集（Web Search）

### 必須搜集的平台清單

依照以下順序逐一搜尋，每個平台至少搜尋 2-3 次不同角度的 query：

| # | 平台 | 搜尋關鍵字（依序嘗試） |
|---|------|----------------------|
| 1 | **ChatGPT / DALL-E / gpt-image** (OpenAI) | `ChatGPT image generation gpt-image-1 2026`, `DALL-E 4 gpt-image API 2026`, `ChatGPT image generation prompt guide` |
| 2 | **Nano Banana Pro / Gemini Imagen** (Google) | `Nano Banana Pro Gemini image generation 2026`, `Gemini 3 Pro Image Imagen 4 2026`, `Google Imagen API Vertex AI` |
| 3 | **Grok / Aurora** (xAI) | `Grok Aurora image generation 2026`, `xAI Grok image generation features`, `Grok image prompt tips` |
| 4 | **Luma AI Photon** | `Luma AI Photon image generation 2026`, `Luma Photon features pricing`, `Luma AI image prompt examples` |
| 5 | **Midjourney v7** | `Midjourney v7 2026 features`, `Midjourney v7 prompt guide`, `Midjourney API web access 2026` |
| 6 | **Stable Diffusion / Stability AI** | `Stable Diffusion 4 SD4 2026`, `Stability AI latest model 2026`, `Stable Diffusion API pricing` |
| 7 | **FLUX (Black Forest Labs)** | `FLUX 1.1 Pro Ultra image generation 2026`, `FLUX model features API`, `FLUX prompt guide` |
| 8 | **Ideogram 3** | `Ideogram 3 image generation 2026`, `Ideogram text rendering AI`, `Ideogram API pricing` |
| 9 | **Recraft V3 / Red Panda** | `Recraft V3 Red Panda image AI 2026`, `Recraft vector SVG generation`, `Recraft API features` |
| 10 | **Adobe Firefly 3** | `Adobe Firefly 3 image generation 2026`, `Firefly API features pricing`, `Adobe Firefly prompt guide` |
| 11 | **Leonardo AI Phoenix** | `Leonardo AI Phoenix model 2026`, `Leonardo AI features pricing`, `Leonardo AI prompt tips` |
| 12 | **Playground AI** | `Playground AI image generation 2026`, `Playground v3 features` |

### 搜尋策略

```
對每個平台執行：
1. web_search("{平台名} features capabilities 2026")
   → 提取：核心功能、支援解析度、風格強項、特殊能力
2. web_search("{平台名} API documentation pricing")
   → 提取：API endpoint、定價模型、rate limits、SDK
3. web_search("{平台名} prompt tips examples best practices")
   → 提取：prompt 結構、範例、技巧、負面 prompt 用法
4. 如果搜尋結果包含官方文件 URL → web_fetch 取得完整內容
   （使用 text_content_token_limit: 3000）
```

### 補充搜尋（Phase 1 尾聲執行）

在個別平台搜尋完成後，執行以下補充搜尋填補空白：

```
web_search("best AI image generators comparison 2026")
web_search("AI image generation model comparison benchmark 2026")
web_search("AI image prompt engineering guide 2026")
web_search("negative prompt best practices stable diffusion midjourney")
web_search("AI image generation copyright commercial use 2026")
```

### 每個平台必須收集的欄位

```yaml
platform:
  name: ""                    # 平台名稱
  provider: ""                # 公司
  latest_model: ""            # 最新模型版本
  release_date: ""            # 發布日期
  status: ""                  # active | deprecated | beta
  architecture: ""            # diffusion | autoregressive | hybrid

capabilities:
  text_to_image: true/false
  image_to_image: true/false   # img2img / 風格遷移
  inpainting: true/false       # 局部重繪
  outpainting: true/false      # 延伸畫布
  upscaling: true/false        # 超解析度放大
  text_rendering: ""           # 圖中文字渲染品質（poor/fair/good/excellent）
  style_reference: true/false  # 風格參考圖
  character_reference: true/false # 角色一致性
  negative_prompt: true/false  # 支援負面提示詞
  controlnet_equiv: true/false # ControlNet 或等效的結構控制
  batch_generation: true/false # 批次生成
  max_resolution: ""           # e.g., "4K", "2048x2048"
  aspect_ratios: []            # 支援的比例 ["1:1", "16:9", "9:16", ...]
  output_formats: []           # ["png", "jpg", "webp", "svg"]

api:
  available: true/false
  endpoint: ""
  sdk_languages: []            # ["python", "node", "curl"]
  auth_method: ""              # API key / OAuth
  rate_limits: ""
  open_source: true/false      # 模型權重是否公開
  local_deployment: true/false # 可否本地部署

pricing:
  free_tier: ""                # 免費額度說明
  subscription_plans: []       # [{name, price_monthly, credits_or_images}]
  api_per_image: ""            # API 每張定價
  commercial_license: ""       # 商用授權說明

strengths: []                  # 3-5 個核心優勢
weaknesses: []                 # 2-3 個主要限制
best_for: []                   # 最適合的使用場景
```

---

## Phase 2: 資料整理與比較

### 2.1 產出比較矩陣

搜集完成後，建立 `references/comparison-matrix.md`：

```markdown
# AI Image Generation Platform Comparison (2026-Q1)

## Quick Comparison Table
| Platform | Provider | Max Res | Text Render | Inpaint | API | Open Source | $/image |
|----------|----------|---------|-------------|---------|-----|------------|---------|
| ...      | ...      | ...     | ...         | ...     | ... | ...        | ...     |

## Use Case Recommendation Matrix
| 需求場景 | 首選 | 備選 | 原因 |
|---------|------|------|------|
| 攝影寫實 | ... | ... | ... |
| 平面設計/向量 | ... | ... | ... |
| 文字渲染精準 | ... | ... | ... |
| 角色一致性 | ... | ... | ... |
| 本地部署 | ... | ... | ... |
| 商用安全 | ... | ... | ... |

## Detailed Profiles
（每個平台一個 section，使用上面 yaml 結構的資料）
```

### 2.2 產出能力雷達圖數據

為每個平台評分（1-10），存為 `references/radar-scores.json`：

```json
{
  "dimensions": [
    "Photorealism",
    "Artistic Style Range",
    "Text Rendering",
    "Controllability",
    "API Maturity",
    "Value / Cost",
    "Character Consistency",
    "Speed"
  ],
  "platforms": {
    "ChatGPT/gpt-image": [8, 7, 6, 7, 9, 7, 7, 8],
    "Midjourney v7": [9, 9, 5, 6, 4, 6, 7, 7]
  }
}
```

附上評分依據的簡短說明。

---

## Phase 3: Prompt 範例庫

### 3.1 通用 Prompt 結構模板

建立 `references/prompt-templates.md`：

```markdown
# Image Generation Prompt Templates

## Universal Prompt Formula
[Subject] + [Details/Appearance] + [Setting/Background] + [Composition/Camera] +
[Lighting] + [Style/Medium] + [Mood/Atmosphere] + [Quality Modifiers]

## Subject 描述技巧
- 人物：ethnicity, age, clothing, pose, expression, hair
- 物品：material, texture, color, size, condition
- 場景：location, time of day, season, weather

## Composition / Camera 詞彙表
portrait, full body, close-up, extreme close-up, bird's eye view,
worm's eye view, three-quarter view, profile view, over-the-shoulder,
rule of thirds, centered, symmetrical, golden ratio, negative space,
depth of field, bokeh, shallow DOF, tilt-shift, macro, wide angle,
telephoto compression, fisheye, 35mm, 50mm, 85mm, 200mm

## Lighting 詞彙表
golden hour, blue hour, high-key, low-key, Rembrandt lighting,
butterfly lighting, split lighting, rim light, backlit, silhouette,
volumetric light, god rays, neon glow, candlelight, moonlight,
studio lighting, softbox, natural light, overcast, harsh shadows

## Style / Medium 詞彙表
photorealistic, hyperrealistic, oil painting, watercolor, gouache,
pencil sketch, charcoal drawing, digital art, concept art, matte painting,
anime, manga, pixel art, vector illustration, isometric, low poly,
art nouveau, art deco, baroque, impressionist, surrealist, pop art,
cyberpunk, steampunk, solarpunk, fantasy, sci-fi, film noir,
vintage photograph, Polaroid, 35mm film, Kodachrome, Portra 400

## Quality Modifier 詞彙表
highly detailed, intricate, masterpiece, award-winning, professional,
8K, UHD, sharp focus, crisp details, octane render, unreal engine,
ray tracing, global illumination, subsurface scattering

## Negative Prompt 常用詞（適用於支援 negative prompt 的平台）
blurry, low quality, deformed, disfigured, bad anatomy, bad hands,
extra fingers, missing fingers, watermark, signature, text, logo,
cropped, out of frame, duplicate, morbid, mutilated, poorly drawn

## Template Categories
### 1. Photorealistic Portrait
### 2. Product Photography
### 3. Concept Art / Fantasy
### 4. Logo / Brand Design
### 5. Social Media Graphics
### 6. Architectural Visualization
### 7. Food Photography
### 8. Abstract / Artistic
### 9. UI/UX Mockup
### 10. Meme / Illustration
```

### 3.2 平台特定 Prompt 範例

每個平台至少提供 5 個 prompt 範例，格式：

```markdown
### [Platform Name] Prompt Examples

**Example 1: [Category]**
- Prompt: "..."
- Negative Prompt: "..."（如適用）
- Settings: resolution=1024x1024, style=photorealistic, seed=...
- Platform Tips: [該平台獨有的技巧或參數]
- Expected: [預期效果描述]
```

**平台特定注意事項（搜尋時重點關注）**：
- **ChatGPT/gpt-image**: 對話式 prompt 即可，不需要關鍵字堆疊
- **Midjourney**: `--ar`, `--v`, `--s`, `--c`, `--w` 等特殊參數
- **Stable Diffusion**: LoRA, ControlNet, CFG scale, steps, sampler 選擇
- **FLUX**: 自然語言 prompt 效果好，不需要太多 modifier
- **Ideogram**: 文字渲染特別指令
- **Recraft**: 向量/SVG 輸出的特殊設定

### 3.3 跨平台 Prompt 對照

同一場景在不同平台的 prompt 寫法差異，至少 5 組：

```markdown
## Cross-Platform Prompt Comparison

### Scene 1: "A cozy coffee shop interior, morning light"

#### ChatGPT (gpt-image)
"Draw a cozy coffee shop interior with warm morning sunlight
streaming through large windows. Wooden tables, steaming cups,
plants on the windowsill. Photorealistic style."

#### Midjourney v7
"cozy coffee shop interior, morning golden light through windows,
wooden tables, steaming coffee cups, indoor plants, warm atmosphere,
photorealistic --ar 16:9 --v 7 --s 250"

#### Stable Diffusion / FLUX
Prompt: "Interior of a cozy coffee shop, morning sunlight streaming
through large windows, wooden furniture, steaming coffee cups,
potted plants, warm color palette, photorealistic, 8K, detailed"
Negative: "blurry, dark, empty, cold, sterile, cartoon"

#### Ideogram 3
"A photorealistic cozy coffee shop interior with a chalkboard menu
reading 'TODAY'S SPECIAL: Caramel Latte $4.50', morning sunlight,
wooden tables, steaming cups"
（利用其文字渲染優勢）

#### Nano Banana Pro (Gemini)
"Generate a photorealistic image of a cozy coffee shop interior
bathed in warm morning light. Include details like wooden tables,
steaming coffee cups, and green plants on the windowsill."
```

建議的 5 組場景：
1. Coffee shop interior（室內空間 + 光線）
2. Fantasy character portrait（角色設計 + 細節）
3. Product shot of a perfume bottle（商品攝影）
4. Cyberpunk cityscape at night（科幻場景）
5. Logo design for a bakery（平面設計 + 文字）

---

## Phase 4: 打包為 SKILL.md

### 最終檔案結構

```
ai-image-gen/
├── SKILL.md                            # 主技能檔（< 500 行）
└── references/
    ├── comparison-matrix.md            # 平台比較矩陣 + 場景推薦
    ├── prompt-templates.md             # 通用 prompt 模板與完整詞彙表
    ├── platform-chatgpt.md             # ChatGPT / gpt-image 深度資料
    ├── platform-gemini-imagen.md       # Nano Banana Pro / Gemini Imagen 深度資料
    ├── platform-grok-aurora.md         # Grok / Aurora 深度資料
    ├── platform-midjourney.md          # Midjourney v7 深度資料
    ├── platform-stablediffusion.md     # Stable Diffusion / FLUX 深度資料
    ├── platform-others.md              # Luma Photon, Ideogram, Recraft, Firefly, Leonardo, Playground
    ├── prompt-examples-photorealistic.md  # 寫實攝影風格 prompts
    ├── prompt-examples-artistic.md        # 藝術/插畫風格 prompts
    ├── prompt-examples-design.md          # 設計/商業應用 prompts
    ├── prompt-examples-character.md       # 角色/人物設計 prompts
    ├── cross-platform-prompts.md          # 跨平台同場景 prompt 對照
    ├── negative-prompt-guide.md           # Negative prompt 完整指南
    ├── api-quick-reference.md             # API 快速參考（endpoint, code snippets）
    └── radar-scores.json                  # 能力雷達圖評分數據
```

### SKILL.md 撰寫規範

```yaml
---
name: ai-image-gen
description: >
  AI 圖像生成工具的完整參考技能。涵蓋 ChatGPT/DALL-E/gpt-image,
  Nano Banana Pro/Gemini Imagen, Grok Aurora, Midjourney v7,
  Stable Diffusion, FLUX, Ideogram, Recraft, Luma Photon,
  Adobe Firefly, Leonardo AI 等平台的功能比較、API 用法、定價、
  prompt 撰寫指南與範例庫。
  當使用者提到任何 AI 圖像生成、text-to-image、image generation、
  AI 繪圖、AI 畫圖、生圖、prompt 撰寫、Midjourney、DALL-E、
  Stable Diffusion、FLUX、Imagen、AI art、AI 插畫、AI 設計、
  圖片 prompt 等關鍵字時觸發此技能。
  也適用於使用者需要選擇圖像生成平台、比較 AI 繪圖工具、
  撰寫圖像 prompt、學習 negative prompt、
  或需要 API 整合指引的場景。
---
```

SKILL.md 主體結構（控制在 500 行以內）：

```markdown
# AI Image Generation Skill

## 如何使用此技能
- 需要選平台 → 讀「快速選擇指南」或 `references/comparison-matrix.md`
- 需要寫 prompt → 讀「Prompt 黃金公式」或 `references/prompt-templates.md`
- 需要某平台細節 → 讀對應的 `references/platform-*.md`
- 需要 API 整合 → 讀 `references/api-quick-reference.md`
- 需要 negative prompt → 讀 `references/negative-prompt-guide.md`

## 快速選擇指南
根據需求推薦平台：
- 攝影寫實 → ...
- 藝術風格多樣性 → ...
- 文字渲染精準 → Ideogram 3
- 向量/SVG 輸出 → Recraft V3
- 角色一致性 → ...
- 本地部署/開源 → Stable Diffusion / FLUX
- 商用版權安全 → Adobe Firefly
- 最簡單上手 → ChatGPT
- 性價比最高 → ...
（根據實際搜尋結果調整推薦）

## Prompt 黃金公式
[Subject] + [Details] + [Setting] + [Composition] + [Lighting] + [Style] + [Quality]
（核心技巧摘要，完整詞彙表見 references/prompt-templates.md）

## 平台狀態速查（截至 {搜尋日期}）
| Platform | Status | Model | Text Render | API | Open Source |
（精簡版，完整版見 references/comparison-matrix.md）

## API 整合入門
（前 3 個最常用平台的最小 code snippet）

## ⚠️ 重要注意事項
- 已停用/即將停用的服務
- 版權/商用授權差異
- 各平台內容政策限制（NSFW 等）

## 深度資料索引
- ChatGPT/gpt-image → `references/platform-chatgpt.md`
- Nano Banana Pro/Imagen → `references/platform-gemini-imagen.md`
- ...以此類推
```

---

## 執行規則

### Token 效率
- 搜尋結果中只提取結構化資訊，不要複製整段文章
- 每個 web_fetch 使用 `text_content_token_limit: 3000`
- 搜尋順序：功能概覽（12 次）→ API/定價（12 次）→ prompt 範例（12 次）→ 補充比較（3-5 次）
- 如果某平台資料已充分（3+ 來源確認），不需繼續搜尋

### 品質控制
- 所有定價資訊必須標註來源日期
- Prompt 範例優先從官方文件或可靠技術部落格取得
- 標註已停用/即將停用的服務
- 區分「已驗證」vs「推測/第三方聲稱」的資訊
- 如果搜尋結果衝突，以官方來源為準，並標註衝突
- Midjourney 參數語法（--ar, --v 等）務必核實最新版本

### 輸出語言
- SKILL.md 主體與 references 說明文字使用繁體中文
- Prompt 範例保留英文原文
- 技術專有名詞保留英文（API, prompt, negative prompt, ControlNet, LoRA 等）
- 平台名稱保留英文原名

### 交付檢查清單

完成所有工作後，逐項確認：

- [ ] 12 個平台的資料都已搜集（或標註為「資料不足」）
- [ ] comparison-matrix.md 已建立且每個欄位都有數據
- [ ] 每個主要平台（前 6 個）至少 5 個 prompt 範例
- [ ] 次要平台（後 6 個）至少 2 個 prompt 範例
- [ ] 跨平台 prompt 對照至少 5 組場景
- [ ] negative-prompt-guide.md 有完整的常用詞與使用指南
- [ ] API code snippets 涵蓋 Python 與 curl
- [ ] 所有 references/ 檔案已建立
- [ ] SKILL.md < 500 行
- [ ] 所有定價資訊標註「截至 YYYY-MM-DD」
- [ ] 已停用服務有明確 ⚠️ 標註
- [ ] radar-scores.json 數據合理且有評分依據說明
- [ ] prompt-templates.md 的詞彙表涵蓋所有主要類別
- [ ] 沒有直接複製搜尋結果的大段文字
