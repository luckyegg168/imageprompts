# Negative Prompt 完整指南

> Negative prompt（負面提示詞）告訴 AI 模型「不要生成什麼」，是提升圖片品質的關鍵工具

---

## 什麼是 Negative Prompt？

Negative prompt 是一組描述，告訴模型在生成圖像時需要 **避免** 的元素、品質或風格。並非所有平台都支援獨立的 negative prompt 欄位。

### 平台支援對照

| 平台 | 支援方式 | 說明 |
|------|---------|------|
| Stable Diffusion (所有版本) | ✅ 獨立 negative prompt 欄位 | 最完整的 negative prompt 支援 |
| FLUX.2 | ✅ 獨立欄位（API） | 回應效果視模型而定 |
| Midjourney | ⚠️ `--no` 參數 | 僅支援簡短排除詞，如 `--no text watermark` |
| ChatGPT (GPT Image) | ⚠️ 自然語言否定 | 「不要有文字」「不要太暗」 |
| Ideogram | ❌ 不支援 | 需在正面 prompt 中強調想要的 |
| Recraft | ❌ 不支援 | 透過 style preset 控制 |
| Adobe Firefly | ❌ 不支援 | 透過選項面板控制 |
| Leonardo AI | ✅ 獨立欄位 | 類似 Stable Diffusion 用法 |
| Nano Banana Pro / Gemini | ⚠️ 自然語言否定 | 聊天式描述中說明排除項 |
| Grok Aurora | ⚠️ 自然語言否定 | 聊天式描述中說明排除項 |
| Luma Photon | ⚠️ 有限支援 | API 中可嘗試 |
| Playground AI | ✅ 獨立欄位 | 支援標準 negative prompt |

---

## 通用 Negative Prompt 模板

### 🔴 品質控制（幾乎每次都要加）
```
lowres, bad quality, worst quality, low quality, normal quality, jpeg artifacts,
blurry, out of focus, poorly drawn, bad anatomy, wrong anatomy
```

### 🟠 人物/人體（涉及人物時使用）
```
bad anatomy, bad hands, bad fingers, extra fingers, missing fingers, fused fingers,
too many fingers, extra limbs, missing limbs, extra arms, extra legs, mutated hands,
deformed, disfigured, malformed limbs, bad proportions, gross proportions,
long neck, cloned face, ugly, morbid, mutilated
```

### 🟡 面部（特寫/肖像重要場景）
```
deformed face, ugly face, asymmetric eyes, cross-eyed, bad teeth, bad mouth,
extra ear, missing ear, deformed iris, unnatural skin, uncanny valley
```

### 🟢 構圖/版面
```
cropped, out of frame, cut off, two heads, duplicate, clone, mirror image,
border, frame, letterbox, poorly composed
```

### 🔵 浮水印/文字
```
watermark, signature, text, logo, copyright, username, artist name,
writing, label, stamp, banner
```

### 🟣 風格控制
```
# 要寫實時排除：
cartoon, anime, 3d render, illustration, painting, sketch, drawing,
CGI, digital art, unrealistic

# 要藝術風格時排除：
photorealistic, photograph, photo, realistic, real life, 3D, render
```

---

## 場景特定 Negative Prompt

### 📷 產品攝影
```
people, hands, fingers, text, watermark, logo, busy background,
shadows on product, reflections, color cast, low resolution,
cheap looking, plastic, low quality materials
```

### 🏠 室內/建築
```
people, furniture clipping, impossible architecture, MC Escher,
warped perspective, floating objects, extra walls, extra doors,
inconsistent lighting, dark corners
```

### 🌿 自然風景
```
people, buildings, cars, urban elements, power lines, fences,
airplane trails, plastic, trash, signs, roads, artificial structures
```

### 🎮 遊戲角色設計
```
background clutter, multiple characters, text, watermark, frame,
border, real photograph, inconsistent style, modern clothing (for fantasy),
medieval (for sci-fi)
```

### 🍔 食物攝影
```
people, hands, text, watermark, plastic looking food, artificial,
raw, undercooked, burnt, messy plate, dirty table, insects, hair
```

### 👗 時尚/服裝
```
bad anatomy, extra fingers, missing accessories, inconsistent fabric,
wrinkled mess, stained clothing, bad posture, cross-eyed, text, watermark
```

---

## 平台特定 Negative Prompt 用法

### Stable Diffusion 詳細指南

SD 的 negative prompt 效果最顯著。重要概念：

**權重語法（Weighting）：**
```
# 標準 negative
bad anatomy, extra fingers

# 加強權重（更強烈排除）
(bad anatomy:1.4), (extra fingers:1.5)

# 降低權重（輕微排除）
(cartoon:0.7)
```

