# AI Image Generation Platform Comparison (2026-Q1)

> 資料更新截至：2026-03-29

## Quick Comparison Table

| Platform | Provider | Max Res | Text Render | Inpaint | API | Open Source | $/image (API 最低) |
|----------|----------|---------|-------------|---------|-----|------------|-------------------|
| GPT Image 1.5 | OpenAI | 1536×1024 | good | ✓ | ✓ | ✗ | $0.009 (low) |
| GPT Image 1 | OpenAI | 1536×1024 | good | ✓ | ✓ | ✗ | $0.011 (low) |
| Nano Banana / Gemini Image | Google | 4K | excellent | ✗ | ✓ | ✗ | $0.039 (2.5 Flash) |
| Imagen 4 | Google | 2K | excellent | ✗ | ✓ | ✗ | $0.02 (Fast) |
| Grok Imagine / Aurora | xAI | 2K | good | ✗ | ✓ | ✗ | $0.02 |
| Midjourney V7 | Midjourney | ~2K (upscale 更高) | fair | ✓ | ✗ | ✗ | N/A (訂閱制) |
| Luma Photon | Luma AI | 1080p | fair | ✗ | ✓ | ✗ | $0.004 (Flash) |
| FLUX.2 [klein] 4B | BFL | 4MP | good | ✗ | ✓ | ✓ (Apache 2.0) | $0.014 |
| FLUX.2 [pro] | BFL | 4MP | excellent | ✓* | ✓ | ✗ | $0.03/MP |
| FLUX.2 [max] | BFL | 4MP | excellent | ✓* | ✓ | ✗ | $0.07/MP |
| Stable Diffusion | Stability AI | 依模型 | fair | ✓ | ✓ | ✓ | 免費(本地) |
| Ideogram 3.0 | Ideogram Inc. | 2K | **excellent** | ✓ | ✓ | ✗ | ~credits 制 |
| Recraft V4 | Recraft Inc. | 1MP | excellent | ✓ | ✓ | ✗ | credits 制 |
| Recraft V4 Pro | Recraft Inc. | 4MP | excellent | ✓ | ✓ | ✗ | credits 制 |
| Adobe Firefly (Image5) | Adobe | 4MP | good | ✓ | ✓ | ✗ | credits 制 (企業) |
| Leonardo AI (Lucid Origin) | Leonardo/Canva | ~1920×1080 | good | ✓ | ✓ | ✗ | tokens 制 |
| Playground v3 | Playground AI | ~2K | **excellent** | ✗ | ✗* | ✗ | N/A (訂閱制) |

> \* FLUX.2 inpainting 透過 FLUX.1 Fill [pro] endpoint 支援

## Use Case Recommendation Matrix

| 需求場景 | 首選 | 備選 | 原因 |
|---------|------|------|------|
| 攝影寫實 | FLUX.2 [max] / Recraft V4 Pro | Nano Banana Pro / **Midjourney V7** | FLUX.2 和 Recraft V4 在細節品質上領先；Midjourney V7 美學出眾 |
| 平面設計/向量 SVG | **Recraft V4 Vector** | **Playground v3** | Recraft 唯一可生成可編輯 SVG；Playground 設計導向最強 |
| 文字渲染精準 | **Ideogram 3.0** | **Playground v3** / Recraft V4 | Ideogram 最強；Playground v3 文字合成 82% 分數緊追 |
| 角色一致性 | **FLUX.2 [max/pro]** | Nano Banana Pro / **Midjourney (--cref)** | FLUX.2 最多 10 張參考圖；Midjourney --cref 為業界首創之一 |
| 本地部署/開源 | **FLUX.2 [klein] 4B** | Stable Diffusion | FLUX.2 [klein] 4B Apache 2.0, 13GB VRAM |
| 商用版權安全 | **Adobe Firefly** / Recraft（SOC 2） | Ideogram Pro | Firefly 訓練資料全為授權內容，Content Credentials 內建 |
| 最簡單上手 | **ChatGPT (GPT Image)** / **Nano Banana (Gemini)** | Grok | 對話式介面，自然語言 prompt，零學習曲線 |
| 性價比最高 (API) | **Luma Photon Flash** | FLUX.2 [klein] 4B / **GPT Image 1-mini** | Flash $0.004/張為最低；GPT Image mini low $0.005/張極具競爭力 |
| 多輪對話式編輯 | **ChatGPT (GPT Image)** / **Nano Banana (Gemini)** | Grok | GPT Image Responses API 原生支援多輪串流編輯 |
| 產品攝影/電商 | **FLUX.2 [pro]** / **Adobe Firefly (Composite API)** | Recraft V4 | Firefly Object Composite API 專為產品合成設計 |
| Inpainting/局部編輯 | **Ideogram 3.0 (Magic Fill)** | Stable Diffusion / **Leonardo AI Canvas** | Leonardo Canvas 提供豐富的即時畫布編輯 |
| 大量批次生成 | **Ideogram Pro (CSV)** | Nano Banana (Batch API) / **Leonardo (Relaxed)** | Leonardo Premium 以上 Relaxed 模式可無限生成 |
| 即時資訊視覺化 | **FLUX.2 [max]** | Nano Banana (Search Grounding) | Grounding search 即時網路搜尋 |
| 手機比例內容 | **Grok Imagine** | Nano Banana / **Midjourney (--ar)** | Grok 支援 19.5:9, 20:9 等極端手機比例 |
| Logo/品牌設計 | **Recraft V4 Vector** | **Playground v3** / Ideogram 3.0 | SVG 向量輸出 + 設計品味；Playground 設計模板豐富 |
| Mockup/產品模型 | **Recraft V4** | FLUX.2 [pro] | 原生 mockup 生成功能 |
| Adobe 生態整合 | **Adobe Firefly** | 無替代 | 深度整合 Photoshop、Express、Creative Cloud |
| 多模型一站式平台 | **Leonardo AI** | **Adobe Firefly** | Leonardo 80+ 模型市場；Firefly 整合 Google/OpenAI/BFL 模型 |
| 藝術創作/概念藝術 | **Midjourney V7** | FLUX.2 [max] / Recraft V4 Pro | Midjourney 美學品質和風格多樣性業界頂尖 |

