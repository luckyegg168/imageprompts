# 中國 AI 圖像生成 Prompt 撰寫指南

> 本指南涵蓋中國主流 AI 圖像生成平台的 prompt 撰寫技巧、通用模板、跨平台對照，以及中文文字渲染的專項指南。

---

## 通用 Prompt 黃金公式

```
[主體描述] + [外觀/細節] + [場景/背景] + [構圖/鏡頭] + [光線] + [風格/媒介] + [品質修飾]
```

### 中文平台特點

- **中文平台普遍支援中文 prompt**（Seedream、通義萬相、CogView 原生中文理解最強）
- 部分平台仍建議以英文為主、中文為輔，尤其寫實風格
- Kolors 建議 **中英混合**：中文描述場景，英文加入品質修飾詞
- Seedream / 即夢 AI 可全中文，自然語言效果好

---

## Prompt 結構模板

### 模板 A：寫實攝影風格

```
一位 [年齡/性別] 的 [職業/身份]，穿著 [服裝描述]，在 [場景] 中 [動作/姿勢]。
[光線描述]，[鏡頭感]，[攝影風格]。
```

範例：

```
一位 25 歲的女性建築師，穿著簡約白色襯衫和深藍色西裝外套，
站在現代玻璃建築前翻看圖紙。黃金時段暖光，淺景深虛化背景，
雜誌人像攝影風格，8K 高清。
```

### 模板 B：中國風水墨

```
[傳統元素/場景描述]，[季節/時間]，[意境氛圍]。
水墨畫風格，[技法描述]，留白構圖。
```

範例：

```
遠山雲霧繚繞，古松倚崖而生，山腳溪流旁一座石拱小橋，
春日清晨，空靈悠遠。水墨畫風格，濃淡乾濕皆備，大面積留白。
```

### 模板 C：商業設計

```
[產品/品牌元素描述]，[背景環境]，[色彩主調]。
[設計風格]，排版乾淨，[用途說明]。
```

範例：

```
一瓶翡翠綠色的精華液，置於白色大理石檯面上，旁邊點綴新鮮綠葉和水珠。
純淨白色背景，柔和漫射光，極簡商業攝影風格，適合電商主圖。
```

### 模板 D：科幻/概念藝術

```
[科幻場景/元素描述]，[時代感/風格]，[光效/氛圍]。
[藝術風格]，高度細節，電影概念藝術。
```

範例：

```
未來都市的空中走廊，密集的霓虹燈牌全是中文招牌，飛行器穿梭其間。
賽博朋克風格，雨夜氛圍，藍紫色霓虹光暈，電影概念藝術，8K。
```

### 模板 E：帶文字的海報設計

```
一張 [主題/活動] 海報，畫面包含文字「[要渲染的文字]」。
[背景/主視覺描述]，[色彩風格]，[排版要求]，[用途說明]。
```

範例：

```
一張中秋節促銷海報，畫面中央大字「花好月圓」，副標題「中秋特惠全場八折」。
深藍色夜空背景，金色滿月，紅色燈籠點綴，中國傳統節日風格，排版大氣。
```

---

## 中文文字渲染專項指南

> 中文文字渲染是中國平台核心差異化能力，以下為各平台專項技巧。

### 文字渲染平台選擇

| 需求 | 首選 | 備選 |
|------|------|------|
| 精準中文文字（閉源）| Seedream | 通義萬相 |
| 精準中文文字（開源）| CogView4 | Kolors |
| 中英混排 | Seedream > CogView4 | — |
| 複雜長文字 | Seedream | CogView4 |

### Seedream 文字渲染技巧

- 直接在 prompt 中用引號包裹文字：`"花好月圓"`
- 可指定文字位置：`畫面中央`, `頂部`, `底部`
- 支援多行文字：直接描述即可
- 即夢 AI 消費端支援拖曳式文字排版

```
一張新年賀卡，紅色背景金色邊框，中央大字「龍年大吉」，
下方小字「萬事如意 闔家歡樂」，搭配祥雲和金龍紋飾。
```

### CogView4 文字渲染技巧

- 使用 `with_text_rendering=True` 參數啟用文字渲染增強
- 大文字精確度 > 小文字
- 建議：文字內容越重要，prompt 中描述越明確

