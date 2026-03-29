# 跨平台 Prompt 對照（Cross-Platform Prompt Comparison）

> 同一場景在不同平台的最佳寫法，展示各平台的語法差異與偏好

---

## Scene 1: 溫馨咖啡廳室內（Cozy Coffee Shop）

### ChatGPT (GPT Image 1.5)
```
Draw a cozy coffee shop interior with warm morning sunlight streaming through large windows.
Wooden tables with steaming cups, potted plants on the windowsill, a barista behind the
counter making a latte. Photorealistic style, warm cinematic color grading.
```
> 💡 ChatGPT 使用自然語言即可，不需關鍵字堆疊

### Midjourney V7
```
cozy coffee shop interior, morning golden light through large windows, wooden tables,
steaming coffee cups, indoor plants, warm atmosphere, barista pouring latte art,
photorealistic --ar 16:9 --v 7 --s 250
```
> 💡 使用逗號分隔關鍵字 + 參數旗標控制比例與風格化程度

### FLUX.2 [max]
```
Interior of a cozy coffee shop bathed in warm morning sunlight streaming through
large glass windows. Wooden furniture with natural grain visible, steaming coffee cups
on tables, potted ferns on windowsills, a barista behind a wooden counter pouring
latte art. Soft bokeh, warm color temperature, photorealistic. 8K, highly detailed.
```
> 💡 FLUX 回應自然語言良好，較長的連貫描述效果比碎片式關鍵字更佳

### Stable Diffusion (SDXL/SD3)
```
Prompt: "Interior of a cozy coffee shop, morning sunlight streaming through large
windows, wooden tables, steaming coffee cups, potted plants, bokeh background,
warm color palette, photorealistic, masterpiece, best quality, 8K UHD"

Negative: "blurry, dark, empty, cold, sterile, cartoon, anime, lowres, bad quality,
watermark, text"
```
> 💡 SD 需要 quality modifier + negative prompt 確保品質

### Ideogram 3.0
```
A photorealistic cozy coffee shop interior with a chalkboard menu reading
"TODAY'S SPECIAL: Caramel Latte $4.50", morning sunlight streaming through
windows, wooden tables with steaming cups, green plants on windowsill
```
> 💡 善用 Ideogram 文字渲染優勢，在場景中加入可讀文字

### Nano Banana Pro (Gemini Imagen)
```
Generate a photorealistic image of a cozy coffee shop interior bathed in
warm morning light. Include details: wooden tables with visible grain,
steaming cups of hot coffee, green potted plants on the windowsill,
and a barista crafting latte art behind a wooden counter.
```
> 💡 Gemini 使用指令式自然語言，可加入 "Include details:" 結構

---

## Scene 2: 奇幻角色肖像（Fantasy Character Portrait）

### ChatGPT (GPT Image 1.5)
```
Create a portrait of a female elven mage in her 30s with silver-white hair and
glowing purple eyes. She wears an ornate midnight-blue robe with silver
constellation patterns. She's casting a spell, with arcane energy swirling
around her raised hand. Dramatic lighting, fantasy illustration style.
```

### Midjourney V7
```
portrait of female elven mage, silver-white hair, glowing purple eyes,
midnight blue robe with silver constellation patterns, casting arcane spell,
swirling magical energy around raised hand, dramatic rim lighting,
fantasy illustration, painterly --ar 3:4 --v 7 --s 200 --c 15
```
> 💡 `--s 200` 提高風格化，`--c 15` 略增隨機性帶來更多想像力

### FLUX.2 [max]
```
Fantasy portrait of a female elven mage in her 30s. She has long silver-white
hair and glowing luminous purple eyes. She wears an ornate midnight-blue robe
embroidered with silver constellation and star patterns. Her right hand is
raised, arcane magical energy swirling around her fingertips in spirals of
purple and silver light. Dramatic rim lighting from behind. Painterly digital
fantasy art style, highly detailed.
```

### Stable Diffusion (SDXL)
```
Prompt: "portrait of female elf mage, silver-white long hair, glowing purple
eyes, ornate midnight blue robe, silver constellation embroidery, casting
spell, arcane energy swirling, dramatic rim lighting, fantasy art, painterly,
masterpiece, best quality, intricate detail"

Negative: "photorealistic, photograph, bad anatomy, deformed face, extra
fingers, ugly, low quality, blurry, modern clothing"

Settings: CFG 7.5, Steps 35, Sampler DPM++ 2M Karras
```

### Ideogram 3.0
```
Fantasy portrait of a female elven mage with silver-white hair and glowing purple
eyes, wearing a midnight-blue robe embroidered with text "ARCANUM STELLARUM" in
silver, casting a spell with swirling purple energy, dramatic lighting
```
> 💡 將文字融入角色設計（在長袍上加入拉丁語銘文）

