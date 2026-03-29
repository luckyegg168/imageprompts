# 設計 / 商業應用 Prompt 範例

> 適用於品牌設計、版面設計、UI/UX、行銷素材等商業用途

---

## 1. Logo Design（Logo 設計）

**Prompt:**
```
Minimalist logo for "Moonrise Bakery", a premium artisan bakery brand, featuring a crescent moon elegantly integrated with a wheat stalk icon, clean geometric lines, warm gold (#C9A96E) and deep charcoal (#2D2D2D) color palette, scalable design on white background, modern yet timeless, professional branding, vector style, flat design
```

**Negative Prompt (SD):**
```
complex, cluttered, photorealistic, 3D, gradients, many colors, text placement error
```

**推薦平台:** Recraft V4 Vector（SVG 輸出）, Ideogram 3.0, Playground v3
**設定建議:** `--ar 1:1` / white background
**技巧:**
- **Recraft V4** 是唯一可輸出可編輯 SVG 向量的平台，Logo 設計首選
- **Ideogram 3.0** 文字渲染最準確，品牌名不容易出錯
- 指定 hex 色碼（如 `#C9A96E`）在 Playground v3 中可精確控制顏色
- Logo 設計要加 `on white background`, `scalable`, `vector style`

---

## 2. Social Media Banner（社群媒體橫幅）

**Prompt:**
```
Professional LinkedIn banner for a tech startup, abstract gradient background transitioning from deep indigo to electric teal, subtle geometric mesh pattern overlay, floating holographic UI elements and glowing data nodes, clean modern sans-serif text reading "NEURAL DYNAMICS — Redefining AI Infrastructure", wide format 1584x396 pixels, corporate yet innovative, tech-forward aesthetic
```

**推薦平台:** Ideogram 3.0, GPT Image 1.5, Recraft V4
**設定建議:** 依平台：LinkedIn `4:1`, Twitter/X `3:1`, Instagram `1:1`
**技巧:**
- **Ideogram 3.0** 和 **Playground v3** 在文字排版上最可靠
- 社群媒體需明確指定尺寸比例
- GPT Image + Responses API 可多輪調整文字位置和大小

---

## 3. Business Card（名片設計）

**Prompt:**
```
Elegant business card design for a luxury real estate agent, front side with name "SOPHIA CHEN" in modern serif font, title "Senior Property Advisor", company logo placeholder, phone and email, back side with subtle topographic map pattern in metallic gold foil on matte black cardstock, minimalist layout, premium feel, rounded corners, 3.5x2 inch standard size, mockup showing both sides at slight angle on marble surface
```

**推薦平台:** Recraft V4 (mockup), Ideogram 3.0 (text), FLUX.2 [pro]
**設定建議:** `--ar 16:9` (展示 mockup)
**技巧:**
- `gold foil`, `embossed`, `letterpress` 等印刷效果詞增添質感
- Recraft V4 原生支援 Mockup 生成功能

---

## 4. Poster Design（海報設計）

**Prompt:**
```
Music festival poster for "AURORA FEST 2026" set in an alpine meadow at night, dramatic northern lights sky in greens and purples, crowd silhouettes at bottom, lineup text: "HEADLINERS: Stellar Drift / Neon Valley / Cloud Empire", date "AUG 15-17, 2026" at bottom, retro psychedelic typography with contemporary layout, vibrant color scheme, concert poster art style, A2 print ready
```

**推薦平台:** Ideogram 3.0（多段文字）, Midjourney V7（視覺美學）, Recraft V4
**設定建議:** `--ar 2:3` (海報直式)
**技巧:**
- 多段文字（標題 + 演出者列表 + 日期）需要 Ideogram 3.0 或 Playground v3
- Midjourney 視覺效果最佳但文字渲染較弱，建議先用 MJ 生成圖像再用其他工具加文字
- 加入 `print ready` 暗示高解析度輸出

---

## 5. App UI Mockup（App 介面設計）

