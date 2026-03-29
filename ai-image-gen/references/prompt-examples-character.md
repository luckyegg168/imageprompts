# 角色 / 人物設計 Prompt 範例

> 適用於遊戲角色、動漫人物、概念設計等角色創作場景

---

## 1. Fantasy RPG Character（奇幻 RPG 角色）

**Prompt:**
```
Full body character design of a female half-elf ranger, athletic build, tanned skin with freckles, long auburn hair in a practical loose braid, pointed ears visible, wearing weathered dark green leather armor with leaf motifs, a reinforced shoulder guard on left side, quiver of arrows on back, holding a recurve bow, knee-high boots with buckles, a feathered cloak clasped with a silver brooch, confident and alert expression, forest background faded out, character concept art, front-facing, neutral pose, clean design suitable for game production
```

**Negative Prompt (SD/FLUX):**
```
blurry, bad anatomy, extra fingers, missing fingers, deformed face, NSFW, overly sexualized, chibi, cartoon
```

**推薦平台:** FLUX.2 [max], Midjourney V7, Leonardo AI (Lucid Origin)
**設定建議:** `--ar 2:3` (全身直式)
**技巧:**
- 角色設計需要非常具體的服裝/裝備描述
- `character concept art`, `front-facing`, `neutral pose` 確保輸出適合遊戲生產
- Midjourney 的 `--cref` 可用參考圖保持角色一致性

---

## 2. Sci-fi Character（科幻角色）

**Prompt:**
```
Character design sheet of a cybernetic bounty hunter, male, mid-30s, half of face replaced with sleek chrome cybernetic implants, one glowing red mechanical eye, short buzzcut with shaved patterns, wearing a futuristic tactical vest with carbon fiber plates over a dark compression bodysuit, holstered plasma pistol on right thigh, left arm is fully mechanical with visible hydraulic joints, combat scars on human portions of skin, urban dystopian color palette of gunmetal grey, matte black, and accent orange warning stripes, standing in a relaxed but deadly ready pose, full body character concept art
```

**Negative Prompt (SD/FLUX):**
```
cartoon, anime, blurry, bad proportions, extra limbs, medieval fantasy elements, bright cheerful colors
```

**推薦平台:** FLUX.2 [max], Midjourney V7, Recraft V4 Pro
**設定建議:** `--ar 2:3` 全身 / `--ar 1:1` 半身
**技巧:**
- 機械/賽博龐克細節越具體越好：`hydraulic joints`, `carbon fiber plates`
- 區分 `human portions` vs `mechanical portions` 幫助 AI 理解生化界線

---

## 3. Anime Character（動漫角色）

**Prompt:**
```
Anime character illustration of a cheerful high school girl with twin-tail cotton candy pink hair, large expressive violet eyes with star-shaped highlights, wearing a modified school uniform: white sailor top with navy blue ribbon, pleated checkered skirt above knees, thigh-high white stockings, red indoor shoes, holding a magical compact mirror that's glowing with sparkles, dynamic three-quarter pose with hair flowing, sakura petals floating around, soft pastel lighting, clean anime cel-shading, detailed eyes with multiple reflections, light novel character sheet quality
```

**Negative Prompt (SD/FLUX):**
```
photorealistic, 3D render, Western cartoon, bad anatomy, ugly, low quality, blurry, deformed
```

**推薦平台:** Stable Diffusion (AnimagineXL LoRA), Midjourney (`--niji 6`), Leonardo AI
**設定建議:** `--ar 2:3` / `--niji 6 --s 150` (Midjourney)
**技巧:**
- Midjourney 務必使用 `--niji 6` 動漫模式
- Stable Diffusion + anime 專用 LoRA 提供最精確的日系動漫風格控制
- `cel-shading`, `star-shaped eye highlights`, `anime key visual` 是核心詞
- 髮色用「food/object + color」描述更準確：`cotton candy pink`, `honey blonde`

---

## 4. Chibi / Cute Character（Q版/可愛角色）

**Prompt:**
```
Adorable chibi character of a tiny wizard cat, 2-3 head body proportion, large round sparkling eyes taking up half the face, wearing an oversized purple wizard hat with gold stars, a tiny blue cape, holding a staff twice its height with a glowing crystal orb on top, fluffy orange tabby fur, stubby little paws, sitting pose with tail curled around, simple clean background with sparkle effects, kawaii style, sticker-ready design with thick outline, flat colors with minimal shading, cute mascot character
```

**Negative Prompt (SD/FLUX):**
```
realistic, detailed anatomy, scary, horror, complex background, thin lines, photorealistic
```

**推薦平台:** Midjourney (`--niji 6`), Leonardo AI, Stable Diffusion
**設定建議:** `--ar 1:1` / `--niji 6` (Midjourney)
**技巧:**
- Chibi 關鍵：`2-3 head body proportion`, `oversized head`, `stubby limbs`
- `sticker-ready`, `thick outline`, `flat colors` 適合貼圖/商品應用
- `kawaii` 是有效的風格觸發詞

---

## 5. Realistic Character Portrait（寫實角色肖像）