```python
# CogView4 啟用文字渲染
pipe = CogView4Pipeline.from_pretrained("THUDM/CogView4-6B")
image = pipe(
    prompt='一張海報，標題「科技改變未來」，藍色漸層背景，未來感設計風格',
    with_text_rendering=True,  # 關鍵參數
    guidance_scale=3.5,
).images[0]
```

### Kolors 文字渲染注意

- 短文字 2-4 字效果最佳
- 複雜中文準確度下降明顯（0.1886）
- 建議搭配 ControlNet 做文字引導

---

## 平台專屬 Prompt 風格指南

### Seedream / 即夢 AI

**風格**：自然語言，全中文，對話式

- ✅ 適合：直接描述想要的畫面，不需堆砌關鍵字
- ✅ 支援：`--ar 16:9` 等快捷參數
- ❌ 不支援：negative prompt

```
幫我畫一幅春天的江南水鄉，小橋流水人家，粉色桃花盛開，
遠處有白牆黛瓦的民居，晨霧繚繞，水彩畫風格。
```

### Kolors（本地部署）

**風格**：中英混合，關鍵字+描述，支持 negative prompt

```python
prompt = "中國古風仕女，身著紅色漢服，手持紙傘，standing in bamboo forest, ethereal atmosphere, masterpiece, best quality, 8K"
negative_prompt = "blurry, low quality, deformed, bad anatomy, text, watermark, cropped"
```

### CogView4

**風格**：自然語言中文，支持長 prompt

```
「科技之美」 主題攝影展的宣傳海報，畫面展示一顆發光的水晶球
映射出電路板紋路，背景是深邃的星空。標題文字「科技之美」
以銀色金屬質感呈現。冷色調，未來感設計，高端藝術展風格。
```

### 通義萬相

**風格**：結構化 prompt，支持中文

```
主體：一隻橘色的柴犬
場景：坐在日式庭院的緣側（走廊）上
季節：秋天，院子裡有紅色楓葉
光線：午後暖陽
風格：日系攝影風格，淺景深
品質：高清，細節豐富
```

### Hunyuan DiT

**風格**：中英皆可，Diffusers 標準 prompt 格式

```
一隻穿著古裝的貓咪坐在紫禁城的龍椅上，莊嚴肅穆的表情，
精緻的龍袍刺繡，cinematic lighting, highly detailed, 4K
```

---

## 跨平台同場景 Prompt 對照

### 場景 1：中文書法海報

**Seedream（即夢 AI）**
```
設計一張書法作品展海報，中央是草書「天道酬勤」四個大字，
宣紙質感背景，淡墨暈染效果，底部有展覽資訊小字。
```

**CogView4**
```python
pipe(
    prompt='書法展覽海報，中央草書「天道酬勤」，宣紙質感背景，淡墨暈染，文化藝術展風格',
    with_text_rendering=True,
    guidance_scale=3.5
)
```

**Kolors**
```python
prompt = "Chinese calligraphy poster, center text '天道酬勤' in cursive script, rice paper texture background, ink wash effect, cultural exhibition style, masterpiece, 8K"
negative = "blurry, low quality, bad text, watermark"
```

**通義萬相 API**
```json
{
  "prompt": "一張書法作品展海報，中央位置是草書寫的「天道酬勤」四字，背景為宣紙質感，有淡墨暈染效果，整體呈現中國傳統文化藝術展的高端感"
}
```

---

### 場景 2：賽博朋克中國城

**Seedream**
```
未來上海外灘的賽博朋克夜景，東方明珠被霓虹燈覆蓋，
天空中有全息投影廣告漂浮，中文霓虹招牌林立，雨後地面反光，
藍紫色調為主，電影般的寬銀幕構圖。
```

**CogView4**
```
未來賽博朋克風格的上海外灘夜景，東方明珠被霓虹改造，街道兩側「火鍋大王」「接骨丹」等中文霓虹招牌，天空中漂浮全息投影廣告，雨後積水地面倒映霓虹光，藍紫色調，電影級畫質
```