**Prompt:**
```
High-fidelity mobile app UI mockup for a meditation and wellness app, dark mode interface with deep navy background, soft gradient accent colors in lavender and sage green, home screen showing daily meditation timer with circular progress ring, upcoming sessions list cards with rounded corners, bottom navigation with icons (home, explore, stats, profile), clean sans-serif typography, status bar showing 9:41, displayed on iPhone 16 Pro frame at slight angle, Dribbble quality, modern glassmorphism elements
```

**推薦平台:** GPT Image 1.5, FLUX.2 [pro], Recraft V4
**設定建議:** `--ar 9:16` (手機直式)
**技巧:**
- 加入 `Dribbble quality`, `Behance featured` 暗示高品質 UI 設計
- `glassmorphism`, `neumorphism`, `material design` 指定設計語言
- `status bar showing 9:41` 是 Apple 官方截圖慣例，增添真實感

---

## 6. Icon Set（圖示集）

**Prompt:**
```
Set of 12 consistent line icons for a travel booking app: airplane, hotel bed, car rental, suitcase, passport, camera, map pin, calendar, credit card, star rating, customer support headset, compass, all in a unified 2px stroke weight, rounded corners, deep teal (#0D6D6E) on white background, arranged in a 4x3 grid with equal spacing, minimalist flat style, SVG-ready clean design
```

**推薦平台:** Recraft V4 Vector（SVG 輸出）, GPT Image 1.5
**設定建議:** `--ar 4:3` (grid layout)
**技巧:**
- **Recraft V4** 唯一可直接輸出 SVG 向量，圖示設計最佳選擇
- 強調 `consistent stroke weight`, `unified style` 確保整套風格統一
- 指定 grid 排列方式和數量

---

## 7. Infographic Element（資訊圖表元素）

**Prompt:**
```
Clean infographic elements for a climate change report: a circular progress chart showing "78% Renewable", a horizontal bar comparison of CO2 emissions by sector with labeled segments, a rising temperature line graph from 1950-2025, all in a cohesive color palette of ocean blue, forest green, and warm coral, flat design style with subtle drop shadows, data visualization quality, white background, professional report ready
```

**推薦平台:** GPT Image 1.5, Recraft V4, Ideogram 3.0
**設定建議:** `--ar 16:9` 或 `--ar 4:3`
**技巧:**
- AI 生成的數據圖表通常無法精確對應真實數據，僅適合視覺概念參考
- 使用 ChatGPT 多輪對話可逐步調整數據標籤和數值

---

## 8. Package Design（包裝設計）

**Prompt:**
```
Premium tea packaging design for "SAKURA BLOOM" Japanese green tea, rectangular box with magnetic closure, soft cream base with delicate hand-painted cherry blossom branches in watercolor style, minimalist Japanese typography, company logo "叢" in traditional calligraphy as a subtle emboss, gold foil accents on edges, product mockup showing box at 3/4 angle on wooden surface with loose tea leaves scattered nearby, sophisticated and zen aesthetic, premium organic feel
```

**推薦平台:** FLUX.2 [pro], Midjourney V7, Recraft V4 (mockup)
**設定建議:** `--ar 4:3` 或 `--ar 1:1` (mockup)
**技巧:**
- 包裝設計需要明確的展示角度：`flat lay`, `3/4 angle`, `front view`, `unboxing view`
- 加入材質和印刷工藝詞：`matte lamination`, `spot UV`, `gold foil`, `embossed`
- Midjourney 的美學品質在包裝設計中特別出色

---

## 9. T-shirt / Merchandise（商品印刷設計）

**Prompt:**
```
T-shirt graphic design of a geometric wolf head formed by angular triangular facets, low-poly crystal style, gradient from midnight blue at top to electric cyan at bottom, placed center-chest on a black t-shirt mockup, the wolf howling at a simplified crescent moon, clean edges suitable for screen printing, DTG-ready, no background elements outside the main graphic, isolated design element visible on flat-lay mockup
```