**Prompt:**
```
Hyper-realistic digital portrait of a weathered Viking chieftain, male, late 40s, strong jaw with braided red beard decorated with small bone beads, deep-set ice blue eyes with crow's feet wrinkles, a prominent scar running across left cheek through eyebrow, long red hair partially tied back with leather cord, wearing a fur-lined cloak over chainmail, a bronze Mjolnir pendant at neck, expression of weary authority, dramatic side lighting creating deep shadows, dark moody background reminiscent of a great mead hall, portrait crop from chest up, ultra-detailed skin pores and hair strands, cinematic quality
```

**推薦平台:** FLUX.2 [max], Midjourney V7, GPT Image 1.5
**設定建議:** `--ar 3:4` 或 `--ar 2:3`
**技巧:**
- 寫實肖像需要「缺陷」才顯真實：scars, wrinkles, pores, age spots
- 光線描述決定情緒：side lighting = 戲劇性, soft diffused = 溫柔
- FLUX.2 [max] 在皮膚紋理和毛髮細節上表現最佳

---

## 6. Character Turnaround Sheet（角色轉向設定圖）

**Prompt:**
```
Character turnaround reference sheet showing 4 views of the same female knight character: front view, side view (right), back view, and three-quarter view, all on a clean white background with neutral lighting, she wears polished silver plate armor with blue heraldic tabard, helmet tucked under arm in front view, long dark hair in a single braid, same proportions and details in every view, labeled "FRONT", "SIDE", "BACK", "3/4" below each pose, character design reference sheet for animation production, consistent style across all views, blueprint-style grid lines faintly visible
```

**推薦平台:** FLUX.2 [max]（一致性最佳）, Midjourney V7, GPT Image 1.5
**設定建議:** `--ar 16:9` 或 `--ar 2:1` (橫式多視角)
**技巧:**
- 角色轉向圖是 AI 最具挑戰性的任務之一——每個視角的服裝/道具必須一致
- `character turnaround`, `reference sheet`, `model sheet` 是觸發正確格式的關鍵
- FLUX.2 [max] 的多參考圖功能（最多 10 張）最適合保持一致性
- 建議分步驟：先生成正面 → 用 img2img 或 --cref 生成其他視角

---

## 7. Character Expression Sheet（角色表情集）

**Prompt:**
```
Expression sheet of an anime girl character with short messy blue hair and golden eyes, showing 9 different emotions in a 3x3 grid: happy (big smile), angry (furrowed brows, clenched teeth), sad (teary-eyed, downcast), surprised (wide eyes, open mouth), confused (tilted head, question mark), embarrassed (blushing, looking away), determined (fierce gaze, slight smirk), sleeping (peaceful, eyes closed), and laughing (eyes squeezed shut, open mouth), consistent character design in every frame, bust/portrait crop, simple white background for each, clean anime style, character reference quality
```

**推薦平台:** Midjourney (`--niji 6`), FLUX.2 [pro], Stable Diffusion
**設定建議:** `--ar 1:1` / `--niji 6` (Midjourney)
**技巧:**
- 表情集需要 grid 格式描述（3x3, 4x4）
- 列出所有表情名稱幫助 AI 正確分配每個格子
- `consistent character design` 是最重要的約束條件

---

## 8. Creature / Monster Design（生物/怪物設計）

**Prompt:**
```
Creature concept art of a bioluminescent deep-sea leviathan, enormous serpentine body with translucent skin revealing internal organs and skeletal structure, rows of glowing blue-green photophores along its flanks, massive jaws with needle-like transparent teeth, six vestigial fins evolved into tentacle-like appendages, small parasitic creatures riding on its back, an anglerfish-like lure dangling from its forehead emitting golden light, set against the pitch-black abyss with only its own light illuminating the scene, size reference showing a submarine dwarfed beside it, creature design for horror sci-fi game, multiple view annotations
```

**推薦平台:** FLUX.2 [max], Midjourney V7, Leonardo AI
**設定建議:** `--ar 16:9` (展示完整身形)
**技巧:**
- 生物設計需要詳細的解剖學描述：骨骼、肌肉、皮膚紋理
- 加入比例尺參照物（`size reference showing a submarine`）傳達巨大感
- `bioluminescent` + 黑暗背景是吸引眼球的有效組合

---

## 9. D&D Style Character（D&D 角色）

**Prompt:**
```
Dungeons and Dragons character art of a Tiefling warlock, medium build, deep crimson skin, swept-back black horns curving like a ram, solid gold eyes without pupils, wearing a long dark burgundy coat with occult embroidery over a simple linen shirt, several rings and amulets with eldritch symbols, an open grimoire floating beside them with glowing green text, tendrils of shadow magic curling around their fingertips, confident mysterious smirk, standing in a candlelit stone chamber, fantasy RPG character portrait, painterly digital art style, rich warm colors, Player's Handbook illustration quality
```

