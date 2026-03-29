# 藝術 / 插畫風格 Prompt 範例

> 適用於繪畫、插畫、概念藝術等非寫實風格的圖像生成

---

## 1. Oil Painting（油畫風格）

**Prompt:**
```
A grand oil painting of a Venetian canal at golden hour, gondolas reflecting on shimmering water, Baroque architecture lining both sides, warm amber and deep blue palette, visible thick impasto brushstrokes, dramatic chiaroscuro lighting, in the style of classical European masters, museum-quality fine art, ornate gilt frame visible at edges
```

**Negative Prompt (SD/FLUX):**
```
photorealistic, digital art, smooth rendering, flat colors, modern elements, text
```

**推薦平台:** Midjourney V7, FLUX.2 [pro], Recraft V4 Pro
**設定建議:** `--ar 4:3` (Midjourney), `--s 300` 增強藝術感
**技巧:**
- 提及 `impasto`, `visible brushstrokes`, `canvas texture` 能強化油畫質感
- Midjourney 在古典藝術風格上特別出色

---

## 2. Watercolor（水彩風格）

**Prompt:**
```
Delicate watercolor painting of a Japanese cherry blossom branch with scattered petals falling, soft washes of pink and white against a wet-on-wet pale blue sky background, visible paper texture and paint bleeding effects, subtle splatter droplets, loose impressionist brushwork, botanical illustration quality, elegant negative space
```

**Negative Prompt (SD/FLUX):**
```
photorealistic, digital, sharp lines, opaque colors, cartoon, vector, heavy outlines
```

**推薦平台:** Midjourney V7, Recraft V4, FLUX.2 [pro]
**設定建議:** `--ar 3:4` (直式)
**技巧:**
- 水彩關鍵詞：`wet-on-wet`, `paint bleeding`, `paper texture`, `loose wash`
- 強調 `negative space`（留白）是水彩風格的核心特徵

---

## 3. Anime / Manga（動漫風格）

**Prompt:**
```
Anime style illustration of a silver-haired mage girl standing on a floating crystal platform above clouds, wearing a deep purple cloak with glowing rune embroidery, casting a spell with both hands extended, magical energy particles swirling around her, dramatic wind blowing hair and cloak, vibrant sunset sky with multiple moons, detailed anime eyes, cel-shaded, sharp clean lines, light novel key visual quality
```

**Negative Prompt (SD/FLUX):**
```
photorealistic, 3D render, Western cartoon, blurry, bad anatomy, deformed hands, low quality
```

**推薦平台:** Stable Diffusion (with anime LoRA), Leonardo AI, Midjourney V7
**設定建議:** `--ar 2:3` / `--niji 6` (Midjourney Niji 模式)
**技巧:**
- Midjourney 用 `--niji 6` 切換動漫模式效果最佳
- Stable Diffusion 搭配 anime LoRA 模型（如 Anything V5, AnimagineXL）風格最可控
- `cel-shaded`, `sharp outlines`, `anime key visual` 是核心風格詞

---

## 4. Fantasy Concept Art（奇幻概念藝術）

**Prompt:**
```
Epic concept art of an ancient elven city built into a colossal tree trunk miles tall, bioluminescent plants glowing in blues and greens along spiral walkways, waterfalls cascading from massive branches into misty depths below, flying creatures carrying cargo between platforms, warm lantern light contrasting with cool forest ambiance, matte painting style, highly detailed environment design, cinematic wide shot, fantasy worldbuilding
```

**Negative Prompt (SD/FLUX):**
```
cartoon, low detail, flat, simple, modern buildings, text, watermark, blurry
```

**推薦平台:** FLUX.2 [max], Midjourney V7, Recraft V4 Pro
**設定建議:** `--ar 16:9` (Midjourney) / 寬景
**技巧:**
- 概念藝術需要豐富的世界觀描述（文明、生態、光源）
- `matte painting style` 和 `concept art by [studio name]` 有效提升品質
- FLUX.2 [max] 在大場景細節上表現最強

---

## 5. Sci-fi Concept Art（科幻概念藝術）

**Prompt:**
```
Massive space station orbiting a gas giant planet, industrial megastructure with visible docking bays and traffic of small spacecraft, solar panels extending for kilometers, lens flare from distant star, nebula visible in background with deep purples and oranges, hard sci-fi aesthetic, utilitarian design with visible pipes and scaffolding, concept art for AAA video game, cinematic composition, volumetric lighting through station corridors
```