**Kolors**
```python
prompt = "Cyberpunk Shanghai Bund at night, Oriental Pearl Tower covered in neon lights, Chinese neon signs on streets, holographic ads floating in sky, wet ground reflections, blue-purple color scheme, cinematic composition, masterpiece, 8K"
negative = "blurry, low quality, daytime, cartoon"
```

---

### 場景 3：電商產品攝影

**Seedream**
```
一瓶護膚精華液的電商主圖，磨砂玻璃瓶身，淡金色液體，
置於白色大理石檯面上，旁邊點綴幾片新鮮玫瑰花瓣和水滴。
柔和的漫射光，純淨白色背景，高端護膚品風格。
```

**CogView4**
```
護膚品商業攝影，一瓶標籤寫著「煥顏精華」的精華液，磨砂玻璃瓶身，淡金色液體，白色大理石檯面，新鮮玫瑰花瓣點綴，漫射柔光，白色背景，電商主圖風格
```

**通義萬相**
```json
{
  "prompt": "一瓶高端護膚精華液的電商產品攝影，磨砂玻璃瓶身，淡金色液體，白色大理石檯面，新鮮玫瑰花瓣和水珠點綴，專業棚拍柔光，純白背景",
  "size": "1024*1024"
}
```

---

### 場景 4：古風人像

**Seedream**
```
一位身著漢代曲裾深衣的年輕女子，長髮挽成典雅髮髻，
佩戴玉簪珠釵。站在桃花林中，花瓣紛飛，春風拂面。
中國古典人像攝影風格，淺景深，唯美意境。
```

**Kolors**
```python
prompt = "ancient Chinese woman in Han dynasty Quju Shenyi dress, elegant hair bun with jade hairpin, standing in peach blossom forest, petals flying, spring breeze, Chinese classical portrait style, shallow depth of field, ethereal mood, masterpiece, 8K"
negative = "modern clothing, glasses, tattoo, deformed, low quality"
```

**Hunyuan**
```
一位身著漢代曲裾深衣的古典美人，挽髮佩玉簪，立於桃花林中，
花瓣紛飛如雨，春風輕拂長袖。唯美古風人像攝影，cinematic lighting,
shallow depth of field, highly detailed
```

---

### 場景 5：品牌 Logo 設計

**Seedream**
```
為一家名為「雲端茶舍」的茶飲品牌設計 Logo。
圓形設計，包含一片茶葉和雲朵元素，品牌名「雲端茶舍」
以現代書法字體呈現。配色為墨綠和白色，簡潔大方。
```

**CogView4**
```python
pipe(
    prompt='茶飲品牌 Logo 設計，圓形，品牌名「雲端茶舍」以書法字體呈現，包含茶葉和雲朵元素，墨綠配白色，簡潔現代中國風',
    with_text_rendering=True,
    guidance_scale=3.5
)
```

**通義萬相**
```json
{
  "prompt": "一個茶飲品牌的 Logo 設計，品牌名「雲端茶舍」，圓形設計，融合茶葉和雲朵元素，現代書法字體風格，墨綠色和白色配色，簡潔大方，白色背景",
  "size": "1024*1024"
}
```

---

## Negative Prompt 指南

### 支援 Negative Prompt 的平台

| 平台 | 支援 | 使用方式 |
|------|------|---------|
| Seedream | ❌ 不支援 | 在正面 prompt 中描述不要的元素 |
| Kolors | ✅ | `negative_prompt` 參數 |
| CogView4 | ✅ | `negative_prompt` 參數 |
| 通義萬相 | ✅ | API `negative_prompt` 欄位 |
| Hunyuan | ✅ | `negative_prompt` 參數 |

### 通用 Negative Prompt 模板

```
# 基礎品質排除（適用所有場景）
blurry, low quality, low resolution, pixelated, jpeg artifacts,
worst quality, normal quality, watermark, signature, text, logo

# 人物場景追加
deformed, disfigured, bad anatomy, bad hands, extra fingers,
missing fingers, extra limbs, fused fingers, bad proportions,
ugly, duplicate, morbid, mutilated

# 設計/商業場景追加
cluttered, busy background, messy composition, overexposed,
underexposed, color banding, grain, noise, out of focus

# 中文/亞洲人像場景追加
unnatural skin tone, overly whitened skin, plastic look,
unrealistic eye color, western features when Asian requested
```