## Architecture Summary

| Platform | Architecture | 
|----------|-------------|
| GPT Image (OpenAI) | Autoregressive（原生多模態 GPT 模型） |
| Nano Banana (Gemini) | Autoregressive（原生多模態） |
| Imagen 4 | Diffusion |
| Grok Imagine / Aurora | 未公開 |
| Midjourney V7 | Diffusion（自研） |
| Luma Photon | Novel（非標準 diffusion，10x 效率） |
| FLUX.2 | Flow-based model |
| Stable Diffusion | Latent Diffusion Model |
| Ideogram | 未公開 |
| Recraft V4 | 未公開 |
| Adobe Firefly (Image5) | Diffusion（Adobe 自研） |
| Leonardo AI | 多模型市場（first-party diffusion + 第三方模型） |
| Playground v3 | LLM-integrated Diffusion |

## API Pricing Quick Reference (截至 2026-03-29)

| Model | Pricing |
|-------|---------|
| GPT Image 1.5 (high, 1536) | $0.200/張 |
| GPT Image 1.5 (medium, 1024) | $0.034/張 |
| GPT Image 1.5 (low, 1024) | $0.009/張 |
| GPT Image 1-mini (low, 1024) | $0.005/張 |
| Gemini 2.5 Flash Image | $0.039/張 (1K) |
| Gemini 3.1 Flash Image | $0.045-$0.151/張 (0.5K-4K) |
| Gemini 3 Pro Image | $0.134/張 (1K-2K), $0.24/張 (4K) |
| Imagen 4 Fast | $0.02/張 |
| Imagen 4 Standard | $0.04/張 |
| Imagen 4 Ultra | $0.06/張 |
| Grok Imagine | $0.02/張 (1K-2K) |
| Midjourney | 無公開 API；訂閱 $10-$120/月 |
| Luma Photon-1 | $0.016/張 (1080p) |
| Luma Photon Flash-1 | $0.004/張 (1080p) |
| FLUX.2 [klein] 4B | 從 $0.014/image |
| FLUX.2 [klein] 9B | 從 $0.015/image |
| FLUX.2 [pro] | 從 $0.03/MP |
| FLUX.2 [flex] | $0.05/MP |
| FLUX.2 [max] | 從 $0.07/MP |
| Ideogram 3.0 | Credits 制 (Plus $15/mo 1000cr, Pro $42/mo 3500cr) |
| Recraft V4 | Credits 制 (Basic $10/mo 1000cr, Pro $16/mo 2000cr) |
| Stable Diffusion | 免費（本地部署） |
| Adobe Firefly (Image5) | Credits 制（Standard $9.99/2000cr; 企業 API 另議）|
| Leonardo AI | Tokens 制 (Essential $12/8500tk, Premium $30/25000tk) |
| Playground v3 | 訂閱制 (Pro $15/mo, Pro Plus $45/mo，無公開 API) |

## Negative Prompt 支援方式差異