**Negative Prompt (SD/FLUX):**
```
cartoon, Star Wars style, fantasy elements, low detail, blurry, text, watermark
```

**推薦平台:** FLUX.2 [max], Midjourney V7, GPT Image 1.5
**設定建議:** `--ar 21:9` (ultra-wide) 或 `--ar 16:9`
**技巧:**
- 科幻場景關鍵：`hard sci-fi`, `utilitarian design`, `volumetric lighting`
- 加入 `for AAA video game` 或 `film production` 可提升整體品質等級

---

## 6. Pixel Art（像素藝術）

**Prompt:**
```
16-bit pixel art of a cozy fantasy tavern interior, wooden bar counter with various potions and mugs, a fireplace with warm glow, adventurer characters sitting at tables, cat sleeping near the fire, cobblestone floor, detailed but limited color palette of 32 colors, retro RPG game style, crisp pixel edges, no anti-aliasing, top-down isometric view, nostalgic SNES era aesthetic
```

**Negative Prompt (SD/FLUX):**
```
smooth, high resolution, photorealistic, blurry, anti-aliased, 3D, modern, gradients
```

**推薦平台:** Midjourney V7, Stable Diffusion (pixel art LoRA), Leonardo AI
**設定建議:** `--ar 1:1` / 512×512 低解析度
**技巧:**
- 指定位元數（8-bit, 16-bit, 32-bit）控制像素細膩度
- `no anti-aliasing` 和 `crisp pixel edges` 是保持像素風格的關鍵
- Stable Diffusion 有專門的 pixel art 模型最適合

---

## 7. 水墨畫 / 東方繪畫（Ink Wash Painting）

**Prompt:**
```
Traditional Chinese ink wash painting (sumi-e) of misty mountains with layered peaks fading into distance, a lone scholar standing on a cliff overlooking a vast gorge, a gnarled pine tree extending over the precipice, delicate bamboo in foreground, empty space representing clouds and mist, executed with masterful single-stroke brushwork, varying ink density from deep black to pale grey wash, on rice paper texture, Song Dynasty landscape style, meditative atmosphere, traditional seal stamp in corner
```

**Negative Prompt (SD/FLUX):**
```
colorful, digital art, photorealistic, Western painting, modern elements, thick paint, cartoon
```

**推薦平台:** Midjourney V7, FLUX.2 [pro], Recraft V4
**設定建議:** `--ar 2:3` (直式卷軸) 或 `--ar 3:4`
**技巧:**
- 水墨關鍵：`ink wash`, `sumi-e`, `varying ink density`, `rice paper texture`
- 留白（negative space）是中國水墨畫的靈魂
- ChatGPT 可用中文「畫一幅宋代山水水墨畫」直接溝通

---

## 8. Art Nouveau / Art Deco（新藝術/裝飾藝術）

**Prompt:**
```
Art Nouveau illustration of a woman surrounded by flowing organic vines and lilies, sinuous curved lines forming an ornamental border, muted gold, sage green, and dusty rose color palette, decorative hair flowing into floral motifs, elegant hand-lettering reading "La Belle Époque" at top, inspired by Alphonse Mucha poster design, lithographic print texture, symmetrical composition within ornate frame
```

**Negative Prompt (SD/FLUX):**
```
photorealistic, modern, minimalist, harsh lines, neon colors, 3D render, cartoon
```

**推薦平台:** Ideogram 3.0（文字渲染）, Recraft V4（向量風格）, Midjourney V7
**設定建議:** `--ar 2:3` (poster format)
**技巧:**
- Art Nouveau 核心：`sinuous curves`, `organic forms`, `ornamental border`
- Art Deco 核心：`geometric patterns`, `symmetry`, `metallic gold`, `sharp angles`
- **Ideogram 3.0** 在有文字的海報設計上表現最佳
- Recraft V4 可輸出 SVG 向量檔案，適合實際印刷使用

---

## 9. Surrealism（超現實主義）

**Prompt:**
```
Surrealist painting of a vast desert where giant clocks melt and drape over abstract geometric structures, a door frame standing alone opening into an underwater ocean scene, fish swimming through the sky between floating staircases that lead nowhere, impossible shadows cast in wrong directions, dreamlike haze, muted earth tones with splashes of vivid turquoise, inspired by metaphysical art traditions, thought-provoking, gallery exhibition quality
```

**Negative Prompt (SD/FLUX):**
```
realistic, logical, normal physics, cartoon, anime, text, watermark, simple, flat
```