### Recraft V4 Pro
```
Fantasy character portrait, female elven mage, silver-white hair, glowing
purple eyes, midnight blue robe with constellation pattern, arcane spell
casting effect, dramatic lighting

Style preset: Digital Illustration
Color palette: #0D1B2A, #1B2838, #7B5EA7, #C0C0C0, #E8D5F5
```
> 💡 Recraft 可指定精確色彩和風格預設

---

## Scene 3: 香水瓶商品攝影（Perfume Product Shot）

### ChatGPT (GPT Image 1.5)
```
Create a luxury product photo of an elegant perfume bottle on a reflective
dark surface. The bottle is clear glass with gold accents and a faceted gem-like
cap. Soft studio lighting with a single highlight on the bottle. A few water
droplets on the surface for freshness. Dark moody background with subtle
gradient. Commercial photography quality.
```

### Midjourney V7
```
luxury perfume bottle product photography, clear glass with gold accents,
faceted crystal cap, on dark reflective surface, water droplets, moody
studio lighting, single key light highlight, dark gradient background,
commercial quality, editorial --ar 4:5 --v 7 --s 100
```
> 💡 商品攝影用 `--s 100` 降低風格化，保持乾淨商業感

### FLUX.2 [max]
```
Luxury perfume product photography. An elegant clear glass perfume bottle with
gold metal accents and a faceted crystal cap sits on a dark mirror-like reflective
surface. Tiny water droplets are scattered around the base. Moody studio lighting
with a single soft key light creating a clean highlight along the bottle's edge.
Dark to darker gradient background. Ultra-sharp commercial photography.
```

### Stable Diffusion (SDXL)
```
Prompt: "product photography, luxury perfume bottle, clear glass, gold accents,
faceted crystal cap, dark reflective surface, water droplets, moody studio lighting,
commercial quality, editorial, sharp focus, 8K"

Negative: "blurry, low quality, cheap looking, text, watermark, people, hands"
```

### Leonardo AI
```
Luxury perfume bottle product shot on dark reflective surface,
clear glass with gold accents, faceted crystal cap, water droplets,
moody studio lighting

Preset: Photography / Product
Image Guidance: Depth/Edge (if using reference image)
```

### Adobe Firefly
```
Product photo of luxury glass perfume bottle with gold details, crystal cap,
dark reflective surface, water droplets, professional studio lighting

Style: Photo
Tone: Dramatic
Content Type: Photo
```
> 💡 Firefly 適合商用安全的商品攝影（完整 Content Credentials）

---

## Scene 4: 賽博龐克城市夜景（Cyberpunk Cityscape at Night）

### ChatGPT (GPT Image 1.5)
```
A sprawling cyberpunk cityscape at night, viewed from a rooftop. Massive
holographic advertisements float between buildings. Neon signs in Chinese
and Japanese characters illuminate rain-slicked streets far below. Flying
vehicles with light trails weave between towers. Dense smog and light
pollution create a hazy atmosphere. Blade Runner meets Ghost in the Shell
aesthetic. Cinematic wide shot with dramatic depth.
```

### Midjourney V7
```
cyberpunk cityscape night, rooftop POV, massive holographic ads between
towers, neon signs CJK characters, rain-slicked streets below, flying
vehicles light trails, dense smog, neon glow, Blade Runner aesthetic,
cinematic wide shot, dramatic depth --ar 21:9 --v 7 --s 300 --c 20
```
> 💡 `--ar 21:9` 電影寬銀幕比例，`--s 300` 高風格化，`--c 20` 增加驚喜感

### FLUX.2 [max]
```
Cyberpunk cityscape at night, viewed from a rain-soaked rooftop. The city
stretches infinitely with towers covered in massive holographic advertisements
and neon signs displaying Chinese and Japanese characters. Below, rain-slicked
streets glow with reflected neon. Flying vehicles leave light trails weaving
between buildings. Dense smog and light pollution create layers of atmospheric
haze. Volumetric neon lighting in cyan, magenta, and amber. Cinematic ultra-wide
composition with extreme depth of field. 8K, highly detailed.
```

### Stable Diffusion (SDXL)
```
Prompt: "cyberpunk city night, rooftop view, massive holographic billboards,
neon signs, rain-soaked streets, flying cars, light trails, volumetric fog,
neon glow, cyan magenta amber neon, cinematic, dramatic, masterpiece, 8K,
concept art"

Negative: "daylight, sunny, clean, modern realistic, simple, empty,
low quality, blurry"

Settings: CFG 8, Steps 40, Sampler DPM++ 2M Karras
```

### Grok Aurora
```
A cyberpunk cityscape at night from a rooftop perspective. Towering
skyscrapers covered in holographic ads and neon signs in Asian characters.
Rain-slicked streets far below. Flying vehicles with light trails.
Dense neon-lit fog. Cinematic wide shot composition. Blade Runner aesthetic.
```
> 💡 Grok Aurora 使用自然語言描述，支援電影風格參考