### 對應中文版 Negative Prompt

部分平台支援中文 negative prompt：

```
模糊, 低品質, 畸形, 殘缺, 水印, 文字, 多餘手指, 比例失調,
低解析度, 過曝, 欠曝, 噪點, 失焦, 裁切不當
```

---

## 品質修飾詞速查表

### 高品質通用修飾

| 中文 | 英文 | 適用場景 |
|------|------|---------|
| 高清 | high resolution, HD, 4K, 8K | 通用 |
| 細節豐富 | highly detailed, intricate details | 通用 |
| 精緻 | exquisite, refined, delicate | 藝術/設計 |
| 大師級 | masterpiece, masterwork | 通用 |
| 專業級 | professional, award-winning | 攝影/設計 |
| 銳利對焦 | sharp focus, crisp details | 攝影 |

### 光線詞彙

| 中文 | 英文 | 效果 |
|------|------|------|
| 黃金時段 | golden hour | 溫暖日落光 |
| 藍調時分 | blue hour | 冷調黃昏光 |
| 漫射柔光 | soft diffused light | 均勻無陰影 |
| 倫勃朗光 | Rembrandt lighting | 經典人像光 |
| 逆光 | backlit, backlight | 輪廓光效 |
| 霓虹光暈 | neon glow | 賽博朋克 |
| 體積光 | volumetric light, god rays | 仙氣/神聖感 |
| 燭光 | candlelight | 溫暖私密 |

### 構圖/鏡頭

| 中文 | 英文 | 效果 |
|------|------|------|
| 特寫 | close-up, extreme close-up | 微距細節 |
| 全身像 | full body shot | 完整人物 |
| 俯拍 | bird's eye view, top-down | 全局視角 |
| 仰拍 | worm's eye view, low angle | 氣勢感 |
| 淺景深 | shallow depth of field, bokeh | 背景虛化 |
| 三分構圖 | rule of thirds | 經典構圖 |
| 留白 | negative space | 簡約/中國風 |
| 對稱構圖 | symmetrical composition | 建築/設計 |

### 風格/媒介

| 中文 | 英文 | 適用平台 |
|------|------|---------|
| 照片寫實 | photorealistic, hyperrealistic | 全平台 |
| 水墨畫 | Chinese ink painting, ink wash | 全平台，中國風首選 |
| 水彩 | watercolor | 全平台 |
| 油畫 | oil painting | 全平台 |
| 動漫 | anime, manga style | Kolors 最佳 |
| 概念藝術 | concept art, matte painting | 全平台 |
| 工筆畫 | Chinese Gongbi painting | 中國風精細 |
| 像素藝術 | pixel art | Kolors/CogView |
| 等距視角 | isometric | 設計/遊戲 |
| 賽博朋克 | cyberpunk | 全平台 |

---

## 進階技巧

### 1. 風格混合

```
結合水墨畫的留白意境和賽博朋克的霓虹燈光，
古寺山門上覆蓋著全息投影佛經，cyberpunk + 東方禪意融合。
```

### 2. 情緒氛圍詞

| 氛圍 | 關鍵詞 |
|------|--------|
| 寧靜禪意 | peaceful, zen, tranquil, serene, meditative |
| 史詩壯闘 | epic, grand, monumental, awe-inspiring |
| 溫馨懷舊 | nostalgic, warm, cozy, vintage |
| 神秘幽暗 | mysterious, dark, eerie, enigmatic |
| 夢幻童話 | dreamy, fantasy, fairy-tale, whimsical |
| 熱血動感 | dynamic, energetic, intense, action-packed |

### 3. 種子值（Seed）控制

- Kolors / CogView4 / Hunyuan 支援 seed 參數
- 同 seed + 同 prompt = 相同結果（用於迭代微調）
- 微調時固定 seed，只改動 prompt 中的一個元素

### 4. CFG Scale / Guidance Scale 建議

| 平台 | 建議值 | 說明 |
|------|--------|------|
| CogView4 | 3.0-5.0 | 預設 3.5，越高越貼合 prompt |
| Kolors | 5.0-9.0 | 建議 7.5 |
| Hunyuan | 4.0-8.0 | 建議 6.0 |
