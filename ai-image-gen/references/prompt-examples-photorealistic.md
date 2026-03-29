# 寫實攝影風格 Prompt 範例

> 適用於需要攝影級真實感的圖像生成場景

---

## 1. Editorial Portrait（時尚人像）

**Prompt:**
```
A 25-year-old East Asian woman with shoulder-length black hair, wearing an oversized cream linen blazer and minimal gold jewelry, looking directly at the camera with a confident expression, standing in front of a sunlit concrete wall, medium shot, 85mm f/1.8, Rembrandt lighting mixed with natural window light, shot on Fujifilm GFX 100S, editorial fashion photograph, soft warm tones, highly detailed skin texture
```

**Negative Prompt (SD/FLUX):**
```
blurry, overexposed, bad hands, extra fingers, plastic skin, doll-like, watermark, text, deformed face
```

**推薦平台:** FLUX.2 [pro/max], Recraft V4 Pro, Midjourney V7
**設定建議:** `--ar 2:3` (Midjourney) / 832×1216 (SD) / portrait orientation
**技巧:**
- Midjourney: 加 `--s 100` 保持自然，避免過度風格化
- ChatGPT: 可用中文「拍一張時尚雜誌封面風的年輕女性肖像照」，GPT 會自動生成適當的攝影風格
- FLUX: 自然語言效果最好，不需堆砌修飾詞

---

## 2. Street Photography（街頭攝影）

**Prompt:**
```
Candid street photography of an elderly man in a navy blue beret reading a newspaper at a Parisian café terrace, morning light, slight motion blur of passing pedestrians, shot on Leica M11 with 35mm Summilux, documentary style, natural colors, film grain, shallow depth of field with bokeh of city lights
```

**Negative Prompt (SD/FLUX):**
```
posed, studio lighting, perfect skin, HDR, oversaturated, cartoon, illustration
```

**推薦平台:** Midjourney V7, FLUX.2 [pro], GPT Image 1.5
**設定建議:** `--ar 3:2` (Midjourney) / 1216×832 (SD)
**技巧:**
- 指定真實相機品牌（Leica, Fujifilm X100V）能大幅影響出圖質感
- 加入 `candid` 和 `documentary style` 避免人物看起來太刻意

---

## 3. Epic Landscape（史詩風景）

**Prompt:**
```
Breathtaking aerial view of Norwegian fjords at sunrise, calm turquoise water reflecting snow-capped mountains, tiny fishing village visible below, low-hanging clouds weaving through peaks, shot with DJI Mavic 3 drone, golden hour, vivid natural colors, National Geographic quality, panoramic, incredibly sharp, 8K resolution
```

**Negative Prompt (SD/FLUX):**
```
oversaturated, HDR look, artificial, cartoon, text, watermark, fog covering everything
```

**推薦平台:** FLUX.2 [max], Midjourney V7, Nano Banana Pro
**設定建議:** `--ar 16:9` 或 `--ar 21:9` (Midjourney) / panoramic
**技巧:**
- 風景照在 Midjourney 中加 `--s 200-350` 可增強美學效果
- Nano Banana Pro 可搭配 Search Grounding 加入真實地理特徵

---

## 4. Product Photography（商品攝影）

**Prompt:**
```
Premium skincare bottle with frosted glass texture and rose gold cap, placed on a smooth white marble surface, surrounded by fresh peony petals and morning dew drops, clean minimalist background with soft gradient, 45-degree angle shot, studio softbox lighting with subtle rim light, commercial product photography, luxury brand aesthetic, crisp focus, 4K
```

**Negative Prompt (SD/FLUX):**
```
messy, cluttered, cheap-looking, blurry label, distorted glass, multiple products, text, watermark
```

**推薦平台:** FLUX.2 [pro], Adobe Firefly (Object Composite API), Recraft V4
**設定建議:** `--ar 1:1` 或 `--ar 4:5` (Instagram 友善)
**技巧:**
- Adobe Firefly 的 Object Composite API 專為產品合成設計，可將實物照片合成到場景中
- 產品攝影特別注重反射和材質，prompt 中要詳細描述材質（frosted glass, matte finish 等）

---

## 5. Food Photography（美食攝影）

**Prompt:**
```
A steaming bowl of authentic Japanese tonkotsu ramen with chashu pork, soft-boiled egg cut in half showing molten yolk, nori, green onions, and sesame seeds, placed on a dark wooden table with chopsticks beside it, overhead angle, shallow depth of field, warm natural light from a nearby window, food photography, appetizing, sharp details on ingredients, warm color grading
```

**Negative Prompt (SD/FLUX):**
```
unappetizing, cold-looking, blurry food, artificial colors, plastic-looking food, empty bowl, messy spill
```

**推薦平台:** GPT Image 1.5, FLUX.2 [pro], Midjourney V7
**設定建議:** `--ar 1:1` (overhead) 或 `--ar 4:5`
**技巧:**
- 美食照中的光線描述至關重要：`warm natural light`, `window-side lighting`
- 加上 `appetizing` 和 `steaming` 細節增強吸引力
- ChatGPT 可直接要求「幫我拍一張日式拉麵的美食照」，對話式調整效果很好

---

## 6. Automotive Photography（汽車攝影）

**Prompt:**
```
A midnight blue Porsche 911 GT3 RS parked on a wet mountain road after rain, dramatic mountain backdrop with low clouds, car reflections on wet asphalt, late afternoon golden light creating long shadows, three-quarter front angle, shot with Canon EOS R5 and 24-70mm f/2.8 lens, automotive photography, dynamic feel, hyperdetailed paint reflections, cinematic
```

**Negative Prompt (SD/FLUX):**
```
deformed car, wrong proportions, floating car, blurry, bad reflections, toy car, logo error
```