**推薦平台:** Midjourney V7, FLUX.2 [max], Recraft V4 Pro
**設定建議:** `--ar 4:3` 或 `--ar 1:1`
**技巧:**
- 超現實關鍵：矛盾組合、不可能的物理、夢境邏輯
- Midjourney 的 `--c 30-60` (chaos) 可增加意外創意元素
- 不要過度描述——留一些空間讓 AI 自由發揮反而效果更好

---

## 10. Abstract Art（抽象藝術）

**Prompt:**
```
Large-scale abstract expressionist painting, bold sweeping gestures of cobalt blue and cadmium red on a white canvas, dripping paint creating organic vertical lines, areas of thick impasto texture alongside transparent glazes, dynamic tension between structured geometric blocks and chaotic splatter, emotional intensity, action painting technique, raw and visceral, contemporary art gallery piece, 4K detailed texture
```

**Negative Prompt (SD/FLUX):**
```
representational, figurative, photographic, cartoon, text, logo, symmetrical, neat
```

**推薦平台:** Midjourney V7, FLUX.2 [pro], Recraft V4
**設定建議:** `--ar 1:1` 或 `--ar 4:3`
**技巧:**
- 抽象藝術需要描述技法（impasto, dripping, glazing）而非主題
- 色彩描述用顏料名稱（cadmium red, cobalt blue, titanium white）更有質感

---

## 11. Comic Book Art（漫畫風格）

**Prompt:**
```
Dynamic comic book panel of a superhero landing with a powerful impact, cracking the ground beneath, cape billowing dramatically, speed lines radiating outward, bold black ink outlines with cross-hatching for shadows, vibrant four-color process palette (CMYK dots visible), halftone shading effect, dramatic low angle perspective, action-packed composition, classic American comic book art style, speech bubble reading "ENOUGH!"
```

**Negative Prompt (SD/FLUX):**
```
photorealistic, 3D render, anime, soft lines, muted colors, watercolor, blurry
```

**推薦平台:** Ideogram 3.0（文字氣泡）, Midjourney V7, Leonardo AI
**設定建議:** `--ar 2:3` (漫畫頁面) 或 `--ar 1:1` (單格)
**技巧:**
- **Ideogram 3.0** 對漫畫文字氣泡渲染最準確
- `halftone`, `cross-hatching`, `ben-day dots` 是經典漫畫視覺元素
- `speed lines` 和 `impact effects` 增添動態感

---

## 12. Studio Ghibli / Animated Film（吉卜力/動畫電影風格）

**Prompt:**
```
A little girl in a straw hat walking through a lush enchanted forest with enormous ancient trees covered in soft moss, tiny glowing spirit creatures peeking from behind mushrooms and ferns, dappled sunlight filtering through the canopy creating pools of warm light, puffy white clouds visible through gaps in trees, gentle summer breeze with floating dandelion seeds, hand-painted animation style with visible brush texture, warm pastoral color palette, innocent wonder atmosphere, whimsical and magical, anime film key frame quality
```

**Negative Prompt (SD/FLUX):**
```
photorealistic, dark, scary, horror, violent, 3D render, CGI, low quality, text
```

**推薦平台:** Midjourney V7 (`--niji 6`), Stable Diffusion (Ghibli LoRA), Leonardo AI
**設定建議:** `--ar 16:9` (寬銀幕) `--niji 6` (Midjourney)
**技巧:**
- 吉卜力風格核心：自然環境、童真、溫暖光線、夢幻生物
- `hand-painted animation`, `visible brush texture`, `pastoral` 是關鍵詞
- 避免直接提及 "Studio Ghibli"，改用風格描述詞來達成類似效果
- Stable Diffusion 有專門的 Ghibli 風格 LoRA 模型可精確控制

---

## 藝術風格 Prompt 進階技巧

### 關鍵詞組合策略
```
[Art Medium] + [Art Movement/Period] + [Subject] + [Color Palette] + [Texture] + [Mood]
```

### 常見錯誤
| 錯誤 | 修正 |
|------|------|
| 混合衝突風格（如 watercolor + sharp vector lines） | 選定一種主要媒材 |
| 過多品質修飾詞掩蓋風格 | 藝術風格以風格詞為優先，品質詞 1-2 個即可 |
| 用攝影術語描述繪畫 | 繪畫用 brushwork, composition；攝影用 lens, aperture |
| Midjourney 不用 --niji 就嘗試動漫風格 | 動漫/卡通務必切換 `--niji 6` |