**推薦平台:** Midjourney V7, FLUX.2 [pro], Leonardo AI
**設定建議:** `--ar 3:4` / `--s 200` (Midjourney)
**技巧:**
- D&D 特有種族（Tiefling, Dragonborn, Aarakocra）在 Midjourney 中認知度高
- `Player's Handbook illustration` 和 `fantasy RPG character portrait` 觸發正確風格
- 加入職業特徵（warlock 的 grimoire、ranger 的 bow、paladin 的 holy symbol）

---

## 10. Cyberpunk Character（賽博龐克角色）

**Prompt:**
```
Full body cyberpunk character design of a street samurai hacker, non-binary androgynous appearance, asymmetric neon-green undercut hairstyle, LED circuit pattern tattoos on neck and arms that glow faintly, wearing a modular tactical jacket with fiber-optic threads woven into seams, one arm entirely replaced with a sleek matte black prosthetic with deployable blade, holographic AR display projected from temple implant, cargo pants with magnetic tool attachments, sneakers with LED soles, standing in a rain-soaked neon-lit alley, Night City aesthetic, character concept art for a cyberpunk RPG
```

**推薦平台:** FLUX.2 [max], Midjourney V7, Recraft V4 Pro
**設定建議:** `--ar 2:3` / 全身
**技巧:**
- 賽博龐克核心元素：neon lighting, rain, chrome/matte black prosthetics, holograms
- `Night City aesthetic` (引用 Cyberpunk 2077) 是強力風格觸發
- LED / 光纖 / 螢光描述可以增強視覺衝擊力

---

## 11. Historical Character（歷史角色）

**Prompt:**
```
Historical character portrait of an Egyptian queen from the 18th Dynasty period, regal and powerful presence, wearing a traditional blue war crown (Khepresh) with golden uraeus cobra, elaborate gold and lapis lazuli broad collar necklace over white linen sheath dress, heavy kohl-lined almond eyes, warm bronze skin glowing in oil lamp light, hieroglyph-covered stone pillars in soft focus background, holding a was-scepter, historical accuracy prioritized over fantasy embellishment, classical portrait painting style with photorealistic detail, museum exhibition quality
```

**推薦平台:** FLUX.2 [max], Midjourney V7, GPT Image 1.5
**設定建議:** `--ar 3:4`
**技巧:**
- 歷史角色需要精確的時代考證：服裝、飾品、建築風格
- `historical accuracy prioritized` 明確告訴 AI 不要自由發揮
- 加入具體朝代/時期（18th Dynasty, Edo period, Renaissance）而非籠統描述

---

## 12. Dynamic Action Pose（動態動作姿勢）

**Prompt:**
```
Dynamic action shot of a female martial artist executing a spinning back kick, mid-rotation with one leg extending at full reach, hair and loose clothing fabric captured in motion blur, determination in her expression, wearing black and red traditional martial arts gi, barefoot, sweat droplets frozen in air, training dojo environment with wooden floor, dramatic low angle perspective creating a sense of power, motion lines and impact effect where foot reaches, sports action concept art, anatomically correct dynamic pose, energy and movement conveyed through composition
```

**推薦平台:** FLUX.2 [max], Midjourney V7, Leonardo AI
**設定建議:** `--ar 3:4` 或 `--ar 2:3`
**技巧:**
- 動態姿勢是 AI 的弱點——需要非常精確的動作描述
- `low angle perspective`, `motion blur`, `motion lines` 增強動態感
- `anatomically correct` 是重要約束——防止產生不自然的身體扭曲
- 如果初次效果不佳，嘗試用 ControlNet (SD) 或 Image Guidance (Leonardo) 提供姿勢參考

---

## 角色設計 Prompt 進階技巧

### 角色一致性（Character Consistency）維持方法

| 平台 | 方法 | 說明 |
|------|------|------|
| Midjourney | `--cref [image_url]` | Character Reference，指定角色參考圖 |
| Midjourney | `--sref [image_url]` | Style Reference，指定風格參考圖 |
| FLUX.2 [max] | 多圖 reference（最多 10 張） | API 支援多張參考圖片 |
| Stable Diffusion | IP-Adapter / LoRA | 訓練角色專屬 LoRA 模型 |
| Leonardo AI | Image Guidance | ControlNet 等效的結構引導 |
| Nano Banana (Gemini) | 多輪對話 | 在同一對話中持續同一角色 |
| ChatGPT (GPT Image) | 多輪對話式編輯 | Responses API 支援串流編輯 |

### 角色描述清單（Character Brief Template）
```
Name: [角色名]
Species/Race: [種族]
Age: [年齡]
Gender: [性別]
Build: [體型 — slim/athletic/muscular/stocky]
Height: [身高 — short/average/tall]
Skin: [膚色/特殊紋理]
Hair: [髮型 + 髮色]
Eyes: [眼睛顏色/形狀/特殊特徵]
Face: [臉型 + 特徵（疤痕、紋身等）]
Outfit: [服裝詳細描述]
Accessories: [飾品/道具]
Weapon/Tool: [武器/工具]
Personality: [性格（影響表情和姿態）]
Color Palette: [主色 + 輔色 + 點綴色]
Pose: [姿勢]
Background: [背景/場景]
Style: [藝術風格]
```