**推薦平台:** FLUX.2 [max], Midjourney V7, Recraft V4 Pro
**設定建議:** `--ar 16:9` / landscape
**技巧:**
- 汽車品牌和型號很容易生成錯誤，FLUX 和 Midjourney 在知名車款上表現較好
- 加入 `wet road reflections` 和 `paint reflections` 大幅提升寫實感

---

## 7. Real Estate Interior（室內空間）

**Prompt:**
```
Modern Scandinavian living room with floor-to-ceiling windows overlooking a city skyline, white oak flooring, large beige sectional sofa with textured throw pillows, a round marble coffee table, indoor plants in ceramic pots, warm ambient lighting from pendant lamps, clean and airy atmosphere, wide-angle shot at 16mm, interior design photography, Architectural Digest style, neutral warm palette, 8K
```

**Negative Prompt (SD/FLUX):**
```
cluttered, messy, outdated furniture, poor lighting, distorted perspective, fisheye distortion
```

**推薦平台:** FLUX.2 [pro], Midjourney V7, GPT Image 1.5
**設定建議:** `--ar 16:9` 或 `--ar 3:2`
**技巧:**
- 室內攝影務必指定鏡頭焦距（14-24mm 廣角）以控制透視感
- 指定設計風格（Scandinavian, Industrial, Japandi）比堆砌家具描述更有效

---

## 8. Sports / Action（運動動態）

**Prompt:**
```
Professional basketball player mid-air during a powerful slam dunk, sweat droplets frozen in motion, packed arena with blurred cheering crowd in background, dramatic overhead arena lights creating rim lighting on athlete, high-speed photography, Canon EOS R3 with 70-200mm f/2.8, 1/2000 shutter speed, sports illustrated style, intense expression, sharp focus on athlete, motion blur on ball
```

**Negative Prompt (SD/FLUX):**
```
static pose, blurry athlete, bad anatomy, extra limbs, empty arena, cartoon, illustration
```

**推薦平台:** FLUX.2 [max], Midjourney V7, GPT Image 1.5
**設定建議:** `--ar 3:2` 或 `--ar 2:3` (垂直)
**技巧:**
- 運動照中 `frozen in motion` 和具體快門速度能幫助 AI 理解凍結動態效果
- 人體動態是 AI 最具挑戰性的場景之一，FLUX.2 [max] 在此表現最佳

---

## 9. Wildlife（野生動物）

**Prompt:**
```
A majestic snow leopard perched on a rocky cliff edge in the Himalayas, piercing green-gold eyes staring at viewer, thick spotted fur with snow particles, misty mountain valley far below, early morning cold light, shot with Nikon Z9 and 600mm f/4 telephoto lens, wildlife photography, National Geographic quality, tack-sharp detail on fur, atmospheric depth, shallow DOF on background
```

**Negative Prompt (SD/FLUX):**
```
cartoon, stuffed animal, zoo enclosure, bad anatomy, extra legs, blurry, unnatural pose
```

**推薦平台:** Midjourney V7, FLUX.2 [max], Nano Banana Pro
**設定建議:** `--ar 3:2` / landscape
**技巧:**
- 野生動物需要極長焦鏡頭描述（400mm-600mm）來營造真實感
- 加入具體環境描述（habitat）比單獨描述動物效果更佳

---

## 10. Night / Astrophotography（夜景/星空）

**Prompt:**
```
Milky Way galaxy arching over an ancient stone lighthouse on a remote coastal cliff, star trails visible, calm ocean reflecting starlight below, light painting on lighthouse in warm amber, foreground illuminated by soft lantern glow, long exposure photography, Sony A7S III with Sigma 14mm f/1.8, 25-second exposure, deep night sky with visible nebulae, astrophotography, dramatic, awe-inspiring
```

**Negative Prompt (SD/FLUX):**
```
daylight, bright sky, overexposed stars, light pollution, city lights, blurry stars, noise
```

**推薦平台:** FLUX.2 [max], Midjourney V7, Recraft V4 Pro
**設定建議:** `--ar 16:9` 或 `--ar 3:2`
**技巧:**
- 天文攝影中加入相機設定（長曝光、大光圈、高 ISO）比單純說 `astrophotography` 效果更好
- Midjourney 加 `--s 300` 可讓星空更壯觀
- `light painting` 技法可用來平衡前景與星空的曝光

---

## 通用攝影 Prompt 進階技巧

### 1. 相機 + 鏡頭 = 風格暗示
| 相機/鏡頭 | 暗示的風格 |
|-----------|-----------|
| Hasselblad X2D | 中畫幅高解析度、時尚 |
| Leica M11 | 街拍、紀實 |
| Canon R5 / Sony A1 | 通用高端、運動 |
| Nikon Z9 + 600mm | 野生動物 |
| Fujifilm X100V | 文青、日系色調 |
| DJI Mavic 3 | 航拍 |
| GoPro HERO 12 | 極限運動、水下 |
| iPhone 15 Pro | 手機攝影、寫實日常 |

### 2. 底片色調密碼
| 底片名 | 色彩特性 |
|--------|---------|
| Kodak Portra 400 | 溫暖膚色、自然 |
| Kodak Portra 160 | 更精細粒子、柔和 |
| Kodachrome 64 | 高飽和度、復古經典 |
| Fujifilm Superia 400 | 冷綠色調、日系 |
| Fujifilm Velvia 50 | 超飽和風景 |
| Cinestill 800T | 電影感、鶯尾紅偏色 |
| Ilford HP5 Plus | 黑白、經典粒子感 |

### 3. 輸出品質提升關鍵詞排序
```
sharp focus > crisp details > high resolution > 8K > UHD > highly detailed > masterpiece
```
從左到右重要性遞減，通常 2-3 個即可，避免全部堆砌。