**CFG Scale 與 Negative Prompt 的關係：**
- CFG 低 (3-5)：negative prompt 效果較弱，生成更自由
- CFG 中 (6-8)：推薦範圍，negative prompt 效果平衡
- CFG 高 (9-15)：negative prompt 效果強烈，但可能過度矯正

**萬用起手式（適用 SDXL）：**
```
lowres, bad anatomy, bad hands, text, error, missing fingers,
extra digit, fewer digits, cropped, worst quality, low quality,
normal quality, jpeg artifacts, signature, watermark, username,
blurry, artist name
```

**針對 SDXL 的增強版：**
```
(worst quality:2), (low quality:2), (normal quality:2), lowres,
bad anatomy, bad hands, text, error, missing fingers, extra digit,
fewer digits, cropped, jpeg artifacts, signature, watermark, username,
blurry, deformed, mutated, extra limbs, extra arms, extra legs,
malformed limbs, fused fingers, too many fingers, long neck
```

### Midjourney `--no` 參數指南

Midjourney 的 negative 功能較簡單但有效：

```
# 基本用法
a beautiful forest landscape --no people text watermark

# 可用多個 --no
a portrait of a warrior --no helmet --no blood

# 常用排除組合
--no text watermark logo                    # 排除文字元素
--no people crowd person                    # 排除人物
--no frame border vignette                  # 排除框架
--no blur bokeh soft                        # 保持銳利
```

**Midjourney `--no` 限制：**
- 不支援權重語法
- 太長的排除列表可能降低效果
- 通常 3-5 個排除詞最有效

### ChatGPT / Gemini 自然語言否定

這些平台不支援結構化 negative prompt，需要在正面描述中表達：

```
# ❌ 不推薦（結構化 negative）
Prompt: a cat
Negative: blurry, watermark

# ✅ 推薦（自然語言融入）
"Draw a sharp, clear photo of a cat. Make sure there is no text,
watermark, or blurry areas in the image. The image should be clean
and professional quality."

# ✅ 也可以用「避免」表達
"Create a portrait. Please avoid: cartoonish style, dark shadows,
asymmetric face, and text overlay."
```

---

## Negative Prompt 常見錯誤

### ❌ 錯誤 1：Negative Prompt 太長
```
# ❌ 過度使用（50+ 個詞）
bad anatomy, bad hands, bad fingers, extra fingers, missing fingers,
fused fingers, too many fingers, extra limbs, missing limbs...
（過長的 negative prompt 會互相衝突，降低整體品質）

# ✅ 精簡版（針對性強）
bad anatomy, bad hands, extra fingers, watermark, blurry
```

### ❌ 錯誤 2：與正面 Prompt 矛盾
```
# ❌ 矛盾
Prompt: "a painting in watercolor style"
Negative: "painting, watercolor"

# ✅ 正確
Prompt: "a painting in watercolor style"
Negative: "photorealistic, 3D render, blurry"
```

### ❌ 錯誤 3：使用否定句描述想要的東西
```
# ❌ 可能反效果
Negative: "no beautiful eyes" → 模型可能把 "beautiful eyes" 當作正面

# ✅ 正確
Negative: "ugly eyes, deformed eyes"
```

### ❌ 錯誤 4：所有場景用同一個 Negative
```
# ❌ 萬用 negative 套所有場景
# 風景照不需要 "bad hands, extra fingers"
# 產品照不需要 "bad anatomy, deformed face"

# ✅ 根據場景選擇性使用
# 風景照：text, watermark, people, urban elements
# 肖像照：bad anatomy, bad hands, extra fingers, deformed face
# 產品照：people, text, busy background, low quality materials
```

---

## Negative Prompt 決策流程

```
1. 確認平台是否支援 negative prompt
   └─ 不支援 → 在正面 prompt 中使用自然語言否定
   └─ 支援 → 繼續

2. 選擇基礎品質 negative（幾乎必加）
   → "lowres, worst quality, low quality, blurry, watermark"

3. 根據主題加入專用 negative
   → 人物 → 加 body/face negative
   → 產品 → 加 product negative
   → 風景 → 加 nature negative

4. 加入風格排除
   → 要寫實 → 排除 cartoon, anime, painting
   → 要藝術 → 排除 photorealistic, photograph

5. 控制長度
   → SD/FLUX: 20-40 個詞最佳
   → Midjourney --no: 3-5 個詞最佳
   → 自然語言: 2-3 句描述最佳

6. 測試與迭代
   → 先不加 negative 生成一次
   → 觀察問題，針對性添加
   → 逐步微調，不要一次加太多
```
