# Seedream（字節跳動 / ByteDance）

> 資料截至：2026-03-29

## 基本資訊

| 欄位 | 資料 |
|------|------|
| **平台名稱** | Seedream |
| **廠商** | ByteDance（字節跳動） |
| **最新模型** | Seedream 5.0（Doubao-Seedream-5.0-lite）|
| **歷史版本** | 2.0 → 3.0 → 4.0（4K 支援）→ 4.5 → 5.0 |
| **發布日期** | Seedream 2.0 論文：2025-03-10；5.0：約 2026-01 |
| **架構** | Latent Diffusion + 自研雙語 LLM Text Encoder + Glyph-Aligned ByT5 + Scaled ROPE |
| **狀態** | Active — 持續快速迭代 |

## 消費端產品：即夢 AI（Jimeng AI）

- **網址**：jimeng.jianying.com
- **功能**：文生圖、圖生圖、文/圖生視頻、智能畫布
- **特色功能**：
  - 背景替換、風格聯想、畫風保持、姿勢保持
  - 智能畫布：多圖融合 + 局部重繪 + 擴圖 + 摳圖
  - 視頻能力：文/圖生視頻、流暢運鏡、首尾幀控制
- **生態整合**：與剪映（CapCut 中國版）深度整合

## 核心能力

| 能力 | 支援狀況 |
|------|---------|
| Text-to-Image | ✅ |
| Image-to-Image | ✅（風格保持、姿勢保持）|
| Inpainting | ✅（局部重繪、圖像消除）|
| Outpainting | ✅（一鍵擴圖）|
| Upscaling | ✅ |
| Text Rendering | ⭐⭐⭐⭐⭐ Excellent — Glyph-Aligned ByT5 字元級中英文渲染 |
| Character Reference | ✅（人物/主體形象保持）|
| Multi-Image Fusion | ✅（多圖融合創作）|
| Negative Prompt | ❌（使用自然語言描述）|
| Max Resolution | 4K（Seedream 4.0+）|
| Aspect Ratios | 多種比例支援 |
| Output Formats | PNG, JPG |
| Prompt Language | 🇨🇳 中文 + 🇬🇧 英文（原生雙語）|

## API 資訊

| 欄位 | 資料 |
|------|------|
| **API 平台** | 火山引擎（Volcano Engine）→ 火山方舟 |
| **可用模型 ID** | `doubao-seedream-5-0-260128`、`doubao-seedream-5-0-lite`、`doubao-seedream-4-5` |
| **認證方式** | API Key（火山引擎帳號）|
| **SDK** | Python、curl |
| **開源** | ❌ 僅發表論文，模型權重不公開 |
| **本地部署** | ❌ |

### API 呼叫範例（Python）

```python
# 火山方舟 Seedream API（示意）
import requests

url = "https://ark.cn-beijing.volces.com/api/v3/images/generations"
headers = {
    "Authorization": "Bearer YOUR_ARK_API_KEY",
    "Content-Type": "application/json"
}
payload = {
    "model": "doubao-seedream-5-0-lite",
    "prompt": "一隻穿著太空服的柴犬站在月球表面，背景是地球，攝影級寫實風格",
    "n": 1,
    "size": "1024x1024"
}
response = requests.post(url, headers=headers, json=payload)
```

### API 呼叫範例（curl）

```bash
curl -X POST "https://ark.cn-beijing.volces.com/api/v3/images/generations" \
  -H "Authorization: Bearer YOUR_ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "doubao-seedream-5-0-lite",
    "prompt": "中國風水墨山水畫，雲霧繚繞的山峰，松樹，瀑布",
    "n": 1,
    "size": "1024x1024"
  }'
```

## 定價（截至 2026-03）

| 方案 | 說明 |
|------|------|
| **免費額度** | 新用戶有體驗額度 |
| **按量付費** | 透過火山引擎計費 |
| **企業方案** | 火山方舟 TPM 保障包 |

## 技術特點

### Glyph-Aligned ByT5 文字渲染
- 字元級（character-level）文字渲染控制
- 原生支援中英文混合文字
- 在圖像中精準渲染指定文字，品質業界領先

### RLHF 人類偏好對齊
- 多輪 RLHF 迭代訓練
- ELO 分數表現突出
- 符合中華文化美學偏好

### Scaled ROPE 位置編碼
- 支援不同解析度和長寬比的靈活生成

## 優勢

1. **頂尖中英文雙語文字渲染** — 業界最佳文字渲染品質
2. **中華文化深度理解** — 原生中文語料訓練，理解東方美學
3. **即夢 AI 消費端生態** — 與剪映深度整合，體驗佳
4. **迭代速度極快** — 半年內從 2.0 到 5.0
5. **Seedream 4.0 已達 4K 解析度** — 超越部分國際競品

## 劣勢

1. 模型不開源，無法本地部署或微調
2. API 主要面向中國市場，海外訪問可能受限
3. 火山引擎文檔相較國際平台較分散
4. 需要大陸手機號或企業認證才能使用 API

## Prompt 範例

### 範例 1：中國風水墨
```
水墨山水畫風格，層巒疊嶂的群山，雲霧繚繞，一座古亭矗立在山頂，
瀑布從山間傾瀉而下，遠處有幾隻白鶴飛過，意境悠遠，留白構圖
```

### 範例 2：商品攝影
```
一瓶高端護膚品放在大理石台面上，周圍散落著白色花瓣和綠葉，
柔和的自然光從側面照射，淺景深，專業商品攝影風格，極致細節
```

### 範例 3：中文文字海報
```
設計一張咖啡店促銷海報，頂部大字寫著「秋日限定」，
副標題「南瓜拿鐵 ¥28」，暖色調秋天氛圍，飄落的楓葉，
一杯南瓜拿鐵放在木桌上，溫馨治癒風格
```

### 範例 4：寫實人像
```
一位年輕女性的半身肖像照，自然光線，微微側身，
淺色毛衣，秋天的公園背景虛化，85mm 鏡頭效果，
膚質細膩自然，攝影級寫實
```

### 範例 5：科幻場景
```
賽博朋克風格的未來上海陸家嘴，霓虹燈光映照在雨後的街道上，
全息投影廣告漂浮在摩天大樓之間，飛行汽車穿梭，
電影級構圖，超廣角鏡頭，夜景攝影
```

## 參考連結

- 即夢 AI：https://jimeng.jianying.com/
- 火山引擎：https://www.volcengine.com/
- 火山方舟：https://www.volcengine.com/product/ark
- Seedream 2.0 論文：arXiv:2503.07703