### Luma Photon
```
Generate a cinematic cyberpunk cityscape at night, rooftop point of view,
neon holographic advertisements between massive towers, rain-soaked streets
with glowing reflections, flying vehicles, atmospheric haze, Blade Runner
inspired aesthetic, dramatic wide composition
```

---

## Scene 5: 麵包店 Logo 設計（Bakery Logo Design）

### ChatGPT (GPT Image 1.5)
```
Design a clean minimalist logo for a bakery called "Golden Crust". The logo
should feature a stylized wheat sheaf forming a crown shape above the text.
Color scheme: warm gold (#D4A24C) and dark brown (#3E2723). The text "Golden
Crust" in elegant serif font below the icon. "Est. 2024" in small text
underneath. White background. Vector-style clean lines.
```

### Midjourney V7
```
minimalist logo design, bakery "Golden Crust", stylized wheat sheaf crown
icon, warm gold and dark brown colors, elegant serif typography, "Est. 2024",
white background, vector style, clean lines, professional brand identity
--ar 1:1 --v 7 --s 50
```
> 💡 Logo 設計用 `--s 50` 或更低，保持極簡乾淨

### Ideogram 3.0
```
Clean minimalist bakery logo on white background. A stylized golden wheat
sheaf forming a crown shape. Below it, elegant serif text reading "Golden
Crust" in dark brown. Small text "Est. 2024" underneath. Colors: warm gold
and dark brown. Vector-style clean flat design.
```
> 💡 Ideogram 是 Logo 文字渲染的最佳選擇——文字幾乎 100% 正確

### Recraft V4 Pro
```
Bakery logo: wheat sheaf crown icon + "Golden Crust" serif text +
"Est. 2024" subtext

Style: Vector Illustration
Output Format: SVG
Color Palette: #D4A24C, #3E2723, #FFFFFF
```
> 💡 Recraft 是唯一能輸出真正 SVG 向量格式的平台——Logo 設計首選

### FLUX.2 [pro]
```
Minimalist bakery logo design on pure white background. A stylized wheat
sheaf arranged into a crown shape, rendered in warm gold color. Below it,
the text "Golden Crust" in an elegant serif typeface in dark brown.
Smaller text "Est. 2024" beneath. Clean vector-style flat design with
no gradients or shadows. Professional brand identity.
```

### Adobe Firefly
```
Minimalist bakery logo, wheat sheaf crown icon, text "Golden Crust", warm
gold and dark brown, white background, clean vector style

Content Type: Art
Style: Vector Look / Flat Design
```
> 💡 Firefly Logo 輸出有完整的商用授權保障

---

## 跨平台 Prompt 轉換規則速查表

| 要素 | ChatGPT | Midjourney | SD/FLUX | Ideogram | Recraft |
|------|---------|------------|---------|----------|---------|
| **語法** | 自然句子 | 逗號分隔 + 參數 | 逗號分隔 + Negative | 自然句子 | 簡潔描述 + 預設 |
| **比例** | 系統自動/可指定 | `--ar 16:9` | Width x Height | 下拉選單 | 下拉選單 |
| **品質控制** | 自動 | `--q 2`, `--s N` | `masterpiece, best quality` + CFG | 自動 | 自動 |
| **風格化** | 自然描述或「以…風格」 | `--s 0-1000` | LoRA/Checkpoint | Style presets | Style presets |
| **否定要素** | 「不要…」 | `--no` 參數 | Negative prompt | 不支援 | 不支援 |
| **文字渲染** | 直接寫 | 直接寫（V7 改善） | 通常很差 | **最強** | 良好（支援 SVG） |
| **顏色控制** | 自然描述 | 自然描述 | 自然描述 | 自然描述 | **精確 Hex 指定** |
| **角色一致** | 多輪對話 | `--cref` | LoRA / IP-Adapter | 不支援 | 不支援 |
| **風格參考** | 上傳參考圖 | `--sref` | img2img / ControlNet | 不支援 | Style Transfer |

---

## 轉換最佳實踐

1. **ChatGPT → Midjourney**: 將敘述句拆成逗號分隔關鍵字，移除 "please"/"create" 等指令詞，添加 `--ar`, `--v`, `--s` 參數
2. **Midjourney → SD/FLUX**: 移除 `--` 參數，添加 quality modifier 和 negative prompt
3. **任何平台 → Ideogram**: 在場景中策略性加入可讀文字元素
4. **任何平台 → Recraft**: 簡化描述，指定 style preset 和精確色碼
5. **SD → ChatGPT**: 移除 quality modifier 和 negative prompt，改寫為完整自然語言句子