**推薦平台:** Recraft V4, Midjourney V7, Leonardo AI
**設定建議:** `--ar 1:1` (圖案) 或 `--ar 3:4` (含 T-shirt mockup)
**技巧:**
- T-shirt 設計需要 `isolated design`, `no background`, `transparent background` 以利印刷
- `screen printing ready`, `DTG-ready`, `vector-ready` 暗示印刷限制
- Recraft V4 可輸出 SVG，最適合實際生產使用

---

## 10. Book Cover（書籍封面）

**Prompt:**
```
Book cover design for a psychological thriller novel titled "THE SILENT WITNESS", hardcover format, dark atmospheric scene of a lone figure standing at the end of a dimly lit corridor, distorted mirror reflections on walls, cool desaturated blue-green palette with a single warm light source at the far end, title in large bold condensed sans-serif font at top, author name "ELENA MARSH" at bottom in smaller type, spine visible at left edge, tension and mystery atmosphere, bestseller quality cover design
```

**推薦平台:** Ideogram 3.0（標題文字）, Midjourney V7（氛圍）, FLUX.2 [pro]
**設定建議:** `--ar 2:3` (標準書籍比例)
**技巧:**
- 書籍封面文字佈局需要 Ideogram 3.0 或 Playground v3
- 常見分工：用 Midjourney 生成背景圖 → 後期加文字
- 指定書籍類型（thriller, romance, fantasy, non-fiction）會影響視覺風格

---

## 11. Real Estate Flyer（房地產傳單）

**Prompt:**
```
Modern real estate listing flyer for a luxury penthouse, clean layout with large hero image of a stunning rooftop terrace at sunset, headline "SKYLINE RESIDENCES — Unit 42A", key details: "3 BED | 2.5 BATH | 2,800 SQ FT | $2.4M", three smaller interior photos strip below main image, agent photo placeholder circle at bottom left, contact info and QR code area at bottom right, modern sans-serif typography, white and navy color scheme with gold accents, professional property marketing material
```

**推薦平台:** Ideogram 3.0, GPT Image 1.5, Recraft V4
**設定建議:** `--ar 3:4` (A4 傳單)
**技巧:**
- 房地產素材需要精確的文字和數字，Ideogram 3.0 表現最佳
- ChatGPT 可用對話式逐步調整佈局和文字內容

---

## 12. Wedding Invitation（婚禮邀請函）

**Prompt:**
```
Elegant wedding invitation card design, cream textured paper background with subtle linen pattern, delicate botanical illustration border of olive branches and eucalyptus in sage green watercolor, centered text reading "Together with their families / JAMES & OLIVIA / request the pleasure of your company / Saturday, the fifteenth of June / Two Thousand and Twenty-Six / at five o'clock in the evening / The Grand Conservatory, Napa Valley", modern calligraphy script for names, clean serif for details, RSVP information at bottom, A5 portrait format, romantic and refined
```

**推薦平台:** Ideogram 3.0（多段文字最精確）, Recraft V4, Playground v3
**設定建議:** `--ar 5:7` (A5 邀請函)
**技巧:**
- 婚禮邀請函有大量精確文字，**Ideogram 3.0** 是唯一可靠的選擇
- 加入 `calligraphy`, `botanical border`, `textured paper` 提升質感
- 可搭配 Recraft V4 SVG 輸出進行實際印刷

---

## 設計類 Prompt 進階技巧

### 商用安全平台選擇
| 需求 | 推薦 | 原因 |
|------|------|------|
| 需要版權完全清晰 | Adobe Firefly | 訓練資料全為授權內容 |
| 需要向量輸出 | Recraft V4 | 唯一原生 SVG 輸出 |
| 需要精確文字 | Ideogram 3.0 | 文字渲染業界第一 |
| 需要 Brand Kit 整合 | Playground v3 | 支援品牌色彩套件 |
| 大量批次生成 | Leonardo AI (Relaxed) | Premium 無限生成 |

### 設計輸出 Checklist
- [ ] 確認比例適合目標用途（印刷/螢幕/社群）
- [ ] 文字內容無拼寫錯誤（AI 常見問題）
- [ ] 色彩方案適合品牌/目標受眾
- [ ] 解析度足夠（印刷需 300 DPI）
- [ ] 有透明背景版本（如需要）