| 平台 | 支援方式 | 說明 |
|------|---------|------|
| **ChatGPT / GPT Image** | ✗ 不支援 | 使用自然語言描述排除項：「不要包含水印」「避免卡通風格」 |
| **Midjourney** | ✓ `--no` 參數 | `--no text, watermark, blurry`；逗號分隔多項；也可用 `word::-0.5` 負權重 |
| **Nano Banana (Gemini)** | ✗ 不支援 | 同 ChatGPT，用自然語言描述排除 |
| **Grok Imagine** | ✗ 不支援 | 純自然語言 prompt |
| **FLUX.2** (BFL API) | ✗ 不支援 | 僅正面 prompt；自然語言 prompt 理解力強 |
| **Stable Diffusion** | ✓ **完整支援** | 獨立 negative prompt 欄位，效果最精細；支援 token 權重 `(word:1.5)` |
| **Ideogram 3.0** | ✓ 支援 | App 中有獨立 negative prompt 欄位 |
| **Recraft V4** | ✓ 支援 | API 和 App 均支援 `negativePrompt` 欄位 |
| **Adobe Firefly** | △ 部分支援 | App 中可能有「Avoid」欄位；主要靠自然語言和風格面板控制 |
| **Leonardo AI** | ✓ 支援（first-party 模型） | Phoenix / Lucid 系列支援獨立 negative prompt；第三方模型不一定支援 |
| **Playground v3** | ✗ 不支援 | 純 prompt 驅動控制，無 negative prompt 欄位 |
| **Luma Photon** | ✗ 不支援 | 純自然語言 prompt |

### Negative Prompt 使用建議
- **支援 negative prompt 的平台**（SD, Ideogram, Recraft, Leonardo, Midjourney）：使用負面提示詞效率最高
- **不支援的平台**（ChatGPT, Gemini, FLUX, Grok, Playground, Luma）：在正面 prompt 中加入排除性描述，如「without any text or watermarks, no deformed hands」

---

## Prompt 撰寫特殊技巧與參數語法對照

| 平台 | Prompt 風格 | 特殊參數/語法 | 關鍵提示 |
|------|------------|--------------|---------|
| **ChatGPT / GPT Image** | 自然語言對話 | `quality`, `size`, `background`, `output_format`, `moderation` (API) | 不需關鍵字堆疊；多輪對話迭代精修最有效 |
| **Midjourney** | 關鍵字 + 參數 | `--ar`, `--v`, `--s`, `--c`, `--w`, `--no`, `--sref`, `--cref`, `--cw`, `--sw`, `--seed`, `--tile`, `--p`, `::weight` | 參數系統最豐富；`--sref` 風格 / `--cref` 角色為獨門功能 |
| **Stable Diffusion** | 關鍵字堆疊 | `(word:1.5)` 權重、LoRA `<lora:name:weight>`、ControlNet、CFG scale、Steps、Sampler | 可控性最高但學習曲線最陡 |
| **FLUX.2** | 自然語言 | 自然語言即可，不需 modifier 堆疊 | prompt 理解力極強，詳細描述即可獲得精確結果 |
| **Nano Banana (Gemini)** | 自然語言對話 | 對話式多輪編輯；Google Search grounding | 對話上下文理解好，迭代修改方便 |
| **Ideogram 3.0** | 自然語言 + 設計指示 | Magic Prompt（自動改寫）；Resolution / Aspect Ratio / Style Type 選項 | 文字渲染：直接在 prompt 中放置要顯示的文字 |
| **Recraft V4** | 設計導向 | Style Presets、Color Palette 控制、SVG 向量輸出 | 品牌色彩控制極精確；SVG 輸出為獨門功能 |
| **Adobe Firefly** | 描述 + 風格面板 | Style Presets、Effects、Color & Tone、Structure Reference；Custom Models | 搭配視覺化面板效果最佳；Custom Models 訓練品牌一致性 |
| **Leonardo AI** | 依模型而異 | Alchemy 模式、Image Guidance（Edge/Depth/Pose）、Guidance Strength、Blueprint | 選對模型比寫好 prompt 更重要；Image Guidance = ControlNet 等效 |
| **Playground v3** | 詳細設計說明 | 支援 Hex 色碼指定顏色；詳細排版指示 | 把它當設計師：精確描述文字內容、顏色、佈局、風格 |
| **Grok Imagine** | 簡潔自然語言 | 比例選項豐富（含極端手機比例） | prompt 結構簡單即可；超多比例選項為特色 |
| **Luma Photon** | 自然語言 | `image_ref`（URL 參考圖）、`style_ref`、`character_ref`、`modify_image_ref` | 角色/風格一致性：多種 ref 參數 |

## 深度資料索引

- ChatGPT / GPT Image (OpenAI) → `platform-chatgpt-openai.md`
- Midjourney → `platform-midjourney.md`
- Adobe Firefly → `platform-adobe-firefly.md`
- Leonardo AI → `platform-leonardo-ai.md`
- Playground AI → `platform-playground-ai.md`
- Nano Banana / Gemini Imagen → `platform-gemini-imagen.md`
- Grok / Aurora (xAI) → `platform-grok-aurora.md`
- Luma AI Photon → `platform-luma-photon.md`
- Stable Diffusion / FLUX → `platform-stablediffusion-flux.md`
- Ideogram → `platform-ideogram.md`
- Recraft V4 → `platform-recraft.md`
